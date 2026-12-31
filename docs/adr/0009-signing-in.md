# 9. Signing in to the portal

Status: accepted, December 2026.

## Context

People sign in to the portal with their CMS account, and see what their role allows there ([ADR 8](0008-roles-and-search.md)). The portal has another host name, so the cookie of the CMS does not reach it. The engine has no users: something has to tell it who asks, and it must not simply believe the portal, which is the part most exposed to the internet.

## Decision

**The CMS issues tokens with OAuth 2**, using the maintained Drupal module Simple OAuth. The portal uses an authorization code with PKCE. The password is typed only at the CMS.

**A token can only read.** Its scope has two permissions, to see content and to see restricted content, and it gives only what the person has as well. The special rights of the first Drupal account are switched off, because they would ignore the scope; it has the role Administrator instead.

**The CMS vouches for the reader.** For each page the portal asks the CMS who the token belongs to, and gets a signed pass for two minutes. It hands the pass to the engine. The key for it is known to the CMS and the engine, and not to the portal.

**The browser holds the token** in a cookie that scripts cannot read. The portal stores nothing.

**If it is unclear who asks, the portal says so.** It does not show the public documents alone, which would look as if there were no others.

## Alternatives

- **The portal tells the engine who asks.** Simpler, but whoever broke into it could then read everything.
- **The engine checks the token.** It would need the public key and the roles of the CMS, and would not notice when a role is taken away.
- **A sign-in of our own between CMS and portal.** Fewer packages, but we would have to get right what OAuth 2 has settled.
- **One host name and the cookie of the CMS.** That cookie can edit and publish. A flaw in the portal would then reach the whole CMS.
- **A separate identity server.** Another service to run and a second place for users. It can come later, if an adopter has one.

## Consequences

- 13 more PHP packages, all under the GPL or freer licences ([list](../technology.md)).
- A role that is taken away counts from the next page on. The CMS also ends the tokens of an account whose roles change, so the person signs in again.
- Whoever broke into the portal could act for the people who use it during that time, but only read, and only what those people may read.
- Signed-in pages need the CMS. If it is down, they cannot be shown; visitors can still search.
- Signing out of the portal leaves the session in the CMS alone, and the other way round. On a shared computer, sign out of both. The portal says so.
