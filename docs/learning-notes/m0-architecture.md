# M0: architecture

## Why this shape

Drupal is good at people working on content: forms, revisions, roles, workflow. It is poor at spending four minutes on a PDF, because PHP holds a web worker for as long as a request lasts. Python has the parsers and the model tooling. The line between them follows that difference, and each side keeps its own database so either can change its schema freely.

Alternatives considered: everything in Drupal with queue workers (simplest to run, weak libraries for extraction), and everything in Python (rebuilding a CMS). See the [decision records](../adr/).

## Concepts to know

**Source of truth and projection.** PostgreSQL holds the facts; OpenSearch holds a copy shaped for searching. A projection may be deleted and rebuilt, so it needs no backup and may lag. The test for a true projection is whether you dare to delete it.

**At-least-once delivery.** A sender that hears nothing cannot tell "lost request" from "lost reply". It must retry, so duplicates are certain. Exactly-once delivery is not available; exactly-once *effect* is, through idempotency keys and unique constraints.

**Ordering.** Revision 3 can arrive before revision 2. Comparing revision numbers and rejecting older ones solves that without a global order.

**HMAC with timestamp and nonce.** The HMAC proves who sent the request and that it is unchanged. The timestamp limits how long a captured request is useful. The nonce stops reuse inside that time, and the timestamp in turn limits how long nonces must be stored.

**Backoff with jitter.** Exponential delay gives a struggling service time. Random jitter stops all clients from returning at the same instant.

## Interview questions

1. Why should a search index not be the source of truth?
2. A client times out while creating a payment. What must the server offer so that it can retry safely?
3. When is polling better than a callback?
4. What does an HMAC give you that TLS does not?
5. Two services share a database. What becomes hard?

## Exercises

1. In the [ingestion contract](../api-contracts.md), remove the nonce. Describe a request sequence that now does harm. Is `DELETE` affected? Is `POST /documents`?
2. An editor publishes revision 5 and at once restricts the document. The `PATCH` arrives before the `POST`. What should the engine do? Write the rule, then check whether the contract covers it. (It does not say so explicitly. Propose the wording.)
3. Estimate the PostgreSQL size for 10,000 reports of 80 pages. State your assumptions.
