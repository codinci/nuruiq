# Domain packs

A pack tells the engine what to look for in reports. The core knows no indicator. The first pack is [environment.toml](https://github.com/codinci/data-intelligence-engine/blob/main/src/nuruiq_engine/domains/environment.toml). Why it works this way: [ADR 6](adr/0006-domain-packs.md).

To add a domain, put a file with the name of its key into `src/nuruiq_engine/domains/`. No code changes. A mistake in the file stops the engine at the start, with a message that names it.

## Units

```toml
[[units]]
symbol = "km²"
spellings = ["km2", "sq km", "square kilometres"]
equals = { factor = "100", unit = "ha" }
```

| Field | Meaning |
|---|---|
| `symbol` | How NuruIQ writes the unit |
| `spellings` | How documents write it. Instead of a space there can be nothing, `-` or `of`. With up to three letters, a capital, a digit or a sign it must match exactly, because `Mt` is not `mt`. No text may be a spelling of two units |
| `equals` | How many of a base unit it is. Without it, this is a base unit. The factor is text, because a TOML fraction would not be exact. A pack with one is refused |
| `local` | Spellings that count only in documents about one country: `{ US = ["tons"] }` |

## Indicators and measures

```toml
[[indicators]]
key = "forest_cover"
name = "Forest cover"
not = ["planted", "deforestation"]

  [[indicators.measures]]
  key = "share"
  name = "Forest as a share of the land area"
  unit = "%"
  names = ["forest cover", "woodland area"]
  of = ["land area", "country"]
  minimum = "0"
  maximum = "100"
```

| Field | Meaning |
|---|---|
| `key` | Never changes. With the key of the pack it is the key of the term in the CMS: `environment.forest_cover` |
| `names` | One of these must stand with the number |
| `not` | With one of these, the number counts a part or something else, and is left out |
| `of` | What a share may be a share of. "40% of the wood" is no forest cover |
| `also` | Units that mean the same amount, because the name says the rest: "CO₂ emissions (kt)" |
| `bare` | Whether a number without a unit can be a value, as for pH |
| `minimum`, `maximum` | A value outside is kept, but a person has to look at it |

## Dashboard

```toml
dashboard = ["forest_cover.share", "carbon_emissions.greenhouse_gases"]
```

The measures that the portal shows on its overview, in this order, 50 at most. It stands above the units, with `name`. Choose those that reports state for whole countries, because it compares countries. Without it, the domain has no dashboard.

## Versions

Raise `version` with every change. Each observation keeps the version that found it.
