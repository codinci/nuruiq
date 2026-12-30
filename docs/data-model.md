# Data model

## Ownership

| Store | Owner | Holds | If lost |
|---|---|---|---|
| MariaDB | CMS | Content, revisions, users, latest processing status | Restore from backup |
| Private files | CMS | Original documents | Restore from backup, together with MariaDB |
| PostgreSQL | Engine | Jobs, extracted text, observations, reviews, lineage | Restore; text and unreviewed observations can be recomputed, human reviews cannot |
| Engine files | Engine | Working copies, named by SHA-256 | Publish again, or schedule a retry in the CMS |
| Redis | Engine | Task queue | Nothing to do: the engine announces unfinished jobs again |
| OpenSearch (M4) | Engine | Projection of PostgreSQL | Rebuild |

Only the owner connects to a store. The networks enforce that: neither database network has a route out, and only the owner joins it.

## CMS (implemented)

**Documents** are `research_report`, `article`, `publication` and `dataset`. **Context** is `project` and `organisation`.

| Metadata | Field | Notes |
|---|---|---|
| File | `field_document` | PDF, DOCX, CSV; 50 MB; private storage |
| Access level | `field_access_level` | `public` or `restricted`; defaults to restricted |
| Authors | `field_authors` | As credited in the document; not Drupal accounts |
| Publishing organisation | `field_organisation` | Reference to an organisation |
| Publication date | `field_publication_date` | Date of the source, not of the upload |
| Coverage | `field_countries`, `field_regions` | Terms; country key is ISO 3166-1 alpha-2 |
| Language | `field_document_language` | BCP 47; `und` if unknown |
| Version | `field_document_version` | The publisher's label; Drupal revisions track ours |
| Source URL, licence | `field_source_url`, `field_licence` | SPDX identifier where one exists |
| Classification | `field_domain`, `field_categories`, `field_indicators`, `field_research_topics` | An empty domain leaves classification to the pipeline |
| Processing status | `processing_status` | Computed and read-only |

Vocabularies other than `research_topic` have `field_key`, a stable identifier shared with the engine. Names can be edited; keys must not.

**Processing status** lives in `nuruiq_processing_status` (primary key `nid`; index on `status, changed` for "recent failures"). It is not a normal field, because writing a field saves the node: each pipeline update would create a revision and fire the publication hooks again.

**The outbox** is `nuruiq_outbox`: one row per document that the engine may have, with its UUID, revision, the next step (`send`, `reprocess`, `poll`, `done`, `failed`, `remove`), attempts, the time of the next attempt, the last error code with its detail, the warnings and a token that changes with every write. `withdrawn_vid` is set while the engine has not confirmed that it forgot everything up to that revision; it survives a new publication.

## Engine

`document`, `document_version`, `processing_job`, `section` and `used_nonce` exist. The others are the design for M3.

```mermaid
erDiagram
  document ||--|{ document_version : has
  document_version ||--o{ processing_job : "processed by"
  processing_job ||--o{ job_event : logs
  document_version ||--o{ section : contains
  section ||--o{ observation : "is the source of"
  processing_job ||--o{ observation : produced
  observation ||--o{ observation_review : "reviewed in"
  document {
    uuid id PK "node UUID"
    text access_level "restricted unless told otherwise"
    bigint removed_revision_id "outlives the content"
  }
  document_version {
    bigint id PK
    bigint revision_id
    char sha256
  }
  section {
    bigint id PK
    int page
    int row_start "for tables"
    int row_end
    int block_start "for files without pages"
    int block_end
    jsonb headings
    text content
  }
  observation {
    bigint id PK
    text indicator_key
    numeric value
    text unit
    text raw_text "exactly as printed"
    daterange period
    text place_code
    text method
    real confidence
    text validation_status
    text schema_version
  }
```

- **Conflicts are data.** Nothing is unique across indicator, place and period. Two reports that disagree give two rows. Uniqueness is only within one version, source position and extractor, which makes reruns idempotent.
- **`numeric`, not floating point**, with the original text beside the normalised value.
- **Absence is absence.** `value` is `NOT NULL`; if nothing was found there is no row.
- **Indexes:** B-tree on `(indicator_key, place_code)`, GiST on `period` for overlap queries, unique `(document_id, revision_id)`, and a partial index on unfinished jobs for the sweeper.
- **How a file was read is recorded:** `processing_job.source_format` has the encoding, the delimiter and the first record of a table, or the number of pages and those without text, once per job.
- **A section always has a source:** a page, a range of rows, or a range of blocks. The database enforces it.
- **Blocks** are the paragraphs and tables of a Word file that are not empty, counted from 1. Word files have no pages: Word makes them for display, and they differ between computers. So a citation names the headings and the block. A table in such a file has both, its block and its rows.
- **Pages** are those of the PDF file, counted from 1, not the numbers printed on them. Columns of a table are kept apart with spaces, as on the page.
- **Lineage:** observation → section → version → document, plus the job, extractor and pack version that produced it.
