# Math Formulas

Any numeric field in `enchantments.yml` — `power`, `percent-per-level`, `seconds-per-level`,
`amount-per-level`, `radius`, `distance`, `volume`, `pitch`, `count`, `cooldown-ticks`,
`durability-cost`, `durability-set-percent`, `backfire-chance` — accepts either a plain number
or a **quoted formula string** using `level` as a variable.

```yaml
durability-cost: "30 - level * 10"   # cheaper to maintain at higher levels
power: "1 + level ^ 2"               # accelerating curve instead of a straight line
```

## Syntax

- Operators: `+  -  *  /  ^` (power)
- Parentheses for grouping
- Decimals (`0.5`, `1.25`)
- Unary `+`/`-` (`-level`, `-(level - 1)`)
- The single variable `level` — an integer, the enchant's actual level on the item being
  evaluated

Precedence, low to high: `+`/`-`, then `*`/`/`, then unary `+`/`-`, then `^`. `^` is
right-associative and its exponent can itself be unary, so `2^-1` is `0.5`, and unary wraps
around `^` the way most languages do, so `-2^2` is `-(2^2) = -4`, not `4`.

An unparseable formula string silently falls back to that field's own default — the same way any
other malformed value in this plugin's config degrades instead of crashing the server.

## What a bare number means

This is unchanged from before formulas existed, so nothing already in your config needs to
change:

| Field kind | Bare `N` means | Examples |
|---|---|---|
| **Per-level** | `N` per level (`N × level`) | `power`, `percent-per-level`, `seconds-per-level`, `amount-per-level` |
| **Flat** | Exactly `N`, regardless of level — unless your formula string references `level` itself | `radius`, `distance`, `volume`, `pitch`, `count`, `cooldown-ticks`, `durability-cost`, `durability-set-percent`, `backfire-chance` |

So `power: 0.5` on a per-level field already means "0.5 × level" without writing a formula at
all — you only reach for a formula string when you want something other than that default
linear curve (or, for a flat field, when you want it to scale by level at all).

## Examples from the built-in enchants

```yaml
# Earthbreaker — an accelerating curve instead of a straight line
power: "1 + level * 0.5"
count: "5 + level * 3"    # more particles at higher levels too
```

See [Example Enchantments](Example-Enchantments) for the full context these come from.

## Next

- [Triggers & Actions](Triggers-and-Actions) — which fields on each action are per-level vs. flat
- [Defining Enchantments](Defining-Enchantments) — the consequences (`cooldown-ticks`,
  `durability-cost`, etc.) that also accept formulas
