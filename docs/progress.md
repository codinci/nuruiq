# Progress

## M0 Discovery and architecture: done, 2026-12-28

The repository held only a README and an icon. The host has Docker 29, Compose 5, PHP 8.5, Node 22, Python 3.11 and Ollama without models. The scarce resource is memory ([resources](deployment.md#resources)).

Deliverables: [architecture](architecture.md) (diagram, responsibilities), [technology](technology.md), [data ownership](data-model.md), [contracts](api-contracts.md), [resources](deployment.md#resources), [backlog](../PLAN.md), [threat model](threat-model.md), [testing strategy](testing-strategy.md), [decisions](adr/).

## M1 Infrastructure and Drupal: done, 2026-12-28

### Implemented

- Compose stack: MariaDB, one-shot initialiser, CMS, Nginx. Development and production image targets.
- Installation from exported configuration; safe on restart; refuses to overwrite a damaged site.
- Six content types, 22 content fields, seven vocabularies, 287 seeded reference terms.
- Editorial workflow with five states and seven transitions; researcher, reviewer, editor and administrator roles.
- `nuruiq_core`: access grants, processing status store, reference data command, health check.
- PHPUnit suite, HTTP smoke test, CI workflow.

### Test results

Run on 2026-12-28 on the final code.

| Check | Result |
|---|---|
| PHPCS (Drupal, DrupalPractice) | Pass |
| PHPStan level 6 | Pass, no errors |
| PHPUnit | 36 tests, 245 assertions, pass, 1 min 45 s |
| Smoke test on a stack installed from empty volumes | 22 of 22 pass |
| `dr config:status` after installation | No differences |
| Restart; configuration deploy; refusal on an unfinished installation | Each behaves as documented |
| Fault injection: access rule disabled | 6 access tests fail, as they should |
| `composer audit` | No advisories |
| Production image | Builds; contains no PHPUnit; runs as `www-data` |
| actionlint | Pass |

**Not run:** the CI workflow on GitHub (no remote), any browser or accessibility test, any load test, the production image inside the stack.

### Defects found while testing

1. **Restricted documents were public after a clean installation.** Drupal's installer adds a grant opening every published node, and installing from configuration only flags that a rebuild is due. All 35 kernel tests passed; the smoke test failed. Fixed in `NuruiqCoreInstallHooks`, with a regression test.
2. Restarting the stack failed, because `dr updatedb` has no `--yes` option. A clean installation never reaches that line.
3. The guard against reinstalling did not trigger, because `dr` exits with 0 when Drupal cannot boot. It now asks the database.

### Known limitations

- Countries are not linked to regions.
- `field_key` is not enforced as unique or immutable in the form.
- `docker compose exec` skips the entrypoint, so `dr` there does not see secrets given as `_FILE`. This does not affect development, which uses plain variables.
- On Linux, exporting configuration from the container needs write permission for `www-data` on `config/sync`.

### Verify by hand

1. Start the stack as in the [README](../README.md) and sign in as `admin`.
2. At `/admin/people/create`, create one user each for Researcher, Reviewer and Editor.
3. As the researcher, add a Research Report with a PDF, keep Access level on Restricted, and save it as Editorial Review.
4. As the reviewer, open the report. There is no Edit tab. Approve it with the form on the page.
5. As the editor, edit the report and publish it.
6. In a private window, open the report and the file link. Both are refused.
7. As the editor, create a new draft with access level Public and take it through review again. The private window now shows it.

### Closed after M1

An editor could alter the text while publishing it, and a reviewer could approve a version other than the one on their screen. Both are now refused ([threat model](threat-model.md#controls-in-place)). The first version of the fix also blocked every honest publication, because a browser turns missing values into empty ones; only submitting the real form showed it.

## M2 Document ingestion: first slice done, 2026-12-28

A CSV published in the CMS is sent in a signed request, stored, extracted by a worker, and reported back as `completed` or `failed`.

### Implemented

- **Engine** (`data-intelligence-engine`): signed registration and status, PostgreSQL schema with migrations, content-addressed files, Celery worker with leases, retries and a sweeper for lost jobs, CSV extraction with row references, JSON logs with a correlation ID.
- **CMS** (`nuruiq_ingestion`): transactional outbox, signed client, dispatcher with backoff, commands `nuruiq:ingest` and `nuruiq:ingest:retry`.
- **Infrastructure**: `engine` profile with six services on two internal networks; `init-env.sh` adds new variables to an existing `.env`.

### Test results

Run on 2026-12-28, after the reviews below, except the two drills, which ran before them.

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, `alembic check`, downgrade | Pass |
| Engine: pytest with a real PostgreSQL and Redis | 91 tests, pass, 4 s |
| CMS: PHPCS, PHPStan level 6, `composer audit` | Pass. The audit found nine advisories published that day; none after updating two packages |
| CMS: PHPUnit | 73 tests, 438 assertions, pass, 2 min 25 s |
| Smoke test on a stack installed from empty volumes | 48 of 48 pass |
| `dr config:status` after installation | No differences |
| Drill: engine API stopped while publishing | Publishing works; completed 16 s after the engine returned |
| Drill: worker stopped, Redis restarted and its queue lost | Both jobs announced again and completed. The 10-minute wait was shortened by editing the timestamps |
| actionlint on the three workflows | Pass |

**Not run:** CI on GitHub for this branch, load tests, files near the 50 MB limit through the whole stack, an upgrade of an installation from before M2.

### Defects found while testing

1. **The worker did not start in the production image.** The Redis transport needs the package `packaging`, which only `celery[redis]` declares. The test image had it by way of pytest, so all 69 tests passed. CI now imports the transport in the production image, and the worker has a health check.
2. Reviewing the draft before the first run found four more: a long backlog would have been announced again every minute, a retryable failure could not be retried, a semicolon file with uneven rows was split at commas, and a NUL character in a title would have caused a server error. Each has a test.

### Review

An independent review read the whole slice and ran small experiments. It found no critical defects, and these seven, all confirmed and fixed with tests:

| Severity | Defect | Fix |
|---|---|---|
| High | A manual retry could replace a newer publication in the outbox with an old one | Writes are conditional on the revision; a retry never names one; the worker repairs outdated rows |
| High | Restarting Redis forgot used nonces, so a captured request could be replayed for up to ten minutes | Nonces are in PostgreSQL |
| High | `1,50;2,50` was split at the commas without a warning, which destroys the numbers | Doubtful tables end as `needs_review`; the reading used is recorded |
| Medium | The first record was copied into every section, so a small file could fill the database | Stored once; sections and records are limited in length |
| Medium | Sending an old revision again got `200` instead of `409` | The revision is checked first |
| Medium | A refusal while polling was retried for ever, unseen | Ends as `failed` |
| Low | The smoke test skipped the engine if it had crashed | If `.env` asks for the engine, a stopped engine is a failure |

The reviewer could not run the revision form and said so. Checking it by hand showed **an eighth, and the most serious: an editor could revert to an old public revision and so put it online without a review, although the document had since been restricted.** Reverting saves without validation. It now makes a draft, tested in PHPUnit and through the real form.

### Second review

The same reviewer checked the fixes and found that some were too narrow. All were confirmed and fixed; both critical ones were first reproduced on the running stack.

| Severity | Defect | Fix |
|---|---|---|
| Critical | The revert form for a translation still put an old public revision online | One rule on every save instead of one per form ([threat model](threat-model.md#controls-in-place)) |
| Critical | The bulk action "Save content" did the same, even for a researcher | The same rule |
| High | One uneven row could make commas win over semicolons without a warning, and so split decimal numbers | Detection redesigned; a first row that does not fit is a doubt |
| High | An answer that arrived during a manual retry cancelled the retry | Writes are conditional on a token that changes every time |
| Medium | Two simultaneous publications could leave the older one in the outbox | Insert first, then look again. No test: it needs two connections at the right moment |
| Medium | The CMS accepted an answer about another document, or a state that the engine does not have | Ends as `invalid_response` |
| Low | A quote in the text could cause a needless `needs_review` | The same redesign |

Checking the new rule against other places in core that save old revisions found one more problem before it was committed: cancelling an account would have deleted its published documents. Re-saving what is online is therefore allowed.

### Third review

A check of the new rule alone found three more defects, all confirmed and fixed:

| Severity | Defect | Fix |
|---|---|---|
| Critical | Between the check and the save, somebody else could publish a restricted edition, and the late save brought the public one back | The document is locked during both. The smoke test runs two simultaneous saves; without the lock the page was public again |
| High | Saving an old *archived* revision, also by cancelling an account, took a restored document offline | The rule covers archiving too |
| High | With empty fields left out at the end of rows, a semicolon file could still be split at commas without a warning | A rival delimiter counts every row it splits |

It also asked for a database update for the new outbox column. There is none, because no released version has the table.

A last check found nothing more in the access rule, and two smaller points, both fixed: a semicolon file in which most rows leave out the last field was still split at commas without a warning, and the smoke test for simultaneous saves could pass on a slow machine without testing anything.

One test failed once and then passed 60 times in a row. The clock of Docker on this machine jumps, once backwards by a second within four minutes, so nothing was due yet. The tests now set the time themselves.

### First runs on GitHub

The repositories became public on 2026-12-28, and CI ran on `main` for the first time. Both workflows failed, for good reasons:

- **CMS:** `composer audit` found security advisories published a few hours earlier for two libraries that Drupal uses. Both are updated. `drupal/core-recommended` still pins the vulnerable HTML parser, so `composer.json` overrides it for now.
- **Integration:** the check for configuration differences read only stdout, but `dr` writes that message to stderr. The step was wrong, not the configuration.

Both were fixed, and M2 was merged on 2026-12-29. The engine's first run in the integration workflow found one more fault in a test: `echo` in the shell of GitHub's machines turns `\n` inside JSON into a line break, so one document was counted twice.

### Known limitations

- PDF and DOCX end as `failed` with `unsupported_format`.
- Every new published revision is processed again, even if the file is the same.
- Editors see the status but not the reason for a failure; the reason is in Drupal's log. The dashboard will show it.
- The delimiter is chosen from the first 50 records. A table that becomes ambiguous further down is not noticed.
- A decimal comma in a file that also separates with commas (`1,5,2,5`) cannot be recognised.
- Encodings other than UTF-8, UTF-16 and Windows-1252 are read as Windows-1252, with the warning `encoding_guessed`.

### Verify by hand

1. Start the stack as in the [README](../README.md) and sign in as `admin`.
2. Add a Dataset with a small CSV file and save it as Editorial Review. Edit it to Approved, then to Published. As `admin` you may take every step, but not skip one.
3. Run `docker compose logs -f cms-worker engine-worker` and watch it pass through.
4. Read the text: `docker compose exec postgres psql -U engine -d engine -c "select row_start, row_end, content from section"`.
5. Rename a PDF to `.csv` and publish it. It ends as `failed`, and `/admin/reports/dblog` says `content_mismatch`.

## M2: removal, 2026-12-29

A document that is archived, unpublished, deleted, or loses its file is deleted from the engine with its text, jobs and file.

### Implemented

- **Engine:** `DELETE /v1/documents/{uuid}/revisions/{revision_id}` ([contract](api-contracts.md#cms-to-engine)). A marker refuses late registrations. Files that no version needs are deleted, at once or by an hourly task; this also covers files of refused requests.
- **CMS:** the outbox keeps the document until the engine confirms. Removals go first and are repeated for as long as it takes. Editors see the status `removing` until then.

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations up and down | Pass |
| Engine: pytest | 114 tests, pass |
| CMS: PHPCS, PHPStan level 6 | Pass |
| CMS: PHPUnit | 87 tests, 521 assertions, pass |
| Update of an installation with one published and two withdrawn documents, in the [documented order](deployment.md#document-processing) | Pass. Before, the engine still had the text of all three; afterwards only the published one, also on disk |
| Update of the CMS that had been interrupted after its first statement, on MariaDB | Pass. All documents get their UUID, the row of a deleted one goes, and the rest are processed |
| Smoke test on a stack installed from empty volumes | 56 of 56 pass |
| Without the lock on files | `test_file_is_not_deleted_while_another_document_arrives` fails, as it should |

The new smoke test failed once before that: it looked for the file between the commit and the deletion, which are milliseconds apart. It now waits for the confirmation, as the CMS does.

### Review

An independent review ran the engine tests and found six defects, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | Publishing again cancelled a removal that was still due, so the engine kept the withdrawn edition | The outbox remembers the removal separately and delivers it first |
| High | After an update the engine kept everything that was withdrawn before it | The update empties the engine and sends the published documents again |
| High | Deleting the file itself, and not the document, removed nothing | A deleted file withdraws the documents that show it |
| Medium | An upload that finished at the wrong moment ended the hourly deletion of unused files, and so did one file that could not be deleted | Each file is handled on its own |
| Medium | The test for two documents with the same file could pass without testing anything | It now forces the order of events |
| Low | The smoke test deleted the markers of its documents | It leaves the removal to the CMS |

A check of these fixes found five more, also confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | A withdrawal could still get lost during the update, if the old worker kept running | The update instructions stop it first. Nothing enforces this |
| High | A worker that had been stuck for minutes could undo part of a newer withdrawal | Its repairs count only if the outbox row has not changed since |
| Medium | An interrupted update of the CMS could not be repeated | It can now |
| Medium | A smoke test that failed at one point left the worker stopped | It is started again in any case |
| Low | The new test for shared files could still pass on a slow machine without testing anything | It waits until the database reports the lock |

A third check confirmed all of these but one, and found one more:

| Severity | Defect | Fix |
|---|---|---|
| High | Repeating the update of the CMS did not help if it had stopped inside one Drupal call. It then ended normally, and the worker failed on every document | The update fills the column in separate steps and makes it required last |
| Medium | In a very large store, the hourly deletion of unused files could run out of time at the same place every hour | It starts elsewhere each time |

A fourth check confirmed both, and found that the second fix let one unreadable directory stop the whole task. It now skips such a directory and reports it.

### Known limitations

- The update empties the engine and sends all published documents again, because the old outbox had already forgotten what was withdrawn. The order matters ([deployment](deployment.md#document-processing)).
- A file that disappears from the disk, without being deleted in the CMS, is not taken as a withdrawal.
- Deleting one old revision in the CMS does not remove it from the engine.
- The marker, an ID and a number, stays for ever.

### Verify by hand

1. Publish a Dataset with a CSV file and wait for `completed`.
2. Stop the engine with `docker compose stop engine-api`, then archive the document. Its page shows `removing`.
3. Start it with `docker compose start engine-api`. Within a minute the page shows `not_submitted`.
4. `docker compose exec postgres psql -U engine -d engine -c "select * from document"` shows the marker, and `select count(*) from section` no text.

### Outstanding

PDF and the dashboard ([PLAN.md](../PLAN.md#m2-document-ingestion)). DOCX followed [below](#m2-word-files-2026-12-29).

## M2: Word files, 2026-12-29

A published DOCX file is stored as text that names its headings, paragraphs and table rows.

### Implemented

- **Engine:** `docx.py` reads Word files as a stream with the Python standard library. Migration `0003` adds blocks and headings to `section`. Each worker process has a memory limit of 256 MB.
- What cannot be read leaves a [warning](api-contracts.md#status), and the character `�` where it stood between other text. Tracked changes end as `needs_review`.
- A file whose format is not supported yet can be sent again after an update ([deployment](deployment.md#document-processing)).

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations up and down | Pass |
| Engine: pytest | 257 tests, pass |
| Smoke test on a stack installed from empty volumes | 58 of 58 pass |
| Update of the previous version, and sending a refused Word file again | Pass |
| 131 public Word files of the Apache POI project | No crash. 96 read, 17 without text, 15 damaged or against the rules, 2 encrypted, 1 nested too deeply |
| The same files: every visible piece of text is in the result | Yes, except hidden text, unreadable symbols and reading aids, all with a warning |
| More than 100,000 files damaged or generated at random | Every one ends as text or with a stable error code |
| The largest file that is accepted, 98 MB of XML | 38 s for text, 61 s for one table, less than 100 MB of memory |

The first version followed a style that is based on itself for ever. A hostile test file showed it.

### Review

An independent review found twelve defects, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | Four kinds of damaged files crashed the parser and were tried five times | Structure and encoding are checked; damage is a lasting error |
| High | Long circles of styles took time that grows with the square of their number | Each style is resolved once |
| High | `1`, a chart, `2` became `12` | A mark stands for whatever is left out of a line |
| High | Content for newer programs was dropped together with its readable alternative | The first alternative that the engine understands is read |
| High | Text boxes on hidden text were read | Hidden text hides what hangs on it |
| High | Digits moved up by hand looked like normal ones | `needs_review` |
| Medium | Deleted cells and paragraph ends stayed; changes of format were ignored | Read as if accepted; `needs_review` |
| Medium | Text in forbidden places was dropped, and two bodies were joined | Refused, as Word does |
| Medium | Wide nested tables exceeded the limits | Separators and empty cells count too |
| Medium | A section could name the wrong heading, and an empty table had a number | A section ends at the next heading of the same level; empty tables are not counted |
| Medium | Some characters in the font *Symbol* were kept | All become `�` |
| Low | The database accepted half a range, and a downgrade left tables without a source | Both ends are required; a downgrade removes Word sections and marks their jobs as failed |

One suggestion was not followed: a mark does not cause `needs_review`. The gap is visible and cannot be taken for a value, while nearly every report with a picture or a footnote would wait for a person.

Damaging files at random then showed three more crashes. They are fixed and have tests.

A check of the fixes found nine more, also confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | A cell that claims to cover no column was dropped | It covers one |
| High | Omissions inside floating text boxes left no mark | Only the box itself floats, not its text |
| High | Shapes and boxes in a line left no mark | They do now |
| High | Fields without a stored result, such as page numbers, vanished | A mark, except for fields that show nothing |
| High | Lowered digits, and digits that Unicode cannot raise, looked like normal ones | `needs_review` |
| High | Content that Word passes over was read as text | Left out, with a mark |
| Medium | Alternatives inside a format were refused; empty rows before the first text were all kept in memory | Accepted; only their width is kept, up to a limit |
| Low | Changes in an alternative that is not used asked for a review | Ignored |

Six of the nine had one cause: something visible between two digits was dropped. So every element that Word allows inside a line was put between `1` and `2`. Now only invisible ones, such as bookmarks, give `12`. This also led to the rules for crossed-out text, hidden rows and reversed text.

A third check found four more, three of them in the new handling of fields: overlapping fields crashed, the instruction of a field could be read as text, and an unused alternative could silence a field. The engine now separates the instruction of a field from its result. The fourth: wide empty rows could fill the memory; their cells are now limited.

A fourth check found two more, both confirmed: a field in a text box could reach into the text around it, and thousands of nested fields took time that grows with the square of their number. Each box now has its own fields, and nesting is limited. Sixteen kinds of content, measured at two sizes, now take time in proportion to their size.

A fifth check found that the text of a box still counted as the result of a field around it, so that `1`, an unread page number and `2` became `12`; and that exactly 100 nested fields were refused, although 100 are allowed. Both are fixed. The rule itself is now tested: a floating box never changes the text around it, whatever it contains. More than 14,000 random pairs of documents, with and without a box, confirm it, and the same test finds the defect in the earlier version.

### Known limitations

- Footnotes, endnotes, headers, footers, comments, pictures, charts and equations are not read. All but headers, footers and comments leave a warning.
- Automatic numbers of headings and lists are not in the text, because Word computes them.
- Hidden, raised or crossed-out text is recognised by its own format, not if only a style says so. Text hidden by its colour is read.
- Characters of the font *Symbol* become `�`, also the common `µ` and `°`.

### Verify by hand

1. Publish a document with a DOCX file that has headings and a table. Wait for `completed`.
2. `docker compose exec postgres psql -U engine -d engine -c "select headings, block_start, row_start, left(content, 60) from section"` shows the headings and places.
3. Turn on "Track Changes" in Word, change a number, and publish the file. The status is `needs_review`.

### Outstanding

PDF, the dashboard and file checks in the CMS ([PLAN.md](../PLAN.md#m2-document-ingestion)).
