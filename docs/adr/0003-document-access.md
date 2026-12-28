# 3. Document visibility through node access grants

Status: accepted, December 2026.

## Context

Restricted documents must never reach the public, and that includes lists, counts, JSON:API and, later, search and AI answers.

## Decision

`nuruiq_core` implements node access grants. A published document gives view access to the realm `nuruiq_public` or `nuruiq_restricted`; an unpublished one to `nuruiq_unpublished`; and each to its author. No value, or an unknown one, means restricted. Files use private storage and inherit access from the document that holds them.

## Alternatives

- **`hook_node_access()`** is simpler, but runs only on loaded nodes. Lists, pagers and counts would still reveal restricted documents.
- **Unpublished means private.** It would mix confidentiality with editorial state; an internal report must be able to be published for staff.
- **A contributed access module.** More features than two levels need, and another dependency on the security path.

## Consequences

- Once any module defines grants, core stops applying "published means visible", so unpublished content needs its own realm or editors' lists would be empty.
- Changing the grant logic requires rebuilding permissions on existing sites.
- Node's installer adds a grant that opens every published node. The module rebuilds grants when it is installed to remove it.
- `bypass node access` and the administrator role skip all of this.
- Content translation is not considered yet. Review the grants per language before enabling it.
