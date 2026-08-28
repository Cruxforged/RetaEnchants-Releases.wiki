# RetaEnchants

A free-to-use, fully config-driven custom enchantments plugin for [Paper](https://papermc.io/) 1.21.x.

Every enchantment RetaEnchants creates is a real entry in Minecraft's own enchantment registry —
not an NBT hack. That means a RetaEnchants enchant behaves like Sharpness or Protection everywhere
that matters: anvil combining/leveling, grindstone disenchanting, and vanilla
item-compatibility rules all just work, with no special-casing anywhere in the plugin.

Everything is defined in two YAML files, so adding new content doesn't require touching Java or
Kotlin at all:

| File | Answers |
|---|---|
| [`enchantments.yml`](Defining-Enchantments) | What an enchant *is* — its effects, costs, and rules |
| [`acquisition.yml`](Acquisition-Paths) | How a player actually *gets* one |
| [`particles.yml`](Particle-Animations) | Reusable multi-tick particle animations, referenced by id |

## Get started

- [Installation](Installation) — drop in the jar, pick your requirements
- [Quick Start](Quick-Start) — commands to try in the first five minutes
- [Defining Enchantments](Defining-Enchantments) — the full `enchantments.yml` field reference
- [Triggers & Actions](Triggers-and-Actions) — the 28 triggers and 38 actions that power every effect
- [Particle Animations](Particle-Animations) — reusable multi-tick particle shapes, defined once and referenced by id
- [Math Formulas](Math-Formulas) — scale any numeric field with a formula instead of a flat number
- [Acquisition Paths](Acquisition-Paths) — the eleven ways a player can get an enchant onto an item
- [Commands](Commands) — the `/retaenchants` admin toolkit
- [PlaceholderAPI](PlaceholderAPI) — the four placeholders RetaEnchants registers
- [Example Enchantments](Example-Enchantments) — a tour of the 21 enchants that ship out of the box

## What's here

New content is a YAML block, not a code change — no recompiling or forking the plugin to add an
enchant. Because these are real registered enchantments, the enchanting table's odds, anvil
math, and grindstone removal all come from vanilla for free instead of being reimplemented.

Effects come from 28 triggers and 38 actions, and an enchant can combine several of them across
different triggers — several of the bundled examples do this to build a coherent identity rather
than a single stat bump. Effects can also carry consequences (`cooldown-ticks`, `durability-cost`
or `durability-set-percent`, `backfire-chance`), and any numeric field, including those, can be a
math formula (`"10 + level * 5"`) instead of a flat number.

Getting an enchant onto an item has eleven independent paths: the anvil and `/retaenchants give`
always work; the enchanting table and the smithing table (an XP-free alternative to the anvil —
see [Defining Enchantments](Defining-Enchantments#smithing-table-application)) are both opt-in per
enchant (off by default); and `acquisition.yml` adds seven more — villager trades, mob drops,
shaped or shapeless crafting, chest loot, biome-aware fishing, piglin bartering, and mobs that
spawn already wielding it.

An enchant can also carry its own `charges` separate from the item's physical durability — a
finite number of uses before the enchantment itself vanishes — and `/retaenchants reload`
re-reads both YAML files, re-registers crafting recipes, and refreshes lore on items players
already have, all without a restart.

## Requirements

- Paper (or a Paper fork) 1.21.x
- Java 21
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) — optional, auto-detected

## License

Free to download and run on any server, personal or commercial. The source is closed —
see the repository's `LICENSE` file for the full terms.
