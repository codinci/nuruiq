# 6. Domain packs are TOML files, and rules find the figures

Status: accepted, December 2026.

## Decision

A domain pack is one TOML file in the engine. It names the units and the indicators of a domain, and how reports write them. The engine checks the whole file with Pydantic when it reads it. Rules in the core use the pack to find figures. No language model takes part.

An indicator has one or more **measures**: what exactly is counted, in one unit. "Forest cover" is a share of the land in %, or an area in hectares. Only values of one measure are ever compared.

## Why

- **TOML.** People edit it, and it can have comments. Python reads it without a new dependency. Decimal numbers are written as text, because a binary fraction would change them.
- **Rules.** Every figure can be explained: which words named it, and what was doubtful. The same document always gives the same result, on any computer, offline. A model that is small enough for a laptop can invent a number, which is the one thing this platform must not do.
- **No code in packs.** A pack is data. A mistake in it can give a wrong result, but cannot run anything.

## What it costs

- Rules miss figures that a reader finds easily, such as those in a drawing or in unusual wording. We measure how many, and publish it ([testing](../testing-strategy.md)).
- The words are English. Figures in tables of other languages are found only where the pack has their labels.
- Each new domain needs somebody who knows how its reports are written.

## Later

A model could suggest figures that the rules miss. Each would need its own `method`, a check that the number is really in the text, and a person to confirm it.
