# Plan

A milestone is done when its criteria are demonstrated, with real output recorded in [docs/progress.md](docs/progress.md).

| Milestone | State | Depends on |
|---|---|---|
| M0 Discovery and architecture | Done | |
| M1 Infrastructure and Drupal | Done | M0 |
| M2 Document ingestion | In progress | M1 |
| M3 Data intelligence | | M2 |
| M4 Search and frontend | | M3 |
| M5 AI and RAG | | M4 |
| M6 General-purpose platform | | M3, M4 |
| M7 Production readiness | | all |

## M1 Infrastructure and Drupal

- [x] An empty machine reaches a working CMS from exported configuration alone.
- [x] Six content types, seven vocabularies and the required document metadata.
- [x] Draft → Editorial Review → Approved → Published → Archived, with approval and publication held by different roles.
- [x] Processing status is stored apart from editorial status.
- [x] Restricted and unpublished documents do not reach the public through pages, files, listings or JSON:API.
- [x] Automated tests, coding standards and static analysis pass; the CI workflow is written.
- [ ] CI passes on GitHub. The first runs, on `main`, failed; the fixes are on `feature/m2-ingestion` ([progress](docs/progress.md#first-runs-on-github)).

## M2 Document ingestion

The thin path works: a CSV from publication to stored text. Next, in this order: 6, 5, 7, 8.

1. [x] Engine skeleton: FastAPI, PostgreSQL, Alembic, health check, CI.
2. [x] Signed `POST /v1/documents`: rejects a bad signature, a stale timestamp and a replayed nonce. The same revision and checksum twice creates one job.
3. [x] `nuruiq_ingestion` module: publishing writes to an outbox, a worker sends. An engine outage never blocks or fails an editor's save.
4. [x] Celery and Redis: exponential backoff, time limits, and a visible final failure state.
5. [ ] Extraction of CSV (done), then DOCX, then PDF, keeping page or section references.
6. [ ] Updates and restriction reach the engine (done, by publishing a revision). Unpublishing and deletion do too.
7. [ ] Drupal dashboard: status, errors, retry and reprocess, by permission. (Retry exists as a command.)
8. [ ] File content is checked against its extension (done for CSV); oversized, encrypted and malformed files fail cleanly.

## M3 Data intelligence

- Domain packs are validated data files; the environment pack defines the eight indicators.
- Each observation has a value, unit, period, place, document version, page or section, method, confidence and schema version.
- A missing value stays missing. Conflicting observations are stored side by side and reported.
- Low-confidence observations wait for human review.
- Precision and recall are measured on a hand-labelled set and published, whatever they are.

## M4 Search and frontend

- OpenSearch can be deleted and rebuilt from PostgreSQL without loss.
- Index changes go through versioned indices and an alias switch.
- Portal: catalogue, search with facets, document page, one environmental dashboard, map, comparison, export.
- Every displayed figure links to its source page.
- Keyboard-only use works; automated accessibility checks pass.

## M5 AI and RAG

- Runs with a local model; no paid service is needed.
- Every model response is validated against a schema. An invalid response is a failure, not a guess.
- An answer cites retrieved passages, or says that the evidence is insufficient.
- A restricted passage never enters the context of someone who may not read it, proven by tests.
- An evaluation set reports retrieval recall, citation correctness, latency and tokens.

## M6 General-purpose platform

- Agriculture works by adding a domain pack and reference terms. A diff shows that no core code changed.
- Dashboards are built from the pack's configuration.

## M7 Production readiness

- Security review with findings closed or accepted in writing; load test results; tracing, metrics and dashboards.
- Backup and restore are rehearsed. Deployment documentation has been followed by someone other than its author.

## Risks

| Risk | Response |
|---|---|
| 16 GB development machine shared with other projects | Compose profiles; never require the whole stack. See [resources](docs/deployment.md#resources) |
| 4 GB GPU limits local models | Deterministic extraction first; small quantised model; provider abstraction |
| Extraction quality on real PDFs is unknown | Labelled set in M3, before any claim about accuracy |
| Scope is large for one developer | Vertical slices; each milestone is usable on its own |
| Drush 15 and core's `dr` are weeks old | Pinned by the lock file; few commands used, all covered by the clean install |

## Decisions needed from you

1. Where to publish the repositories. Nothing has a remote yet.
2. By M4: how portal users sign in, if the portal is to serve more than public documents ([architecture](docs/architecture.md#who-may-see-what)).
