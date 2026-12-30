# API and event contracts

## Available now: CMS

| Endpoint | Notes |
|---|---|
| `GET /health` | `200 {"status":"ok"}`, or `503 {"status":"unavailable"}` without a database. Reveals nothing else |
| `GET /jsonapi/node/{type}` | JSON:API 1.1, read-only. Types: `research_report`, `article`, `publication`, `dataset`, `project`, `organisation` |
| `GET /jsonapi/taxonomy_term/{vocabulary}` | `field_key` is the stable identifier; names may change |

Anonymous callers see published public content. `processing_status` appears only with the permission to view it. Use UUIDs as identifiers, never `nid`.

The proxy sets `X-Correlation-ID` on every response and passes it to the CMS. A value sent by a client is replaced.

## CMS to engine

Under `/v1`. Breaking changes get a new prefix. Only the CMS worker can reach the engine; the proxy does not expose it. `GET /health` needs no signature.

| Endpoint | Purpose | Success |
|---|---|---|
| `POST /v1/documents` | Register a published revision. Multipart: `metadata` (JSON) and `file` | `202` with `job_id`; `200` with the existing job if already known |
| `GET /v1/documents/{uuid}/status` | State of the newest revision | `200`; `404` if the engine does not have it |
| `POST /v1/documents/{uuid}/revisions/{revision_id}/reprocess` | Read the file of the newest revision again, for example with a newer version of the engine. The new text replaces the old one | `202` with the new job; `200` with the present one if it is not finished; `404` with `unknown_document` if the engine lacks this newest revision or its file. The CMS then sends it, and asks again if that started no job |
| `DELETE /v1/documents/{uuid}/revisions/{revision_id}` | Withdraw a document: this revision, all before it, and everything derived from them. For unpublishing, archiving, deletion, and a document whose file was taken away | `204`, also when unknown or repeated |

Changed metadata, including `access_level`, arrives with a new revision.

```json
{
  "schema_version": 1,
  "document_uuid": "7f1c...",
  "revision_id": 42,
  "bundle": "research_report",
  "title": "...",
  "access_level": "public",
  "language": "en",
  "licence": "CC-BY-4.0",
  "publication_date": "2025-06-01",
  "domain": "environment",
  "countries": ["KE"],
  "source_url": "https://...",
  "file": { "name": "report.pdf", "sha256": "...", "bytes": 123456 }
}
```

The parts must be named `metadata` and `file`. The file may have 50 MiB. Its hash and size must match the metadata, or the answer is `422`. The extension of `file.name` selects the extractor.

An unknown or missing `access_level` is stored as `restricted`. `source_url` is a citation; the engine never requests it.

**Idempotency.** The key is `document_uuid`, `revision_id` and `file.sha256`. A lower `revision_id` than the latest known gets `409`, so a delayed retry cannot replace newer content. The newest `revision_id` with a different file also gets `409`. If the last job of the newest revision failed with `retryable: true`, sending it again starts a new job and returns `202`.

**Removal.** The engine remembers the highest withdrawn revision and answers `409` with `revision_removed` to that one and all before it, even if it never saw the document. So a registration that was delayed cannot bring back what was withdrawn. A newer revision is accepted, and a removal that arrives after it leaves it alone. The CMS repeats a removal until it gets `204`, whatever else the answer is, and before it sends a newer revision.

### Request signing

| Header | Value |
|---|---|
| `X-Nuruiq-Key-Id` | Which secret was used; allows rotation without downtime |
| `X-Nuruiq-Timestamp` | Unix seconds; rejected outside ±300 s |
| `X-Nuruiq-Nonce` | 128 random bits; each is accepted once. Kept in PostgreSQL for 660 s, longer than any timestamp is valid. Without the database the answer is `503` |
| `X-Nuruiq-Content-SHA256` | Hash of the exact body; for an empty body, the hash of nothing |
| `X-Nuruiq-Signature` | Hex HMAC-SHA256 of: method, path, key id, timestamp, nonce and content hash, joined by `\n` |

A query string is not covered, so requests with one are refused. Both repositories test against the same `signature_vector.json`.

Compare in constant time. The engine verifies the signature before it reads the body. A retry uses a new nonce and timestamp.

### Status

`queued`, `processing`, `needs_review`, `completed`, `failed`. The CMS adds `not_submitted` for documents that the engine does not have, and `removing` for those that it still has to delete. `failed` carries a stable `error_code` and `retryable`, and never a stack trace.

```json
{
  "job_id": "0b9e...", "document_uuid": "7f1c...", "revision_id": 42,
  "status": "failed", "attempts": 1,
  "error_code": "malformed_file", "error_detail": "Record 7, line 9: ...", "retryable": false,
  "warnings": []
}
```

| `error_code` | Meaning |
|---|---|
| `unsupported_format` | No extractor for this extension yet. Retryable, because a later version may have one |
| `content_mismatch` | The content is not what the extension says |
| `malformed_file`, `empty_document`, `too_large` | The file cannot be used as it is |
| `encrypted_file` | The file needs a password |
| `no_text` | There is nothing to read, as in a scanned document |
| `timeout`, `internal_error`, `worker_lost` | Retryable |

`warnings` can hold:

| Warning | Meaning |
|---|---|
| `encoding_guessed` | The text was not valid Unicode and was read as Windows-1252 |
| `delimiter_ambiguous` | The table can be read in more than one way, for example `1,50;2,50`, or its first row has fewer fields than the others, as with a title above the table. The status is `needs_review`, and the text must not be used until a person has decided |
| `tracked_changes` | A Word file has changes that nobody has accepted or refused, in its text or its format. It is read as if all were accepted. The status is `needs_review` |
| `shifted_text` | Digits are not in line with the others and Unicode has no character for that, or they are shown in reverse. So `103` might be 10³. In a PDF, a raised digit stands between two lines and could belong to either, is hardly raised, or belongs to no line. The status is `needs_review` |
| `struck_text` | Text is crossed out. The status is `needs_review` |
| `text_box_moved` | The text of a box that stood in a line follows after its paragraph |
| `merged_cells` | A value that covers several cells of a table is in the first one; the others are empty |
| `nested_table` | A table inside a cell or text box became plain text there |
| `hidden_text` | Text that a reader does not see was left out: hidden in Word; in a PDF also invisible, in the colour of its background, outside the page or covered |
| `equations_omitted`, `fields_omitted`, `symbols_unreadable`, `notes_omitted`, `graphics_omitted`, `embedded_file_omitted`, `extension_omitted`, `reading_aids_omitted` | Equations, fields without a stored result, characters of symbol fonts, footnotes and endnotes, pictures and charts, inserted files, content of newer programs, or the reading above East Asian characters were left out |
| `recognized_text` | PDF: a picture fills the page, and the text comes from character recognition, which makes mistakes. The status is `needs_review` |
| `characters_guessed` | PDF: a font does not say which characters it shows. The status is `needs_review` |
| `overlapping_text` | PDF: different texts lie on each other, or a line or a small mark stands inside of a number that may be two. The status is `needs_review` |
| `right_to_left` | PDF: text in a script such as Arabic, whose order may be wrong. The status is `needs_review` |
| `damaged_content` | PDF: a part of the file is damaged or ends too early, or a font or a setting is missing. Text may be missing, wrong or outdated. The status is `needs_review` |
| `columns_separated` | PDF: text in columns was read one column after the other |
| `annotations_omitted` | PDF: a note or form field has a text that the page does not show, or shows differently |
| `pages_without_text` | PDF: some pages show something, but no text that can be read. `source_format` in the database lists them |

The character `�` marks each place in a line of text where something is missing. So `1`, a formula and `2` become `1�2`, which is not a number, and need no review. Only what lies beside the text leaves no mark, such as a floating picture.

### Errors

RFC 9457 `application/problem+json`, with `type`, `title`, `status`, `detail` and `correlation_id`. The CMS retries `408`, `429`, `5xx` and network errors with exponential backoff and jitter. It does not retry other `4xx`, neither when sending nor when polling, except that a `404` while polling makes it send the document again.

## Draft: events inside the engine

`document.registered`, `document.extracted`, `observations.extracted`, `document.indexed`, `document.removed`, `job.failed`. Each has `event_id`, `occurred_at`, `document_uuid`, `document_version_id`, `correlation_id` and `schema_version`. They are Celery task messages, private to the engine. They carry identifiers, not content.

## Draft for M4 and M5: web to engine

`GET /v1/search`, `GET /v1/observations`, `GET /v1/indicators`, `GET /v1/domains/{key}/dashboard`, `POST /v1/answers`. Every observation and every answer includes `sources[]` with document UUID, version, and page or section.
