# Plan

A milestone is done when its criteria are demonstrated, with real output recorded in [docs/progress.md](docs/progress.md).

| Milestone | State | Depends on |
|---|---|---|
| M0 Discovery and architecture | Done | |
| M1 Infrastructure and Drupal | Done | M0 |
| M2 Document ingestion | Done | M1 |
| M3 Data intelligence | Done | M2 |
| M4 Search and frontend | Done | M3 |
| M5 AI and RAG | In progress | M4 |
| M6 General-purpose platform | | M3, M4 |
| M7 Production readiness | | all |

## M1 Infrastructure and Drupal

- [x] An empty machine reaches a working CMS from exported configuration alone.
- [x] Six content types, seven vocabularies and the required document metadata.
- [x] Draft → Editorial Review → Approved → Published → Archived, with approval and publication held by different roles.
- [x] Processing status is stored apart from editorial status.
- [x] Restricted and unpublished documents do not reach the public through pages, files, listings or JSON:API.
- [x] Automated tests, coding standards and static analysis pass; the CI workflow is written.
- [x] CI passes on GitHub ([progress](docs/progress.md#first-runs-on-github)).

## M2 Document ingestion

The thin path works: a CSV, Word or PDF file from publication to stored text.

1. [x] Engine skeleton: FastAPI, PostgreSQL, Alembic, health check, CI.
2. [x] Signed `POST /v1/documents`: rejects a bad signature, a stale timestamp and a replayed nonce. The same revision and checksum twice creates one job.
3. [x] `nuruiq_ingestion` module: publishing writes to an outbox, a worker sends. An engine outage never blocks or fails an editor's save.
4. [x] Celery and Redis: exponential backoff, time limits, and a visible final failure state.
5. [x] Extraction of CSV, DOCX and PDF, keeping page or section references.
6. [x] Updates, restriction, unpublishing and deletion reach the engine.
7. [x] Drupal dashboard: status, errors, retry and reprocess, by permission.
8. [x] File content is checked against its extension, in the CMS and again in the engine; oversized, encrypted and malformed files fail cleanly.

## M3 Data intelligence

- [x] Domain packs are validated data files; the environment pack defines the eight indicators.
- [x] Each observation has a value, unit, document version, page or section, method, confidence and schema version, and the period and place if the document states them.
- [x] A missing value stays missing. Conflicting observations are stored side by side and reported.
- [x] Low-confidence observations wait for human review.
- [x] Precision and recall are measured on a hand-labelled set and published, whatever they are: on reports it had never seen, the finder found 31% of the figures ([progress](docs/progress.md#m3-data-intelligence-2026-12-31)).

## M4 Search and frontend

- [x] OpenSearch can be deleted and rebuilt from PostgreSQL without loss.
- [x] Index changes go through versioned indices and an alias switch.
- [x] Portal: catalogue, search with facets, document page.
- [x] Portal: figures with filters, and their export.
- [x] Portal: an overview of the environment that compares countries. The domain pack says what it shows.
- [x] Portal: map, and comparison over time.
- [x] Every displayed figure links to its source page. New views must keep to this.
- [x] People sign in with their CMS account and see restricted documents as their role allows ([ADR 8](docs/adr/0008-roles-and-search.md)).
- [x] Keyboard-only use works, and automated accessibility checks pass, on every page.

## M5 AI and RAG

- [x] Runs with a local model; no paid service is needed.
- [x] Every model response is validated against a schema. An invalid response is a failure, not a guess.
- [x] An answer cites retrieved passages, or says that the evidence is insufficient.
- [x] A restricted passage never enters the context of someone who may not read it, proven by tests.
- [x] An evaluation set reports retrieval recall, citation correctness, latency and tokens ([results](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md)).
- [x] A smaller model is asked the unseen questions too. It finds more and is faster, but answers more that no report answers. Granite stays the default ([comparison](https://github.com/codinci/data-intelligence-engine/blob/main/evaluation/answers/README.md#why-this-model)).
- [ ] A quote about another place or year than the question is refused.
- [ ] A local model is tried on the figures that the finder misses, with the same labelled sets.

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
| 4 GB GPU limits local models | Deterministic extraction first; small quantised model |
| The finder misses most figures in new reports | People check what it finds, and results are published. M5 tries a local model on the same labelled sets |
| Scope is large for one developer | Vertical slices; each milestone is usable on its own |
| Drush 15 and core's `dr` are weeks old | Pinned by the lock file; few commands used, all covered by the clean install |

## Decisions needed from you

1. Who can be the second reader of the labelled figures? One developer wrote them all.
