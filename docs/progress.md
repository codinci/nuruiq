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

PDF followed, see below.

## M2: PDF files, 2026-12-29

A published PDF file is stored as text, page by page.

### Implemented

- **Engine:** `pdf_page.py` follows the drawing commands with pdfminer.six. `canvas.py` keeps the characters that a reader sees, and `blending.py` calculates colours. `layout.py` turns them into words, lines and columns.
- Raised and lowered digits become `10³` and `CO₂`. A damaged file, recognised text and a font that does not say what it shows end as `needs_review`. If nothing can be read, the file ends as `failed`. Single characters that cannot be read become `�`, without a review.
- No change of the database, the CMS or the contract except [new warnings](api-contracts.md#status).

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations up and down | Pass |
| Engine: pytest | 509 tests, pass |
| Smoke test on a stack installed from empty volumes | 61 of 61 pass |
| Update of the previous version, and sending a refused PDF again | Pass |
| 1,217 public test files of pdf.js and pdfplumber | No crash. 753 read, 390 without text, 55 damaged, 15 encrypted, 4 not PDF |
| Numbers in those files, compared with PDFium | 51,777 in both. 2,269 only here and 1,705 only there, in 67 files |
| Characters stored as visible, compared with the drawn page | Ink at the place of 956,340 of 961,825 |
| 2,507 pages of random shapes, layers and text, compared with PDFium | 34 of 130,354 characters judged differently |
| More than 200,000 files damaged or generated at random | Every one ends as text or with a stable error code |
| Hostile files: huge shapes, 90,000 lines, 50,000 notes | At most 58 s and 279 MB, while other work ran on the same machine |
| The longest file, 352 pages | 15 s alone, 51 s while other work ran, 48 MB of memory |

Most differences are hidden text, which PDFium also returns; table cells that it joins to one number; and form fields, which it does not return. The places without ink were only sampled.

These checks found, among others: files that were cut off gave part of their text without a warning; a wrong length lost the rest of a page; and text under a half-transparent mask was taken for covered.

### Known limitations

- Pictures, charts and scanned pages without recognised text are not read.
- Text under a pattern, a shading or other large letters is read. So is text that differs only a little from its background, or that hides behind stripes thinner than a tenth of the letters.
- Readers do not agree on layers that say they are not for the screen. The engine leaves them out, with `hidden_text`.
- A digit that is lowered by less than a tenth of its size stays a normal digit: `CO2`.
- Whether a colour is black or white is known for grey, RGB and CMYK. Text in other colour spaces counts as visible.
- Notes and form fields are read as they are drawn. If the file does not say how, they only leave a warning.
- Words whose outlines are drawn as shapes are not read.
- Text recognised in a scan can contain what a black bar in the picture hides. It ends as `needs_review`.
- Text that is crossed out is read as normal text.
- A table whose cells hold long sentences can be read column by column. Fractions and matrices can lose their shape.
- Headings are not recognised; a citation names the page.

### Review

A first independent review found fourteen defects, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | Two table cells close together became one number | A line between them divides them |
| High | An exponent went to the line above | The file says how far it was raised. If not, and two lines are possible, `needs_review` |
| High | A frame around a number removed the number | Shapes are tested by their outline, not by the area around them |
| High | Text was read under a bar in a transparent group, outside of a clip with a hole, as an invisible outline, on a layer that depends on others, and in drawings that inherit invisible text | The whole graphics state is followed |
| High | `111` without its font became `1`; content that ends too early, and half characters, were not noticed | `damaged_content`, or a mark |
| Medium | Text could be read outside of letters that cut out what follows | It is hidden |
| Medium | A raised `-3` of normal size stood on its own line | `10⁻³` |
| Low | A sticky note left no warning | It does now |

The public files then showed what the first version of the fixes broke, such as the labels of a chart. Working on them also led to more: the text of form fields is read where it stands; bars that were added as a note hide text; and an operator that starts a new line was treated as if it did not.

A second review confirmed those fixes and found eleven more, again all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | `20³` became `20₃` if it was raised by most of a line, and `10⁻¹²` became `₁₀-12` | What the file says decides. If it says nothing, the first number stands on the line |
| High | Two cells less than half a point apart became one number | They are divided. If they touch, `needs_review` |
| High | Text was read under several shapes that hide it together | Coverage adds up over all shapes |
| High | Dashes and line ends were ignored, so visible text was hidden and hidden text was read | Lines are followed with dashes, ends and corners |
| High | Layers that are only for paper were read | Their rules for the screen are applied |
| High | A drawing whose type is a reference lost its text; wrong operands were passed over | It is read; `damaged_content` |
| Medium | An outline showed letters inside of it | Only the line does |
| Medium | A line that nobody sees divided a number | Only visible lines divide |
| Medium | Many lines on a page took minutes | They count towards the limit |

The review showed that examples are not enough. So a program now makes random pages of shapes, lines, clips, groups and layers, and PDFium draws each with and without its letters. It found more: black that is mixed with the page, groups that are not mixed, and text in the colour of its background, all of which were read. They are left out now.

A third review confirmed most of these fixes and found ten more, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | `-12` between two lines became an index of the wrong number. Only exponents without a sign were noticed | `needs_review` |
| High | Two cells with a border that is a filled shape, or with `4` and `.7`, became one number | The whole thickness of a border counts, also beside signs and points |
| High | `1` and three white digits after it became `1234` | Only text on top of other text can be its outline |
| Medium | A white line, or the gap in a dashed one, divided a number | A line only divides where it can be seen. This also covers lines that are painted over |
| Medium | A layer that says it is not for the screen was read if no rule named it | It is left out, as browsers do |
| Medium | A clip with many parts took quadratic time | The parts are followed once |
| Medium | Mirrored text was read below a bar | The upper side of a character is known |
| Low | `true` passed as a number; a new colour space did not start with black; white paint showed letters that are cut out | Fixed |

The random pages of the second review did not test numbers. Two more programs do so now: one puts lines of all kinds between two digits, and one writes numbers with exponents between other lines.

A fourth review found seven more that matter, all confirmed, and two small ones:

| Severity | Defect | Fix |
|---|---|---|
| High | With a space after the number, an exponent went to the line above | Spaces make no difference there |
| High | With spaces after a number, white digits on them were read | Nothing stands on a space |
| High | Two cells with a dotted border became one number | A dot at the height of the digits divides them |
| Medium | White text that only darkens the page was read, as was text whose only visible part is an outline that is not there | The colour that results is calculated. A part that is not drawn does not count |
| Medium | A line that a narrow white bar covers divided a number | It does not |
| Medium | Many lines beside many numbers took quadratic time | Only the lines near a number are looked at |
| Low | `true` still passed as a colour or an opacity; some descriptions promised too much | Fixed |

The random pages now also use spaces, dots, narrow bars, opacity and mixed colours. They found the same defect for text that lightens white or darkens black.

A fifth review found five more that matter, all confirmed, and three small ones:

| Severity | Defect | Fix |
|---|---|---|
| High | With a wide space after the number, an exponent still went to the line above, although the file said how far it was raised | A smaller digit goes where the file says. If it ends up in another line, or is not smaller and stands alone, `needs_review` |
| Medium | Text on a background that is itself mixed with the page: black on black was read | Everything at a place is mixed in its order, once with the text and once without. If both look the same, nobody sees the text |
| Medium | Text that only lightens was left out on an empty page | The same calculation. An empty page is transparent |
| Medium | A white line inside of a black one made two cells one number | Both lines are kept |
| Medium | A border made of separate dots divided nothing | It does, with `needs_review`, because a small mark can be something else |
| Low | A long list of values without a command took quadratic time; wrong values for a colour were not noticed; one description promised too much | Fixed |

A sixth review confirmed seven of those fixes and one in part. It found four more, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| High | A limit that was new in the last fix cut a small exponent from a much larger number | The limit is gone. If the exponent is less than a third as large, `needs_review` |
| Medium | A shape that is mixed with the page later could make digits disappear, but they were read | What is painted later is calculated too |
| Medium | Text that is mixed so that it keeps black or white was read | All ways of mixing in the standard are calculated |
| Low | Too many values for a colour were not noticed | `damaged_content` |

A seventh review found three more, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| Medium | Colours were rounded to tenths, so some mixed digits that a reader sees were left out | They are calculated in steps of 1/255, as a screen shows them |
| Medium | Text that is mixed so that only its hue counts was read, although nobody sees it | The same |
| Low | A highlight over letters that are cut out of a black area hid them | What is painted later is mixed with them too |

An eighth review found nothing of high or medium severity, and three small defects: halves were rounded the wrong way, almost black counted as black, and only the last paint counted where letters are cut out. Two short checks of that last fix found six more small cases, all of them contrived. All are fixed, and the last check confirmed it.

### Verify by hand

1. Publish a document with a PDF file. Wait for `completed`.
2. `docker compose exec postgres psql -U engine -d engine -c "select page, left(content, 200) from section order by page"` shows the text of each page.
3. Publish a scanned file. It ends as `failed` with `no_text`, or as `needs_review` if it contains recognised text.

### Outstanding

The dashboard and the file checks followed, see below.

## M2: processing dashboard, 2026-12-30

Editors see what happened to each document, in words, and can have it processed again.

![The page "Document processing": a list of documents with their status, what to know about each, and a button "Process again"](images/m2-processing.png)

### Implemented

- **CMS:** *Content → Processing* lists the documents with status, reason, detail and warnings. It can be filtered by status. Only documents that the reader may see are listed and counted. "Process again" needs a permission of its own, which editors have, and asks for confirmation.
- **Engine:** [an endpoint](api-contracts.md#cms-to-engine) that reads the newest revision again. If the engine has lost the document or its file, the CMS sends both.
- The command `nuruiq:ingest:retry` uses the same way.

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | Pass, 514 tests |
| CMS: phpcs, PHPStan, PHPUnit | Pass, 95 tests |
| Update of an existing database (MariaDB) | Pass; states are kept |
| Smoke test on a stack installed from empty volumes | 67 of 67 pass |

### Review

An independent review found four defects, all confirmed:

| Severity | Defect | Fix |
|---|---|---|
| Medium | If the engine had lost its files, "Process again" failed for ever and deleted the text that was there. Before, a retry sent the file | The engine asks for the file, and the CMS asks once more after sending it. The text stays until there is a new one |
| Medium | An engine without the new endpoint was taken for one without the document. The CMS sent it, got the old result and reported success | Only a clear "unknown document" counts. Otherwise the page says that the engine is too old |
| Low | Two requests at once for a new document could show the wrong job | Each request waits for the other, and jobs are ordered by the real time |
| Low | Everybody with access to the page saw how many deleted documents wait for their removal | Only those who can process documents again |

A second check found that the first fix failed if two documents had the same file: the first one brought it back, and the second one got its old result. The CMS now keeps asking until the engine really reads the document.

### Known limitations

- The page does not refresh itself.
- If the answer of the engine is lost, a document can be read once more than necessary.
- A document that is processed again and fails has no text any more, even if it had some before.

### Verify by hand

1. Sign in as an editor and open *Content → Processing*.
2. Choose "Process again" for a document and confirm. It shows "Waiting", and after a few seconds the result.

## M2: file checks in the CMS, 2026-12-30

A file whose content is not what its name says is refused when it is uploaded, with the reason.

![The upload form refuses a file: "This is not a PDF file, although its name ends with .pdf."](images/m2-file-check.png)

### Implemented

- **CMS:** each upload of a PDF, Word or CSV file is checked by its first bytes, and a Word file also by its list of contents. An old Word file or one with a password gets its own message.
- The dashboard warns if text was left out because readers do not see it: whoever opens the file can still find it.
- No malware scanner, see [ADR 5](adr/0005-no-malware-scan.md).

### Test results

| Check | Result |
|---|---|
| CMS: phpcs, PHPStan, PHPUnit | Pass, 120 tests |
| 131 public Word files of Apache POI | Refused: broken ones, and two with a password |
| Smoke test on a stack installed from empty volumes | 67 of 67 pass |

### Review

An independent review found that a picture passed as CSV, and an Excel or PowerPoint file with macros as Word (both medium). A CSV file must now be text, and a Word file must say that it is one.

### Known limitations

- The check is quick. A damaged file that starts correctly is accepted, and ends as `failed` in the engine.
- A CSV file in UTF-16 needs the usual mark at its start. Without it, the engine could not read it either.

### Verify by hand

1. Rename a text file to `report.pdf` and choose it in *Create → Research report*. It is refused at once.

## M3: data intelligence, 2026-12-31

The engine looks for figures about eight environmental indicators in each file that it reads. Editors and reviewers check the doubtful ones in the CMS.

![A report with its figures, each with its source and what to check](images/m3-figures.png)

[After a decision](images/m3-figures-confirmed.png), [a short clip](images/m3-figures.mp4).

### Implemented

- **Domain packs** ([ADR 6](adr/0006-domain-packs.md)): the eight indicators with their measures and units are in one TOML file, which is validated when it is read.
- **Finder** ([ADR 7](adr/0007-confidence-and-review.md)): rules read sentences and tables. A figure is accepted only if the rules know every word that they see around it. Each doubt has a name. A figure with a confidence from 0.8 is accepted, below that a person checks it, and below 0.05 it is dropped. The confidence puts figures in order and is no probability.
- **Storage and review**: figures are stored with the text in one transaction, with value, unit, original text, period and place if they are stated, page or row, confidence and versions. Contradictions are reported. Decisions are kept and hold when the file is read again.
- **Figures page** in the CMS: filter by status, confirm or reject several at once, see other reports that disagree, if you may see them. Decisions wait in a queue while the engine is away.
- **Evaluation**: 245 figures in 34 real reports, labelled by hand, in the `evaluation` directory of the engine.

### How good it is

| Reports | Accepted, right | All, right | Found |
|---|---|---|---|
| 9 that it was built with | 27 of 27 | 142 of 157 (90%) | 142 of 162 (88%) |
| 11 that it was improved with | 2 of 2 | 24 of 40 (60%) | 24 of 47 (51%) |
| **14 that it had never seen** | none accepted | **11 of 27 (41%)** | **11 of 36 (31%)** |

In reports that it was not built with, it misses most figures, and a person has to check all that it finds. All labels are from one developer. Three of the unseen set are known to be too generous; if those figures counted as wrong, it would be 30% and 22%. [How it was counted](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/README.md).

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | 1,067 tests pass, before the evaluation was added |
| CMS: PHPCS, PHPStan level 6, PHPUnit | 137 tests, 845 assertions, pass |
| Smoke test on a stack installed from empty volumes, merged code | 79 of 79 pass |
| The same after its checks for figures were made stricter, on the same stack | 88 of 88 pass |
| GitHub checks | Pass for engine and CMS |

**Not run:** load tests, a browser test of the page beyond the recorded clip, accessibility tools, the production images in the stack.

### Review

An automated reviewer read each change, again after each fix. Nothing was merged while it had an open finding that had to be fixed.

- **Finder, 13 rounds.** Nearly all findings were wrong figures that would have been accepted: a scale in a note after the table, a projection in a heading, a name in another cell. The last three were the same pattern each time, until its exceptions were removed.
- **Storage, 3 rounds, 15 findings.** Among them: a decision could move to another figure; a decision and a withdrawal blocked each other; a decision got lost while a new revision was registered; "nobody looked" was reported as zero.
- **Figures page, 5 rounds.** Among them: decisions stopped after ten failures while the engine was away; a refused decision was sent again; pages with contradicting counts were believed.
- **Evaluation.** Two rules for counting flattered the finder. The reviewer also read the labels and found mistakes. Officials' contact details were in the page texts and were removed.
- **Smoke test.** Three checks would have passed with the feature broken.

### Security

- A contradiction in a restricted document is named only to the CMS, which checks access for each viewer. The smoke test first proves that a reviewer sees it, and then that a researcher does not.
- Quotes from documents are shown as plain text.
- The search for figures looks at the time between sections, ends when that is up, and says so. A single section that takes too long makes the whole job fail.
- More in the [threat model](threat-model.md).

### Known limitations

- English only. Figures in charts and pictures are not found, nor are most in unusual tables.
- The finder can still accept a wrong figure. Some rare scales are known to pass, such as "x10¹ ha" or "x1e3 ha".
- A contradiction is shown at the document that was read last. The other one shows it after it is read again.
- Only the same period is compared: 2020 and 2019/2020 never contradict each other.
- Of a document with very many figures, the CMS copies only 2,000, doubtful ones first, and says so.
- After an outage, decisions that hold up a new reading are tried every few minutes, not with growing delays.
- If a worker dies in one short moment, the search for contradictions stays slower for one old revision. Its answers stay right.

### Verify by hand

1. Start the stack and sign in as `admin`. At `/admin/people/create`, create a user with the role Researcher.
2. Create a Dataset with this CSV, domain Environment and access level Public. Take it to Editorial Review, Approved and Published, as in [M1](#verify-by-hand):

   ```
   Country,Year,Forest area (ha)
   Kenya,2020,500
   Uganda,2020,..
   Ethiopia,,700
   ```

3. Open its **Figures** tab after about a minute. It shows what needs a check: 700 ha, because it has no year. Choose **All**: 500 ha for Kenya is accepted. Uganda has no row, because the report has no value.
4. Publish a second one in the same way, with 600 for Kenya and access level Restricted. Under **All**, its page says that another document says 500 ha.
5. Process the first one again at **Content > Processing**. Now its page, under **All**, says that another document says 600 ha. Look at it as the researcher in a private window: that line is not there.
6. As `admin`, confirm 700 ha, and process the document again. The decision still holds.

### Outstanding

- A second person who labels some pages.
- M4: search and the public portal.

## M4: search and document pages, 2026-12-31

M4 is not finished. This is its first part: the public portal without figures and without signing in.

![Search in the portal](images/m4-search.png)

[Clip](images/m4-search.mp4), [document page](images/m4-document.png), [on a phone](images/m4-search-phone.png)

### What works

- Search in the text of all public documents. Each result shows up to three passages and their page, rows or paragraph.
- Filters by country, year, type, subject and language. The address holds the whole search, so it can be shared.
- A page for each document, with its file and its source.
- All of it works with the keyboard alone, and without scripts.

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | 1,164 tests pass, with the figures for the portal |
| Portal: ESLint, tsc, Vitest | 27 tests pass |
| Portal in a browser, light and dark, 1280 and 320 pixels wide, with axe | 24 tests pass |
| Smoke test on a stack installed from empty volumes | 109 of 109 pass |
| The same with two more checks, after the review, on the same stack and on GitHub from empty volumes | 111 of 111 pass |

The pictures show 34 real reports, the same as in the [evaluation](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/README.md).

**Not run:** load tests, a screen reader used by a person, other browsers than Chromium.

### Known limitations

- 25 of the 34 reports carry the note that the machine had doubts about their text, so the note says little.
- In a report that repeats its title on each page, that line can be the passage that is shown.
- Some countries appear under their formal name, such as "Islamic Republic of Iran".
- After a document is restricted, the search can still show a passage until the CMS worker has told the engine, normally within seconds. Its page closes at once.

### Verify by hand

1. Start the stack, and publish a public and a restricted document as in [M3](#verify-by-hand-7).
2. Open <http://localhost:8091> after about a minute. Only the public one is there, also when you search for words of the other.
3. Open the restricted one at `/documents/dataset/<its UUID>`. The answer is "not found", as for a UUID that does not exist.

## M4: figures in the portal, 2026-12-31

![Figures](images/m4-figures.png)

[Clip](images/m4-figures.mp4), [figures of a document](images/m4-document-figures.png), [on a phone](images/m4-figures-phone.png)

### What works

- A list of the accepted and confirmed figures of public documents, with filters by measure, place and years.
- Each figure links to its document, and to the page of the file where it stands. It says whether a person checked it, and which other sources disagree.
- Export of up to 5,000 figures as CSV. If there are more, the name of the file says so.
- The page of a document shows its figures.

### Test results

| Check | Result |
|---|---|
| Portal: ESLint, tsc, Vitest | 52 tests pass |
| Portal in a browser, light and dark, 1280 and 320 pixels wide, with axe | 33 tests pass |
| Smoke test on a stack installed from empty volumes, before the fixes of the review | 117 of 117 pass |
| The same on GitHub, with the fixes | 117 of 117 pass |

In the demo with 34 real reports the system itself had accepted 2 of 477 figures. The pictures show those that match the hand-made labels of the evaluation, confirmed by a script.

### Review

A separate reviewer found three things that had to change: a file address such as `//other.example/a.pdf` could lead away from the CMS, the export gave contradicting values without their source, and it did not say when figures were missing. Two smaller ones: the ID of a document in capital letters was ignored, and one smoke check would have passed during an outage. All are fixed; for each of the first four there is now a test.

### Known limitations

- Few figures are public until people have reviewed them.
- A sentence that names no place gets the country of its document. The portal says so; the export has an empty `place` next to the code.
- Only a PDF opens at the page. For a table or a Word file, the row or paragraph is stated.

### Verify by hand

1. Publish a public document with figures as in [M3](#verify-by-hand-7), and confirm one.
2. Open <http://localhost:8091/figures>. Only accepted and confirmed figures are there.
3. Follow the page of a figure: the file opens there. Restrict the document: its figures are gone after some seconds, and the link leads to "not found".

## M4: overview, 2026-12-31

![Overview](images/m4-overview.png)

[Clip](images/m4-overview.mp4), [on a phone](images/m4-overview-phone.png)

### What works

- The domain pack lists the measures of its overview. The portal names none in its code.
- Each measure compares countries by the figure of their newest year, and each figure links to its source.
- If sources disagree about that year, all their values are there, with a note.
- A measure without a figure for a whole country is named as such.

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | 1,171 tests pass |
| Portal: ESLint, tsc, Vitest | 58 tests pass |
| Portal in a browser, light and dark, 1280 and 320 pixels wide, with axe | 38 tests pass |
| Smoke test on GitHub, from empty volumes | 118 of 118 pass |
| Newest 5,000 figures of seven measures out of 300,000 | 4.1 s; the limit is 5 s |

### Review

A separate reviewer found that two very large values that differ only in the last digit became one, and that a measure could be called empty although its figures had only not been loaded. Smaller: two ways of ordering periods, a retry that forgot the domain, and no limit for the measures of a pack. All are fixed and tested.

### Found with real reports

- The bars grew shorter beside long numbers, so 18 looked like more than 18.5. All have the same room now.
- Irish counties hid Ireland. Only whole countries are compared now; the other places are one click away.
- The finder read "In Quarter 3 2026" as the year 2026. It was in doubt and left the figure to a person, but the script for the demo had confirmed it. That figure is rejected now. The rule waits for the next change to the finder, which needs a new set of unseen reports.

### Known limitations

- The years differ between countries. The page says so, and shows each year.
- Water quality is not in the overview, because reports state it for a river or a station.
- Large numbers are shown without their fraction. The list of figures has every digit.

## M4: map and comparison, 2026-12-31

![Comparison](images/m4-compare.png)

[Clip](images/m4-compare.mp4), [on a phone](images/m4-compare-phone.png)

### What works

- A map with the newest figure of each country for one measure, and a table with the same values and their sources.
- Up to six countries over time, each in its own chart with the same axes. Every point leads to its source.
- If sources disagree, the map has stripes instead of a colour, and the charts show each value and draw no line there.
- The server draws everything as SVG. There is no map service, and nobody else learns what is looked at.

### Test results

| Check | Result |
|---|---|
| Portal: ESLint, tsc, Vitest | 68 tests pass |
| Portal in a browser, light and dark, 1280 and 320 pixels wide, with axe | 45 tests pass |
| Smoke test on a stack installed from empty volumes, before the fixes of the review | 120 of 120 pass |
| Smoke test on GitHub, from empty volumes, after them; one check asks what two asked before | 119 of 119 pass |

### Review

A separate reviewer found four things that had to change: figures that were only not loaded were called missing, equal values such as 5 and 5.0 got different colours, an axis could have the wrong one of two very large values, and a year from October to September was drawn outside its chart. Three smaller ones: figures for many years or in another unit were not counted, and a smoke check asked twice. All are fixed, those in the portal with tests. The last two wording fixes were not reviewed again.

The chart of Ireland has the eleven years of Table 1 in its report, from 1918 to 2022. Its points agree with the quotes that the engine took from that table; the PDF itself was not compared again.

### Known limitations

- Small states are not on the map. They are named below it and are in the table.
- Figures for more than a year, such as an average from 1990 to 2020, are not in the charts. The number of them is stated.
- The steps of the map hold about as many countries each, so their widths differ. The legend shows them.

## M4: signing in and restricted documents, 2026-12-31

![Signed in as a researcher](images/m4-signed-in.png)

[Clip](images/m4-sign-in.mp4), [the same as a visitor](images/m4-visitor.png), [a restricted document](images/m4-restricted-document.png), [signed out](images/m4-signed-out.png), [on a phone](images/m4-signed-in-phone.png). Both restricted reports are published openly in reality; they are restricted here only for the demo.

### What works

- People sign in to the portal with their CMS account. A researcher also finds their own restricted documents; reviewers and editors find all. Everybody else sees no trace of them, not even in a count.
- This holds for the search, the figures and their export, the overview, the comparison and the document pages. Whatever is restricted says so.
- Reviewing stays in the CMS, on the tab **Figures** and in the workflow.
- A role that is taken away counts from the next page on.

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | 1,203 tests pass |
| CMS: phpcs, PHPStan, PHPUnit, composer audit | 155 tests pass, no advisories |
| Portal: ESLint, tsc, Vitest | 69 tests pass |
| Portal in a browser, light and dark, 1280 and 320 pixels wide, with axe | 58 tests pass |
| Smoke test on a stack installed from empty volumes, where four roles sign in through Drupal, after the fixes of the review | 142 of 142 pass |
| The same on GitHub, with the merged engine, CMS and portal | 142 of 142 pass |

**Not run:** load tests, a screen reader used by a person, other browsers than Chromium, HTTPS, an update of an older installation with documents.

### Review

A separate reviewer found three things that had to change. The update could cancel that a document is read again. The README left out a step of the update. And the first fix needed a file in the CMS that the engine already had. Four smaller ones: empty secrets without a warning, smoke checks that a broken page would have passed (twice), and no word on files that need the session of the CMS. All are fixed; the last three of these fixes were not reviewed again.

**The reviewer did not check who may read what, nor the sign-in itself,** and said so both times. Only the author has read that part against the specification, and the tests above cover it. Somebody else should look at it before a deployment.

### Known limitations

- A restricted document cannot be shared with chosen people.
- Signing out of the portal does not end the session in the CMS. The portal says so.
- Files are opened from the CMS, with the session there. If it has ended before that of the portal, the page of the document says where to sign in again.
- After eight hours, people sign in again.
- `/jsonapi/user/user` in the CMS lists the names of accounts to everybody, as before ([threat model](threat-model.md#accepted-for-now)).

### Verify by hand

1. In the CMS, create a user with the role Researcher. As this user, create a restricted document, and publish it as in [M3](#verify-by-hand-7).
2. Open <http://localhost:8091> in a private window. The document is not there.
3. Choose **Sign in** and use the account of the researcher. The document is there, marked **Restricted**.
4. Do the same as another researcher: it is not there. As a reviewer: it is.
5. Take the role away from the reviewer in the CMS, and reload the portal. It asks to sign in again.

## M5: answers to questions, 2027-01-02

![An answer in the words of the report](images/m5-ask.png)

[Clip](images/m5-ask.mp4), [a question that the reports do not answer](images/m5-ask-no-answer.png), [on a phone](images/m5-ask-phone.png)

### What works

- The portal has a page **Ask**. A language model on the same machine answers from the five passages that fit best, or says that they do not tell.
- An answer is the sentence of the report, with its page and a link. The model only chooses it, and nothing that it writes is shown.
- The model only gets passages that the reader may see. The engine checks that again after the model has replied.
- The model has no route to the internet, no tools and no secrets. It is optional.

### How good it is

40 questions, written and committed before the code, and asked once. "Right" means that the first quote has the expected number. What the page shows changed after the reviews; the final code ran again on the same replies, with the same result:

| | |
|---|---|
| Answer in a report: right | 24 of 30 |
| Answer in a report: no answer | 5 of 30 |
| Answer in a report: **wrong** | 1 of 30 |
| No report has the answer: refused | 10 of 10 |
| The page with the answer was among the five passages | 29 of 30 |
| Time for an answer | 22 s in the middle, 30 s at most |

They ask for single facts, in words close to those of the reports, and one developer wrote them. [Details and limits](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md).

### Test results

| Check | Result |
|---|---|
| Engine: Ruff, mypy strict, migrations, pytest | 1,901 tests pass |
| Portal: ESLint, tsc, Vitest, and in a browser, light and dark, 1280 and 320 pixels wide, with axe | 70 unit and 76 browser tests pass |
| Smoke test on a stack installed from empty volumes, with a stand-in for the model | 147 of 147 pass |
| The same on that stack with the real model, which skips two checks that need the stand-in | 145 of 145 pass |

These two smoke tests ran after the fixes of the first review. After the last one, the whole test ran again on GitHub with the merged engine and portal and the stand-in: all 147 checks passed (run 53218666281).

**Not run:** a machine without a graphics card, several readers at once, load tests.

### Found while testing

- With a context of 8,192 tokens the model did not fit into the graphics card, and wrote one to three tokens a second. It has 4,096 now.
- The model server keeps every prompt, in up to 8 GB of memory. It was stopped for that in the middle of the evaluation, and the prompts can have restricted text. That is switched off.
- The first questions after a start failed, because loading the model took longer than the engine waits. It now loads at the start, and is `healthy` after about three minutes.

### Review

A separate reviewer found four things that had to change. A document that was withdrawn while the model worked could still be quoted to a reviewer. A revision that arrived during the search was not noticed. The check of the numbers accepted 5% for −5%, and 5 million for 5. And it accepted 5% where the report says 5 to 10%. Eight smaller ones: odd replies of the model, one time limit for all tries, the step for an older `.env`, a start that could report success after a failure, a smoke check that passed without an answer, a wrong median, hidden headings, and a short question that vanished. All are fixed, those in the engine and the portal with tests.

Two more reviews found further sentences of the model that passed the check of the numbers and said something else. So the page no longer shows what the model writes, but only the sentence of the report. That check is gone. A fourth review found that the engine could take "were not approved" for the copied "were approved", if both are in the report. Now the same sentence comes first, and the order of the words counts. A fifth one added "− 5%" with a space, and "$5" beside "$5 million". A sixth one showed that no order of sentences settles every such pair (`.5` and `5`, MW and mW). So the closest kind of copy counts, and if it could be either of two sentences, there is no answer. The seventh and eighth showed the cause behind all of these: the engine ruled out the right sentence for a small difference (a capital, an article, a hyphen, `1 200`), and was then sure of the only one left. Now a sentence must be much like the copy to be returned, but only a little like it to cast doubt. A ninth one measured it on the 105 real pages: 2 of 7,628 altered copies still gave a sentence with another meaning, after a year was changed. Now the words also have to follow each other, and a sentence with another number is a doubt as well. After that, none of about 30,000 altered copies did, and in the tenth review none of 9,675 others. A new test repeats a part of this. All saved replies give the same results.

Known limit: if the report writes `1 200` and the model `1,200`, or the other way round, there is no answer.

### Which model

A smaller model, Qwen 3.5 with 2 billion parameters, got the 40 unseen questions as well. It was right 26 times of 30, and Granite 24 times. The median time for a question was 13.0 s, and 21.6 s for Granite. But it answered 3 of the 10 that no report answers, and Granite none. Over all 62 questions, each misled four times. That does not decide it, so Granite stays ([comparison](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md#why-this-model)).

### Security

- A document can contain orders for the model. It cannot do anything but choose a sentence, and what it writes is never shown. But a document that lies is quoted correctly.
- Nothing proves that the sentence answers the question. The page says so.
- The check of who may read what is covered by tests in the engine and by three smoke checks. One of them counts what the model got.

### Known limitations

- One question at a time. Others are told to come back.
- An answer is in the language of the report. A row of a table can be hard to understand without its page.
- Only words are compared, so a question in another language or with other words may find nothing.
- Figures that the engine has already read, and that people confirmed, are not used.

### Verify by hand

1. Turn on the profile `ai` ([how](deployment.md#answers-to-questions)), and wait until `docker compose ps model` says `healthy`.
2. Publish a public report, open <http://localhost:8091/ask>, and ask for a number that is in it. Follow the link, and compare the page.
3. Ask for something that is not in it.
4. Restrict the report and ask again. It is no longer among the passages.
