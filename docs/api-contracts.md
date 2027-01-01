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

Under `/v1`. Breaking changes get a new prefix. Only the CMS worker can reach the engine, and from M4 the server of the portal; the proxy does not expose it. `GET /health` needs no signature.

| Endpoint | Purpose | Success |
|---|---|---|
| `POST /v1/documents` | Register a published revision. Multipart: `metadata` (JSON) and `file` | `202` with `job_id`; `200` with the existing job if already known |
| `GET /v1/documents/{uuid}/status` | State of the newest revision | `200`; `404` if the engine does not have it |
| `POST /v1/documents/{uuid}/revisions/{revision_id}/reprocess` | Read the file of the newest revision again, for example with a newer version of the engine. The new text replaces the old one | `202` with the new job; `200` with the present one if it is not finished; `404` with `unknown_document` if the engine lacks this newest revision or its file. The CMS registers the document first if it can read the file, and asks for this if that started no job |
| `POST /v1/documents/{uuid}/observations/search` | The figures in the newest revision, page by page | `200`; `404` if the engine does not have the document |
| `POST /v1/documents/{uuid}/observations/review` | Confirm or reject up to 100 figures | `200` with the new `counts`; `409` with `observations_changed` if one of them is gone because the file was read again, and then none is changed; `404` if the document was withdrawn |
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
  "owner": "5d20...",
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

An unknown or missing `access_level` is stored as `restricted`. `owner` is the UUID of the account that the document belongs to, or `null`; it decides who else may read a restricted one. `source_url` is a citation; the engine never requests it.

**Idempotency.** The key is `document_uuid`, `revision_id` and `file.sha256`. A lower `revision_id` than the latest known gets `409`, so a delayed retry cannot replace newer content. The newest `revision_id` with a different file also gets `409`. If the last job of the newest revision failed with `retryable: true`, sending it again starts a new job and returns `202`. Sending a known revision with another `owner` changes only that.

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
  "warnings": [], "observations": null
}
```

`observations` has the number of figures by status, once the document was read: `{"accepted": 53, "needs_review": 31, "confirmed": 0, "rejected": 0}`.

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
| `figures_incomplete` | Not the whole text was searched for figures, because it took too long or there were more than 50,000. The text itself is complete |
| `domain_unsupported` | There is no pack for the `domain` of the document, so nobody looked for figures. Without a domain, all packs are used |
| `pages_without_text` | PDF: some pages show something, but no text that can be read. `source_format` in the database lists them |

The character `�` marks each place in a line of text where something is missing. So `1`, a formula and `2` become `1�2`, which is not a number, and need no review. Only what lies beside the text leaves no mark, such as a floating picture.

### Figures

The search takes a JSON body, because a signature does not cover a query string: `{"status": "needs_review", "after": 0, "limit": 50}`. All fields are optional, and `limit` is at most 100. `next` is the `after` of the next page, or `null`.

```json
{
  "document_uuid": "7f1c...", "revision_id": 42,
  "counts": { "accepted": 53, "needs_review": 31, "confirmed": 0, "rejected": 0 },
  "items": [{
    "id": 812,
    "indicator_key": "environment.forest_cover", "indicator": "Forest cover",
    "measure_key": "area", "measure": "Forest area",
    "value": "808848", "unit": "ha",
    "raw_text": "808,848 ha", "quote": "In 2022, the forest area of Ireland was 808,848 ha.",
    "period": "2022", "period_start": "2022-01-01", "period_end": "2023-01-01",
    "place": "Ireland", "place_code": "IE",
    "page": 9, "block": null, "row": null, "headings": [],
    "method": "text", "doubts": [], "confidence": 0.95, "status": "accepted",
    "pack_version": "1.0.0", "schema_version": 1,
    "conflicts": [{ "document_uuid": "a03e...", "id": 97, "value": "800000", "unit": "ha", "page": 4, "row": null, "status": "confirmed" }]
  }],
  "next": null
}
```

- The conflicting figure in this example is made up.
- `value` is text, so that no digit is lost. `period_end` is the day after the last.
- `counts` here, and `observations` in the status, are `null` if nobody has looked for figures: the file was not read yet, its domain has no pack, reading it left no time, or it was last read before the engine could look for figures. Reprocessing looks for them. Zero means that there are none.
- What the document does not say is `null`. A place without a code is not in our list.
- `doubts` says why a figure needs a person. [ADR 7](adr/0007-confidence-and-review.md) explains them.
- `conflicts` has up to five figures of current revisions, also in the same document, for the same measure, unit, place and period that differ by more than 1% of the larger one. If there are more, it has those that differ most: the lowest of the lower ones and the highest of the higher ones, up to five in all. Rejected figures have no conflicts and are none. **They can come from restricted documents. The CMS must check access to each before it shows anything of it.**

A decision is `{"decision_id": "<new UUID>", "ids": [812], "decision": "confirmed", "reviewer": "<UUID of the user>"}`, or `rejected`. The answer has the new `counts`. The CMS has checked that this user may decide. It is about exactly these figures. The last decision counts, and all are kept. If the answer gets lost, the CMS sends the same `decision_id` again, and the engine changes nothing the second time. It also holds when the same file is read again and the figure has the same reading, quote and position there. Otherwise a person decides anew.

## Portal to engine

Four questions, signed [in the same way](#request-signing) with a key of the portal. That key opens nothing else, and the key of the CMS does not open them. The portal calls them from its server; a browser never sees the key. The answers hold **only documents that the reader may see**, also in every count. [ADR 8](adr/0008-roles-and-search.md) says who sees what.

### Who asks

Search, figures and answers take an optional field `reader`: a pass that the CMS signed for the person who is signed in. Without it, the answer is that for a visitor: public documents only. The key of the portal alone never opens more.

A pass is `<content>.<signature>`. The content is unpadded base64url of `{"reader": "<UUID of the user>", "restricted": "own" | "all", "expires": <Unix seconds>}`. The signature is the hex HMAC-SHA256 of `nuruiq-reader-1`, a line feed and the content as sent, with a secret that only the CMS and the engine have. Both test against the same `reader_vector.json`.

A wrong or expired pass gets `403` with `invalid_reader`, not an answer with less in it.

### Search

`POST /v1/search`

```json
{ "q": "forest cover", "countries": ["IE"], "years": [2022, 2023], "sort": "relevance", "offset": 0, "limit": 20 }
```

- All fields are optional. Without `q` it lists all documents, the newest first.
- All words of `q` must be in one passage, or in the title, the countries and the headings above it. Quotation marks search for a phrase. Nothing else is special.
- Filters: `bundles`, `domains`, `countries`, `indicators`, `languages`, `years`. Within one, any value is enough; different filters must all match.
- `sort` is `relevance` or `newest`. `limit` is at most 50, `offset` at most 9,900.

```json
{
  "total": 1,
  "items": [{
    "document_uuid": "7f1c...", "title": "...", "bundle": "research_report", "domain": "environment",
    "countries": ["IE"], "indicators": ["environment.forest_cover"], "language": "en", "licence": "CC-BY-4.0",
    "publication_date": "2023-06-01", "source_url": "https://...", "is_restricted": false, "is_doubtful": false, "is_cut": false,
    "passages": [{
      "page": 9, "row_start": null, "row_end": null, "block_start": null, "block_end": null, "headings": [],
      "text": [{ "text": "the ", "is_match": false }, { "text": "forest", "is_match": true }]
    }]
  }],
  "facets": { "countries": [{ "key": "IE", "name": "Ireland", "count": 1 }], "years": [{ "key": 2023, "name": null, "count": 1 }] }
}
```

- `passages` has up to three. `text` is what the document says, in parts. It is not HTML and must be escaped. In a table, ` | ` stands between the cells.
- A facet counts what the other filters leave, so it still offers the values that were not chosen. It has the 300 most frequent ones at most, and does not say if there are more.
- `indicators` names those with a figure that is `accepted` or `confirmed`.
- `is_doubtful`: the text may be wrong, and nobody has checked it. `is_cut`: only the beginning of the document is searched. That is so after 9,000 passages of up to 4,000 characters, or after five million characters, counting the title, countries and headings once for each passage.
- `503` with `search_unavailable`: there is no index, it is being built for the first time, or it is too far behind.

### Figures for readers

`POST /v1/observations/search`

```json
{ "document_uuid": "7f1c...", "measures": ["environment.forest_cover.area"], "places": ["IE"], "from_year": 2010, "to_year": 2023, "offset": 0, "limit": 50 }
```

- All fields are optional. `document_uuid` asks for one document, in its order. Otherwise the order is measure, place, then the newest period first.
- `"newest": true` leaves, for each measure and place, only the figures of the newest period that has begun. The newest is the one that starts last, so 2023 comes before 1990 to 2024. If they disagree, all of them are there. Figures without a period or a known place are left out. The other filters apply first.
- The years find every figure whose period touches them, and none without a period. `limit` is at most 5,000, `offset` at most 10,000.

```json
{
  "total": 1,
  "items": [{
    "id": 812, "document_uuid": "7f1c...",
    "indicator_key": "environment.forest_cover", "indicator": "Forest cover", "measure_key": "area", "measure": "Forest area",
    "value": "808848", "unit": "ha", "quote": "In 2022, the forest area of Ireland was 808,848 ha.",
    "period": "2022", "period_start": "2022-01-01", "period_end": "2023-01-01", "place": "Ireland", "place_code": "IE",
    "page": 9, "block": null, "row": null, "is_confirmed": false,
    "conflicts": [{ "id": 97, "document_uuid": "a03e...", "value": "800000", "unit": "ha", "page": 4, "row": null }]
  }],
  "documents": {
    "7f1c...": { "title": "...", "bundle": "research_report", "is_restricted": false },
    "a03e...": { "title": "...", "bundle": "dataset", "is_restricted": false }
  },
  "measures": [{ "key": "environment.forest_cover.area", "indicator": "Forest cover", "measure": "Forest area", "count": 1 }],
  "places": [{ "key": "IE", "name": "Ireland", "count": 1 }]
}
```

- The conflicting figure in this example is made up.
- Only figures that are `accepted` or `confirmed`, in the newest revision. Doubtful ones are not even counted. `is_confirmed` says whether a person looked at it.
- `conflicts` names only documents that the reader may see, so it can be shorter here than in the CMS.
- `documents` names every document in the items and their conflicts.
- `measures` and `places` count what the other choices leave. Figures without a known place are not in `places`.
- It reads the database and not the index, so a change counts as soon as the engine knows it.
- `503` with `figures_unavailable`: the answer took more than five seconds. Without the database it is `unavailable`, as for every signed request.

### Answers

`POST /v1/answers` asks a language model about the passages that fit a question best ([ADR 10](adr/0010-answers.md)).

```json
{ "question": "What was the forest area of Ireland in 2022?" }
```

- `question` has 3 to 300 characters. `reader` is [as above](#who-asks).

```json
{
  "status": "answered",
  "statements": [{
    "text": "The forest area of Ireland was 808,848 hectares in 2022.",
    "quote": "In 2022, the 4th National Forest Inventory (NFI) estimated the area of forest to be 808,848 hectares or 11.6% of the land area, excluding inland water bodies.",
    "source": 0
  }],
  "sources": [{
    "document_uuid": "7f1c...", "title": "...", "bundle": "research_report", "is_restricted": false, "is_doubtful": false,
    "page": 8, "row_start": null, "row_end": null, "block_start": null, "block_end": null, "headings": []
  }],
  "model": "granite4.2:3b"
}
```

- `status` is `answered`; `insufficient`, if the passages do not say it; or `unverified`, if the model wrote something that is not in them. Only the first one has statements.
- `sources` are all passages that the model read, the best first. `source` is a place in that list.
- `quote` is the text of the document. `text` is written by the model and can be wrong. Its numbers are in the quote, the title or the headings, with the same sign, percent sign and words such as "million". Other units are not compared.
- The model has 90 seconds. `503` with `model_busy`: somebody else's question is being answered; `documents_changed`: a document that was used is not the same any more; `answers_unavailable`: there is no model or no search.

### Domains

`GET /v1/domains` tells what the [domain packs](domain-packs.md) say about a dashboard: which measures, in which order.

```json
{
  "domains": [{
    "key": "environment", "name": "Environment",
    "dashboard": [{ "key": "environment.forest_cover.share", "indicator": "Forest cover", "measure": "Forest as a share of the land area", "unit": "%" }]
  }]
}
```

## Portal to CMS

The portal reads documents through JSON:API, for a visitor without credentials and for a person who is signed in with their token. The CMS applies the same rules as on its own pages.

**Signing in** is OAuth 2 with an authorization code and PKCE ([ADR 9](adr/0009-signing-in.md)). The portal is the client `portal`, with a secret.

| Endpoint of the CMS | Who calls it | Notes |
|---|---|---|
| `GET /oauth/authorize` | The browser | Scope `portal`; `state` and a `S256` challenge. The CMS asks for the password. It sends the browser back to `/signed-in` of the portal, and to no other address |
| `POST /oauth/token` | The server of the portal | Returns a token for eight hours, without one for renewal |
| `GET /portal/reader` | The server of the portal, with `Authorization: Bearer` | `{"name": "...", "restricted": "own", "pass": "..."}`. The pass is valid for two minutes, so the portal asks for each page. `401` or `403`: the token has ended |
| `POST /portal/sign-out` | The same | `204`; the token is worth nothing afterwards |

The scope only allows reading what that person may read. An editor's token cannot edit, and that of an administrator opens no administration page. The last two endpoints accept a token and not the cookie of the CMS.

## Errors

RFC 9457 `application/problem+json`, with `type`, `title`, `status`, `detail` and `correlation_id`. The CMS retries `408`, `429`, `5xx` and network errors with exponential backoff and jitter. It does not retry other `4xx`, neither when sending nor when polling, except that a `404` while polling makes it send the document again.

## Draft: events inside the engine

`document.registered`, `document.extracted`, `observations.extracted`, `document.indexed`, `document.removed`, `job.failed`. Each has `event_id`, `occurred_at`, `document_uuid`, `document_version_id`, `correlation_id` and `schema_version`. They are Celery task messages, private to the engine. They carry identifiers, not content.
