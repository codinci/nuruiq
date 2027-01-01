# M4: search, the portal and signing in

## A filter afterwards still tells

"12 results, 10 shown." The two that are missing have just been announced. A count, a list of countries to filter by, a gap in a page, an empty place in the order: all of them speak about documents that nobody showed. So who asks is **a part of the question** to the index, not a check of the answer.

The same goes for refusals. "Not found" and "not allowed" must look alike, or the second one confirms that the document exists.

## An index is a copy, and copies are late

PostgreSQL knows that a document became restricted. OpenSearch learns it a moment later. In between, the index is wrong in the one way that matters. Two rules help:

- The change is noted **in the transaction that makes it**. A search leaves out every document that is on that list. The index may lag, but not leak.
- Writes can overtake each other. Each has a number from PostgreSQL, and OpenSearch refuses one that is lower than what it has.

And because it is a copy, it can be thrown away. A new index is built beside the old one, and an *alias* moves in one step.

## Two kinds of proof

A shared key proves **which program** asks. It says nothing about **for whom**. If the engine believed "this is for an editor" because the portal says so, the portal would be the only lock, and it is the part that the whole internet can touch.

So the CMS, which knows the people, writes a short note: this reader, these rights, until this minute. It signs the note with a key that the portal does not have. The portal carries it like a sealed letter. This is the *confused deputy* problem: a helper with many rights acts for somebody with few. The cure is to hand over the rights of the person and not to use those of the helper.

## OAuth 2 in one paragraph

The portal sends the browser to the CMS. There the person types the password, which the portal never sees. The CMS sends the browser back with a **code**, and the server of the portal exchanges it for a **token**. Why the detour? What stands in an address ends up in histories and logs, so it should be worthless on its own. *PKCE* takes care of that: the portal first shows the hash of a random text, and later the text itself. Whoever steals the code does not have it. *State* solves another problem: without it, somebody could make your browser finish **their** sign-in, and you would work in their account without noticing.

## A token should be worth less than a password

A token of an administrator that can do what an administrator can is a second password in a browser. Here its *scope* has two rights, both for reading. What it can do is what the scope **and** the person have in common. Drupal gives its first account all rights and asks no list, so it would have ignored the scope. That special rule is switched off.

## Say that you do not know

The CMS is down, or the session has ended. The portal could simply show what everybody sees. That looks helpful and is a lie: the reader concludes that their own report is gone. It says what happened and lets the person choose. The engine does the same: an expired pass is an error, not an answer with less in it.

## A chart also makes claims

- A line between 1990 and 2020 says something about 2005. If sources disagree for a year, no line goes through it.
- A bar cut off at the bottom exaggerates. Bars start at zero; points need not.
- Colour alone does not reach everybody. Stripes, a text and a table say the same.
- "No figure" can mean that no report has one, or that it was not loaded. These are different sentences.

## Interview questions

1. Name three ways in which a search can reveal a document without showing it.
2. Why is a filter on the results worse than one in the query, even if both hide the same documents?
3. What happens if OpenSearch receives two changes of one document in the wrong order?
4. How do you replace an index while people search in it?
5. What does a shared key between two services prove, and what does it not prove?
6. What is a confused deputy? Where could it occur here?
7. What do `state` and PKCE protect against? Why does one not replace the other?
8. What are the advantages and disadvantages of asking about the rights on each page instead of writing them into the token?
9. Why must a signature for one purpose not be valid for another? How does the pass ensure that?
10. When is an error better than an answer with less in it?
11. What does `SameSite=Lax` prevent, and what not?

## Exercises

1. **Make it leak.** Take `may_find()` out of the facets in `search.py`. Which test fails? Would you have seen it in the portal?
2. **Forge a pass.** Take one from `GET /portal/reader`, change `own` to `all`, and send it. Then try the same with the key of the portal as the secret.
3. **Take away a right.** Sign in as a reviewer, remove the role in the CMS, and reload the portal. What do you see, and where was that decided?
4. **Use the token elsewhere.** Try to change a document through the CMS with the token of an administrator. Which of the two limits stops it?
5. **Stop the CMS** with `docker compose stop cms` while you are signed in. What does the portal say to you, and what to a visitor in a private window?
6. **Mislead with a chart.** Let the bars of the overview start at the lowest value. What does the reader believe now?
