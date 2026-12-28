# 4. The CMS pushes documents and polls for status

Status: accepted for M2, not yet implemented. December 2026.

## Decision

Publishing puts an item on Drupal's queue. A worker outside the web request sends the file and its metadata to the engine in one signed request, then polls for the result.

## Alternatives

- **The engine downloads from a URL.** Needs CMS credentials in the engine and opens the door to SSRF.
- **Shared volume or shared database.** Couples both services to one another's storage and breaks ownership.
- **Message broker between services.** Reliable, but another system to run. The Drupal queue already gives durability on the sending side.
- **Signed callback for status.** Faster, but adds a public endpoint to the CMS and a second trust direction, and still needs polling to recover lost callbacks.

## Consequences

Files up to 50 MB travel over the internal network once. Status in the CMS lags by one polling interval. If larger files or many sources arrive, object storage with short-lived links is the next step.
