# Threat model

First version, December 2026. Review it at each milestone.

**What matters most:** restricted documents, the integrity of published figures and their sources, staff accounts, service secrets.

**Who might attack:** anonymous visitors, a curious or compromised researcher account, the author of a malicious document, a compromised dependency.

**Trust boundaries:** internet to proxy; proxy to CMS; CMS to engine; document content to parsers; document content to language model.

## Controls in place

| Threat | Control | Evidence |
|---|---|---|
| Restricted document read by the public | Node access grants, applied in the database | PHPUnit and smoke test: page, file, JSON:API item and list |
| Restricted document exposed by the default grant after installation | The module rebuilds grants when installed | Regression test and smoke test on a clean install |
| Missing or unknown access level | Treated as restricted | PHPUnit |
| File fetched by guessing its URL | Private storage outside the web root; Drupal checks access to the parent document | Smoke test |
| Someone publishes their own unreviewed work | Submit, approve and publish belong to different roles | PHPUnit, for each role and state |
| Text altered while it is published | Approving and publishing are refused if anything differs from the latest reviewed revision | PHPUnit; smoke test through the real edit form |
| Old revision put back online, with its old access level: revert forms, bulk actions, cancelling an account | Checked when a node is saved, not per form. Only the newest and the live revision can be saved as approved, published or archived, and the first two only unchanged; anything else becomes a draft. The document is locked from the check to the commit | PHPUnit for each way; smoke test through both revert forms and with two simultaneous saves |
| Reviewer approves something other than what they read | The approval form carries the revision it was opened with; an outdated one is refused | PHPUnit and smoke test |
| Forged processing status | Read-only for everyone, administrators included | PHPUnit |
| Data changed through the API | JSON:API is read-only | Smoke test: `405` |
| Host header attack | Trusted host patterns | Smoke test: `400` |
| Client IP spoofing | The proxy overwrites `X-Forwarded-For`; Drupal trusts only private networks | Configuration |
| Password guessing | Drupal flood control; the proxy limits `/user/login` per address | Configuration, not load-tested |
| Database reached from elsewhere | Internal network, no published port | Compose file |
| Container escape | Unprivileged user, all capabilities dropped, no new privileges (CMS) | Compose file |
| Secrets in Git | Generated `.env`, ignored; `_FILE` variables for production | `git check-ignore` |
| Forged, altered or replayed ingestion request | HMAC over method, path, time, nonce and body hash, checked before the body is read. Used nonces are in PostgreSQL, so restarting Redis or the engine forgets none | pytest, one case per tampered part; smoke test |
| Stolen ingestion key | Only the CMS worker and the engine hold it; the web server does not, and cannot reach the engine | Smoke test |
| SSRF through a document's URL | The engine never fetches a URL, and has no route out | Smoke test: no internet access |
| Engine told that a restricted document is public | The rule that guards the page also fills the metadata; anything but `public` becomes `restricted` on both sides; a late old revision cannot restore its level | PHPUnit, pytest, smoke test |
| Disguised or malformed CSV | Content is checked; strict parsing; limits on size, rows, columns, cell and record length, and time; read-only container without capabilities | pytest |
| Hostile Word file: decompression bomb, entities, external files, endless nesting | Unpacked bytes are counted, not believed; any XML document type is refused; limits on depth, columns, record length, time and memory per process; no internet access | pytest; the public test files of Apache POI |
| Hostile PDF: decompression bomb, endless nesting, damaged structure | Parser written in Python; limits on pages, characters, drawings, time and memory per process; every error of the library becomes a lasting error code; its table of names is emptied for each file, because it would grow for ever | pytest; public test files of pdf.js and pdfplumber; damaged files |
| Text that only a program sees: under black bars or other opaque shapes, invisible, in the colour of its background, outside the page | Left out, with the warning `hidden_text`. Exceptions are listed in the [progress notes](progress.md#m2-pdf-files-2026-12-29) | pytest; smoke test; comparison with rendered pages, public and random |
| Conflicts that tell of a restricted document | The engine names them only to the CMS. The CMS stores a UUID and IDs, checks access for each viewer, and shows only what the current revision says | PHPUnit; smoke test |
| Restricted document found by a search, or told by a count or filter | The access level is a part of the query. A document whose change the index does not have yet is left out. Without a pass that the CMS signed for a reader, the portal key opens only public documents | pytest with a real OpenSearch |
| Restricted text in an answer, or in what a model reads | The access rule is a part of the question to the index. The documents are checked again after the model has replied | Engine tests read each prompt; the smoke test does the same on the whole stack |
| A document tells the model what to do | The model has no tools, no secrets and no route out. It reads only what the reader may see anyway. Excerpts end with a mark that no document can know. What it writes is shown only with a real quote, and as text | Engine and browser tests |
| A model invents a figure or a source | The quote is taken from the document, and each number of the answer has to be in it. Otherwise there is no answer | Engine tests, [evaluation](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md) |
| Questions keep the model busy | One at a time; six a minute for each address, with a reserve of ten | Engine test |
| Restricted document shown by the portal | The portal asks the CMS for each page as the visitor or the person who is signed in, and keeps nothing between requests. Pages are sent with `no-store`. Restricted and unknown documents get the same answer | Browser tests, smoke test |
| Script in a document's text or title runs in the portal | Everything from a document is shown as text; links must be `http` or `https`; the Content Security Policy runs only our own scripts | Vitest, browser tests |
| Restricted or doubtful figure in the portal, or told by a count or a contradiction | The engine gives the portal only accepted and confirmed figures of documents that the reader may see, and counts and compares only those. The link to a source asks the CMS first | pytest, smoke test |
| Formula in an exported table | A cell that starts like a formula gets an apostrophe before it; plain numbers stay as they are | Vitest |
| Forged, altered or old pass for a reader | HMAC with a key that the portal does not have; valid for two minutes; refused rather than answered with less | pytest, PHPUnit, smoke test |
| Stolen token of the portal | It only reads, whatever the role, and ends after eight hours, on signing out, and when the roles of the account change. Scripts cannot read the cookie | PHPUnit, smoke test |
| Sign-in started or finished by somebody else | `state` and the PKCE verifier stay in the browser that started it; the CMS sends codes only to the fixed address of the portal | Browser tests |
| Link that leads out of the portal after signing in | Only a path of the portal is accepted, checked after it was normalised | Vitest |
| A right that was taken away | The portal asks the CMS for each page | Smoke test with a reviewer who loses the role |
| Portal broken into | Its key opens only the search and the figures of public documents. The attacker could read what people who use it then may read, and change nothing. It reaches no database. Its file system is read-only | Smoke test, Compose file |
| Portal flooded with searches | The proxy limits requests per address | Configuration, not load-tested |
| A figure in a report that nobody measured: a plan, a target, a share of something else | Accepted only from a confidence of 0.8, which needs rules that know every word that they see around it. Others need a person, or are dropped below 0.05. The confidence is a ranking, not a probability ([ADR 7](adr/0007-confidence-and-review.md)). It lowers the risk and does not remove it: a rule can misread a word or a scale | pytest; labelled reports |
| A decision about a figure that is lost, repeated or moved to another figure | Queued in the database, sent with an ID that makes repeats harmless, tied to the exact reading of the figure | PHPUnit, pytest |
| Text that is made to keep the finder busy | It looks at the time between sections, stops when that is up, and says so; the text is stored. If a single section takes too long, the whole job fails with `timeout` | pytest; random text |
| Disguised file in the CMS | Every upload is checked: a PDF, Word or CSV file must have such content. The engine checks it again, thoroughly | PHPUnit; 131 public Word files |
| Vulnerable PHP packages | `composer audit` in CI | Failed on 2026-12-28 for `masterminds/html5` and `egulias/email-validator`; both updated the same day |

## Accepted for now

| Gap | Risk | Planned |
|---|---|---|
| A withdrawn document stays in the engine until the CMS worker reaches it, normally for seconds, during an outage for longer | For that time a search still finds it and shows a passage, though its page in the CMS is closed at once. The same goes for a document that became restricted. As soon as the engine knows, no search finds it, however far behind the index is | Accepted for M4. An alarm for a worker that is down comes with monitoring in M7 |
| Deleting a single old revision in the CMS does not remove it from the engine | The engine keeps earlier published versions until the document is withdrawn | Before anything reads old versions |
| Whoever writes a public report can put a wrong figure in it | It is accepted if it is written clearly. It is shown with its source, and with figures that disagree | Not planned: the platform says what a document states, not what is true |
| Backups keep withdrawn documents | A restore brings them back in the engine | M7: compare both sides after a restore |
| Traffic between the CMS worker and the engine is not encrypted | Someone inside that network could read documents, though not alter them | Before the two run on different machines |
| Python packages are locked with hashes but not scanned for advisories | A known flaw could go unnoticed | M7, with image scanning |
| No malware scan | Staff could download an infected file | Before production, see [ADR 5](adr/0005-no-malware-scan.md) |
| A badly redacted PDF | The original file still holds what is under a black bar, and anybody who may read the document can download it. Recognised text under a scan can also contain it; that ends as `needs_review` | The dashboard warns editors that the file itself still holds that text |
| The code for signing in is valid as long as the token, a limit of the module | It works once, and only with the verifier and the secret of the portal | Accepted |
| Signing out of the portal leaves the session in the CMS | The next person at a shared computer could sign in without a password | The portal says so |
| `/jsonapi/user/user` lists display names and UUIDs of accounts to everybody | Somebody learns the names of staff. The UUID opens nothing, because a pass must be signed | Before production |
| A model can misread a real quote, or follow a hidden instruction in the words of its answer | A wrong sentence above a right quote | The page names the model as the author and always shows the quote |
| HTTP only | Fine on localhost, unacceptable elsewhere | Before any deployment |
| No Content-Security-Policy | Less protection against script injection | M7 |
| No two-factor sign-in | Stolen staff passwords work | Before production |
| Images pinned by tag, not digest; no image scan | Supply chain | M7 |
| Audit trail is Drupal's log and revisions, in the same database | An administrator can erase it | M7: ship logs elsewhere |

## Ahead

| Threat | Design |
|---|---|
| The CMS and the engine disagree about who may see a document | Removals go before new documents and are never given up (done). A daily reconciliation compares both sides |
