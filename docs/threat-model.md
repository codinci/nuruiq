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
| Forged processing status | Read-only for everyone, administrators included | PHPUnit |
| Data changed through the API | JSON:API is read-only | Smoke test: `405` |
| Host header attack | Trusted host patterns | Smoke test: `400` |
| Client IP spoofing | The proxy overwrites `X-Forwarded-For`; Drupal trusts only private networks | Configuration |
| Password guessing | Drupal flood control; the proxy limits `/user/login` per address | Configuration, not load-tested |
| Database reached from elsewhere | Internal network, no published port | Compose file |
| Container escape | Unprivileged user, all capabilities dropped, no new privileges (CMS) | Compose file |
| Secrets in Git | Generated `.env`, ignored; `_FILE` variables for production | `git check-ignore` |
| Vulnerable PHP packages | `composer audit` in CI | No advisories on 2026-12-28 |

## Accepted for now

| Gap | Risk | Planned |
|---|---|---|
| An editor can change the text while moving Approved to Published | The published text may differ from what the reviewer approved. The revision history shows it, but nothing prevents it | Before production: reject content changes in that transition |
| Only the file extension is checked, not the content | A disguised file is stored, though never executed or served without an access check | M2, with parsing |
| No malware scan | Staff could download an infected file | M2: decide on ClamAV, which needs about 1 GB of memory |
| HTTP only | Fine on localhost, unacceptable elsewhere | Before any deployment |
| No Content-Security-Policy | Less protection against script injection | M7 |
| No two-factor sign-in | Stolen staff passwords work | Before production |
| Images pinned by tag, not digest; no image scan | Supply chain | M7 |
| Audit trail is Drupal's log and revisions, in the same database | An administrator can erase it | M7: ship logs elsewhere |

## Ahead

| Threat | Design |
|---|---|
| Forged or replayed ingestion requests | HMAC signature, timestamp, nonce ([contract](api-contracts.md#request-signing)) |
| SSRF through a document's URL | The engine never fetches URLs from documents or metadata |
| Hostile PDF or DOCX: decompression bomb, external XML entities, endless parsing | Separate worker with no internet access, time, memory and page limits, safe XML parsing |
| Formulas in exported CSV | Escape cells that start with `=`, `+`, `-` or `@` |
| Prompt injection in a document | Document text is data in a delimited block. The model has no tools and no secrets. Output must match a schema, and cited passages must exist. Assume injection will sometimes succeed, and limit what it can achieve |
| Restricted text leaking through AI answers | Filter by access level inside the retrieval query, before any text reaches the model |
| Leaks through counts, facets or caches | Same filter on aggregations; the scope is part of every cache key |
| Access removed but the index is stale | `PATCH` and `DELETE` take priority over new documents; a daily reconciliation compares both sides |
| Invented figures | Every value needs a source span in which that value occurs |
