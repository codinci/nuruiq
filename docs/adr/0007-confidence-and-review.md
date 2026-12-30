# 7. A figure is accepted only if everything around it is understood

Status: accepted, December 2026.

## Decision

Each figure starts with a confidence of 0.95. Every doubt takes a share of what is left. From 0.8 a figure is **accepted**. Below, it **needs review**: a person confirms or rejects it. Below 0.05 it is dropped.

A doubt has a name, such as `period_missing`, `several_places` or `sentence_not_understood`. It is stored and shown, so that a person knows what to look at. The list with its weights is in `finder.py` of the engine.

One rule matters most: if a sentence, a title, a header or a note has a word that the engine does not know, the figure is not accepted. "Forest area was 500 ha (planned)" is wrong because of one word, and nobody can list all such words. So the engine knows the harmless ones instead.

## Why

- **A wrong figure is worse than a missing one.** The first can end in a report. The second is found by whoever looks for it.
- **Names, not only a number.** 0.61 tells an editor nothing. "The place comes from the sentence before" does.
- **The confidence is no probability.** It puts figures in order. How often accepted figures are right is measured on real reports ([testing](../testing-strategy.md)).

## Decisions of people

- They are added, never changed. The last one counts.
- They hold when the same file is read again and the figure is the same ([data model](../data-model.md#engine)).
- The CMS decides who may review. The engine stores only the UUID of the user.

## Conflicts

Figures that disagree are all kept, and shown with each other. The engine never picks one. It compares only the same measure, unit, place and period, and ignores differences of up to 1%, which are mostly rounding.

A conflict can be in a restricted document. The engine tells the CMS, which knows its users and checks their access before it shows it.

## What it costs

- Most figures in sentences need a person, even if they are right.
- A decision is lost if a newer engine reads the place or the year of a figure in another way. That is intended: it was made about something else.
