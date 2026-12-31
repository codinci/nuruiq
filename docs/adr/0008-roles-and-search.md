# 8. Who sees what in the portal, and how search enforces it

Status: accepted, December 2026. [ADR 9](0009-signing-in.md) says how people sign in.

## Context

The portal has to serve restricted documents too, to people who sign in. One user can have public and restricted documents. Search must not hint at a document that the reader may not see: not in results, counts or filters.

## Decision

**The roles of the CMS decide, also in the portal.** There is one account per person and no second list of users.

| Who | Public documents | Restricted documents |
|---|---|---|
| Visitor | Yes | No, and is not told that they exist |
| Researcher | Yes | Their own |
| Reviewer | Yes, and reviews them | All, and reviews them |
| Editor | Yes, and publishes them | All, and publishes them |

This is about published documents. Sharing a restricted document with chosen people is not possible yet.

**The rule is a part of the question to the index**, never a filter on its answer.

**The index may lag, but not leak.** A change of a document is noted in PostgreSQL, in the transaction that makes it. Until the index has it, searches leave the document out.

**A late write changes nothing.** PostgreSQL numbers all writes to the index, and OpenSearch refuses one with a lower number than what it has. It remembers that of a deleted document for an hour, far longer than a request can last.

**The portal has its own key**, which opens the search and the figures of public documents. For more, it needs a pass that the CMS signed for the reader ([ADR 9](0009-signing-in.md)).

## Alternatives

- **Only public documents in the index.** Simplest, but signed-in users could not search their own.
- **Checking the results against PostgreSQL.** Pages would have gaps, and counts would still tell.
- **Updating the index in the request of the CMS.** OpenSearch being away would then block a withdrawal.
- **Search in PostgreSQL alone.** One service less, but no facets, and weaker ranking and highlighting. The brief asks for OpenSearch.

## Consequences

- This holds from the moment the engine knows of a change. The CMS worker tells it within seconds, or later if the worker or the engine is down ([threat model](../threat-model.md#accepted-for-now)).
- After PostgreSQL was restored from a backup, the index must be [deleted](../deployment.md#backup), because it does not match any more.
- A document is missing from searches for some seconds after each change. During a long extraction it can take a few minutes, because one worker does both.
- If more than 10,000 documents wait, search answers `503` rather than something wrong.
- How often words occur in restricted documents has a small effect on the order of public results. No text, name or count is shown.
