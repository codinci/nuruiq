# M2: moving a document between two services

Read this beside `nuruiq_ingestion` in the CMS and `signing.py`, `jobs.py` and `worker.py` in the engine.

## The problem of two systems

Publishing must change the CMS database *and* tell the engine. No transaction covers both, so something can always fail in between.

| Approach | What breaks |
|---|---|
| Call the engine while saving | The engine is down, so nobody can publish |
| Save, then call | A crash in between: published, and nobody ever tells the engine |
| Call, then save | The save fails: the engine has a document that was never published |
| **Save the document and a note to self together, and send later** | The note may be acted on twice |

The last one is the *transactional outbox*. It trades "maybe never" for "maybe twice", and "twice" can be made harmless.

## Making "twice" harmless

An operation is *idempotent* if repeating it changes nothing more. The engine recognises a repeat by document and revision, and answers with the job that exists. Two identical requests at the same moment are the hard case: both look, both find nothing, both insert. `register()` first inserts the document row if it is missing, then locks it with `SELECT … FOR UPDATE`, so the second request waits and then finds the job. `test_simultaneous_sends_create_one_job` sends eight at once.

## Claims, leases and fencing

A Celery message can arrive twice, late or never. So a message is only a hint, and the database decides:

```sql
UPDATE processing_job SET status = 'processing', attempts = attempts + 1, lease_until = …
WHERE id = … AND (status = 'queued' OR (status = 'processing' AND lease_until < now()))
RETURNING *;
```

Two workers can run this together; only one gets a row. The *lease* covers a worker that dies: when it expires, the job may be claimed again.

One case remains. A worker pauses for ten minutes, its lease expires, another worker takes over, and then the first one wakes up and writes its result. `attempts` serves as a *fencing token*: finishing requires `attempts` to be the number the worker received when it claimed. The late worker updates no row and drops its work.

## Two processes, one row

The CMS worker asks about revision 7. Before the answer arrives, an editor publishes revision 8. Writing "completed" now would hide that 8 is waiting. `Outbox::advance()` therefore updates only the row that the worker read, and writes the status only if a row matched, in one transaction. `Outbox::add()` needs the same care in the other direction: somebody who loaded revision 7 a moment ago must not replace 8. The row lock puts the editor's "queued" either wholly before or wholly after it. `testPublicationDuringRequest` publishes in the middle of a request.

How do you recognise "the row that the worker read"? The first version compared the revision, and a review found the gap: when somebody asks for a retry in the middle of a request, the revision is still 7, so the old answer cancelled the retry. Now each write gives the row a new random *token*, and the worker's update names the token it read. This is optimistic locking. The general point: compare something that changes with *every* write, not something that usually changes.

## What the signature proves

HMAC proves that the sender knew the key and that the signed text is unchanged. It covers the method, path, time, nonce and the *hash* of the body.

- Signing a hash lets the engine check the signature before it reads 50 MB from a stranger.
- The timestamp limits how long a captured request is useful; the nonce limits it to once. The nonce must be remembered for longer than the timestamp is valid: 300 s back plus 300 s ahead, hence 660 s. It must also survive restarts. The first version kept nonces in Redis without persistence: it refused requests while Redis was down, but forgot every nonce when Redis came back. A review found that; no test had asked what happens *after* the outage.
- `hmac.compare_digest` takes the same time wherever the first difference is. With `==`, response times could reveal a signature byte by byte.
- It does not hide anything. That is the task of TLS.

## Retrying well

Retry only what can change. A refused connection may work later; a malformed CSV will not. Delays double, so a struggling service gets air, and they are random, so that a hundred documents that failed together do not return together. After a limit the job fails *visibly*.

Polling is different. Once the engine has the document, not reaching the engine says nothing about the document, so the CMS keeps asking and never marks it failed.

## A rule belongs where the data is saved

"Nothing goes online without a review" was first enforced in the edit form. Then the revert form turned out to skip validation, and got its own fix. Then a review found a second revert form and a bulk action with the same hole. Each fix was right, and the approach was wrong: a list of entrances is never complete.

The rule now runs in `hook_node_presave`, which every save passes through. The form validation remains, but only to explain the problem to the person. Two lessons came with the move:

- A central rule also meets the callers nobody had in mind. Cancelling an account saves all revisions of its author again, then deletes what the account still owns. A strict rule would have turned that into data loss. `testCancelledAccount` covers it.
- Checking and acting are two steps, and something can happen in between (*time of check to time of use*). The first version compared with the live revision and then saved. If an editor published a restricted edition at that moment, the late save put the public one back. `SELECT … FOR UPDATE` on the document now makes the second save wait and compare again. Reading through a cache would undo this, so the check reads from the table.
- Fail towards the safe state, and say so. The save becomes a draft with a message, instead of an exception in the middle of a bulk operation.

## Deleting is harder than adding

A missing row cannot say why it is missing. If the engine simply deleted a document, a registration that was delayed in the network would look like a new one and bring it back. So the engine keeps a *tombstone*: the document's ID and the highest revision that was withdrawn. Everything up to that number is refused, everything above it is a new publication. The same comparison protects in the other direction: a removal that arrives after a new publication touches only the older versions.

- **The sender must remember too.** The first version deleted the outbox row on unpublishing, and with it the only record that the engine had something to forget. The row now stays until the engine confirms. For sending, giving up after ten attempts is right, because a person sees the failure. For removing it is wrong, because nobody looks for a document that should be gone.
- **One row, two duties.** Next, publishing again overwrote a removal that was still due. It looked harmless, since the document was online again, but the engine kept the withdrawn edition. "What to send" and "what to forget" are separate facts and now have separate columns.
- **Shared files need a lock.** Files are stored under their hash, so two documents can share one. "Does anybody still need it? No? Delete it" is again a check followed by an act, and another document with the same file can arrive in between. Both sides take an *advisory lock* on the hash: a lock on a number that means something only to the application.
- **Lock in one order.** A worker that stores a result locks its job and then needs the version. A removal that deleted the version first would hold what the worker needs and wait for what the worker holds: a deadlock. It therefore deletes the jobs first.
- **A database and a disk do not share a transaction.** The rows go first, then the file. If the engine dies in between, a file without a row remains, which an hourly task finds. The other order could leave a row without its file.

## CSV is not simple

There is no declared encoding or delimiter. The engine tries UTF-8 first, because text in another encoding rarely happens to be valid UTF-8. Windows-1252 accepts almost anything, so success there proves little, and the job carries the warning `encoding_guessed`. In strict mode an unclosed quote is an error; in Python's default mode it would swallow the rest of the file into one cell without a word.

The delimiter can be undecidable. `1,50;2,50` is two European decimal numbers, or the three fields `1`, `50;2` and `50`. Both split every row evenly. The first version took the reading with more columns and silently destroyed the numbers. Now such a job ends as `needs_review`, with the reading it used on record. The same happens when the first row has fewer fields than the rest: it may be a title, or a header that shows that the wrong delimiter won. When a program cannot know, it should say so.

## A Word file is a program's memory, not a page

A `.docx` is a ZIP archive of XML. It holds instructions for drawing a document, so reading only its text elements gives wrong answers:

- **10³ becomes 103.** The raised 3 is ordinary text with a format. The engine writes `10³`.
- **µg becomes mg.** Old files store `m` in the font *Symbol*, which draws `µ`. The engine cannot know every font, so it writes `�`. A visible gap is better than a plausible wrong unit.
- **Old and new text are both there** while changes are tracked. The engine reads the new text and asks for a review.
- **What is left out must leave a gap.** `1`, a chart and `2` once became `12`. Dropping something is safe only if the rest cannot close the gap. Fixing the reported examples was not enough, because the next review found six more of the same kind. Putting *every* possible element between `1` and `2` settled it: test the rule, not the example.
- **Text appears twice.** A text box is stored once for new programs and once for old ones.
- **Some text is invisible.** Whoever reads the document never sees it, so it must not become a fact, or an instruction to a language model.

**Hostile archives lie.** A ZIP says how large each file will be, and 1 MB can unpack to 1 GB. The engine counts what it really unpacks. XML can define an entity that contains ten others that contain ten others; Word never uses this, so any such definition is refused. Everything else that could fill the memory hits a limit of the operating system on the worker process, which turns a crash into the error `too_large`.

**Read twice, store once.** The first pass finds every problem, and the second writes sections. That costs time but keeps the memory flat, and nothing half-read reaches the database.

A test had a style that is based on itself. The first version followed it for ever: its guard counted a set that never grew. Hostile test data found a mistake that ordinary files never would have. Later, a script that damages files at random (*fuzzing*) found three crashes that a careful reviewer had missed. It needs no expected results, only a rule that must always hold: text or a known error, never a crash.

## A PDF has no words

A `.pdf` is a list of drawing commands: put this shape at this place. There are no paragraphs, no tables, and often no spaces. Everything a reader takes for granted has to be worked out:

- **Words and lines** come from distances. A gap of a fifth of the letter height is a space; a wide one separates columns.
- **Columns are ambiguous.** Two columns of prose are read one after the other, but the columns of a table belong together. The engine looks at how full the lines are, and says so with a warning when it separates them.
- **A letter is only a number** in a font. The font may say which character it stands for, may say nothing, or may be wrong.
- **What is drawn may not be seen.** A black bar hides a name from people, not from programs. The engine follows what covers what, and leaves such text out. That needs the whole state of the drawing program: clips, transparency, layers, and what a drawing inherits from the one around it.

**A library that never fails is dangerous.** pdfminer.six returns what it could read from a file that was cut off, without a word. Half a table looks like a whole one. So the engine checks for signs of damage itself, and asks for a review.

**A second opinion finds what tests do not.** More than 1,200 public files were read with the engine and with PDFium, the reader of Chrome, and the numbers compared. Every difference is a question, and sometimes the other program is wrong. The same files also show when a fix goes too far: one that recognised thick black lines first removed the labels of a chart, because pdfminer.six reported hairlines as thousands of points thick. A second check needed no other reader: draw the page, and look whether there is ink where the engine says there is text.

**Examples are not enough.** A reviewer found that a rule for black bars missed two bars side by side. Fixing that example would leave the next one: a dashed line, a round end, black that is mixed with the page. So a program now makes pages at random from all of these, PDFium draws each one with and without its letters, and the pixels that differ say which letters a reader sees. It found in minutes what neither the tests nor the reviewer had.

**Libraries can remember.** pdfminer.six keeps every name it has ever seen. One file with a million names would slow down a worker for good. This does not show in a test that reads one file.

## "Done" must mean the new thing is done

An editor asks for a document to be read again. The engine has lost the file, so the CMS sends it. The engine recognises the revision and answers "completed", which is true, but about the old job. Idempotent requests answer *this is known*, not *this was done now*. So the CMS keeps the question open until the engine says that it started a new job.

The same trap has another form: an old engine does not know the new address and answers `404`, just like an engine that does not know the document. A status code alone is too coarse. The body carries a stable name for each problem, and only that name counts.

## Interview questions

1. Why is "exactly once" delivery between two systems not possible in general, and what do you build instead?
2. What does an outbox cost compared with calling the other service directly?
3. A worker holds a lease and is paused by the operating system. What can go wrong, and what prevents it here?
4. Where may nonces be stored, and what must that store guarantee after a crash?
5. Which HTTP status codes are worth a retry?
6. Validation runs in forms, and a hook runs on every save. What belongs in which?
7. Why is the job committed before the Celery message is sent? What if it were the other way round?
8. What must a system remember about something it has deleted, and for how long?
9. When is it right to retry for ever?
10. Why is it better to store `�` than to leave a character out?
11. How do you protect a parser from an archive that lies about its size?
12. Why can text be copied from under a black bar, and what is the right way to remove it?
13. How do you test a reader if nobody has written down the right result for a thousand files?
14. An idempotent request returns `200`. What do you know, and what do you not know?

## Exercises

1. **Lose a message.** Stop `redis`, publish a CSV, start it again. Is the document accepted? Who notices the lost message, and when? Follow the `correlation_id` through both logs.
2. **Kill a worker.** Add `time.sleep(100)` to `extract_csv`, rebuild, publish, and `docker compose kill engine-worker` in the middle. Start it again and watch `attempts` and `lease_until`. How long does recovery take, and which two settings decide that?
3. **Break the fence.** Remove the `attempts` condition from `_finish()` and find the test that fails.
4. **Forget the tombstone.** In `jobs.remove()`, delete the `document` row instead of marking it. Which tests fail? Describe the network delay that each one stands for.
5. **Measure.** Publish a CSV with 500,000 rows. Where does the time go: hashing, transfer, parsing or inserting?
