# 4. The CMS pushes documents and polls for status

Status: accepted and implemented. December 2026.

## Decision

Publishing writes a row to an outbox table, in the same transaction as the document. A worker outside the web request sends the file and its metadata to the engine in one signed request, then polls for the result.

## Alternatives

- **Drupal's queue.** The first plan. It has one entry per publication, so an old revision can wait behind a new one, and it has no retry time or attempt count. The outbox has one row per document, and a newer revision replaces it.

- **The engine downloads from a URL.** Needs CMS credentials in the engine and opens the door to SSRF.
- **Shared volume or shared database.** Couples both services to one another's storage and breaks ownership.
- **Message broker between services.** Reliable, but another system to run. The outbox already gives durability on the sending side.
- **Signed callback for status.** Faster, but adds a public endpoint to the CMS and a second trust direction, and still needs polling to recover lost callbacks.

## Consequences

Files up to 50 MB travel over the internal network once. Status in the CMS lags by one polling interval. If larger files or many sources arrive, object storage with short-lived links is the next step.
