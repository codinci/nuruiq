# Architecture

All of this exists. The language model is optional.

```mermaid
flowchart LR
  public([Public]) --> proxy
  staff([Editorial staff]) --> proxy
  subgraph edge[Edge network]
    proxy[Nginx]
    cms[Drupal CMS]
    web[Next.js portal]
  end
  subgraph cmsdata[CMS data network, no internet]
    maria[(MariaDB)]
  end
  subgraph engine[Engine network, no internet]
    api[FastAPI]
    redis[(Redis)]
    worker[Celery workers]
    pg[(PostgreSQL)]
    os[(OpenSearch)]
    llm[Ollama]
  end
  sender[CMS worker]
  files[(Private files)]
  proxy --> cms
  cms --> maria
  cms --> files
  proxy --> web
  web -- JSON:API, sign-in --> cms
  web -- signed search, figures, questions --> api
  sender --> maria
  sender --> files
  sender -- signed push, status poll --> api
  api --> redis --> worker
  api --> pg
  worker --> pg
  worker --> os
  api --> os
  api -- question and passages --> llm
```

## Responsibilities

| Concern | CMS | Engine | Web | Infrastructure |
|---|---|---|---|---|
| Document metadata and original files | **owns** | keeps a working copy | reads | |
| Editorial status, users, roles | **owns** | | | |
| Who may see a document | **decides**, and signs who the reader is | enforces on its own data | passes the pass on | |
| Processing jobs and history | shows the latest status | **owns** | shows | |
| Extracted text, observations, lineage | | **owns** | reads | |
| Domain packs: indicators, units, rules | mirrors names as taxonomy terms | **owns** | reads for display | |
| Search index | | **owns** (rebuildable) | queries through the engine | |
| Networks, proxy, monitoring, cross-service tests | | | | **owns** |

## Pipeline

```mermaid
sequenceDiagram
  participant E as Editor
  participant D as Drupal
  participant Q as Outbox and CMS worker
  participant A as Engine API
  participant W as Worker
  E->>D: Publish
  D->>Q: Write to the outbox (same transaction as the save)
  D-->>E: Done, no waiting
  Q->>A: Signed push: metadata and file
  A->>A: Verify, checksum, deduplicate, register
  A-->>Q: 202 and job id
  A->>W: Task
  W->>W: Extract text; from M3 also find and validate indicators
  W->>W: Store the text, then index it
  Q->>A: Poll status
  A-->>Q: completed, needs_review or failed
```

**Push, not pull.** Drupal sends the file. The engine never fetches a URL it was given, which removes a class of SSRF, and it needs no credentials for the CMS.

**Poll, not callback.** For M2 the CMS asks for status. Trust then runs in one direction and a lost callback cannot leave a job stuck. Add callbacks if polling proves too slow.

**At-least-once.** The outbox and Celery can both deliver twice, so every step is idempotent, keyed on document UUID, revision and SHA-256.

## Domain packs

A [domain pack](domain-packs.md) is a versioned, validated data file in the engine: units with their conversions, and indicators with their names and plausible ranges. The core reads packs and never names an indicator. M6 tests this by adding agriculture without a core change.

The CMS keeps only labels, keyed the same way (`environment.forest_cover`), so editors can tag documents.

## Who may see what

Every document is `public` or `restricted`, and restricted is the default. Drupal decides. Each engine record carries the level of its document, and the engine filters **inside** the database, search and vector queries. Filtering results afterwards would still leak counts, facets and passages to a language model.

People sign in to the portal with their CMS account and see there what their role allows ([ADR 8](adr/0008-roles-and-search.md)). The CMS signs a pass that tells the engine who the reader is. A request without one gets public documents only ([ADR 9](adr/0009-signing-in.md)).

```mermaid
sequenceDiagram
  participant B as Browser
  participant P as Portal
  participant D as CMS
  participant A as Engine
  B->>P: Sign in
  P-->>B: To the CMS, with state and PKCE challenge
  B->>D: Name and password
  D-->>B: Back to the portal, with a code
  B->>P: Code
  P->>D: Code, verifier, client secret
  D-->>P: Token
  P-->>B: Token in a cookie that scripts cannot read
  Note over B,A: Then for each page
  B->>P: Search, with the cookie
  P->>D: Who is this?
  D-->>P: Name, and a signed pass for two minutes
  P->>A: Search, with the pass
  A-->>P: Only what this person may read
```

## Answers

```mermaid
sequenceDiagram
  participant P as Portal
  participant A as Engine
  participant O as OpenSearch
  participant M as Model
  participant G as PostgreSQL
  P->>A: Question, with the pass if somebody is signed in
  A->>O: Five best passages that this person may read
  O-->>A: Passages
  A->>M: Question and passages
  M-->>A: Statements, each with a copied sentence
  A->>A: Find each sentence in the passages, compare the numbers
  A->>G: May this person still read these documents?
  A-->>P: Statements with quote and page, or no answer
```

The model has no tools, no secrets and no route out. What it writes is not trusted ([ADR 10](adr/0010-answers.md)).

## Failure behaviour

| Failure | Effect |
|---|---|
| Engine down | Editing and publishing continue; documents wait in the outbox |
| Redis lost | Documents are still accepted. Jobs are in PostgreSQL and are announced again within minutes |
| PostgreSQL lost | The engine refuses everything, also because it could not detect replays; the CMS tries again |
| Worker killed | Its lease expires and the job is announced again |
| OpenSearch lost | Search is unavailable. Once it is back, the worker builds a new index from PostgreSQL within minutes |
| Model off or busy | Only the page **Ask** says so, and leads to the search |
| CMS down | Visitors can still search public documents. Nobody can sign in, and people who are signed in are told that their account cannot be checked |
