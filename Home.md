# Enchantia

**A free-to-use, fully config-driven custom enchantments plugin for [Paper](https://papermc.io/) 1.21.x.**

Every enchantment Enchantia creates is a **real entry in Minecraft's own enchantment registry** —
not an NBT hack. That means an Enchantia enchant behaves like Sharpness or Protection everywhere
that matters: the enchanting table, anvil combining/leveling, grindstone disenchanting, and
vanilla item-compatibility rules all just work, with zero special-casing anywhere in the plugin.

Everything is defined in two YAML files — no Java/Kotlin required to add new content:

| File | Answers |
|---|---|
| [`enchantments.yml`](Defining-Enchantments) | **What** an enchant *is* — its effects, costs, and rules |
| [`acquisition.yml`](Acquisition-Paths) | **How** a player actually *gets* one |

---

## Get started

- 🚀 **[Installation](Installation)** — drop in the jar, pick your requirements
- ⚡ **[Quick Start](Quick-Start)** — commands to try in the first five minutes
- 🧩 **[Defining Enchantments](Defining-Enchantments)** — the full `enchantments.yml` field reference
- 🎯 **[Triggers & Actions](Triggers-and-Actions)** — the 18 triggers × 25 actions that power every effect
- 🧮 **[Math Formulas](Math-Formulas)** — scale any numeric field with a formula instead of a flat number
- 🗺️ **[Acquisition Paths](Acquisition-Paths)** — the ten ways a player can get an enchant onto an item
- ⌨️ **[Commands](Commands)** — the `/enchantia` admin toolkit
- 🔌 **[PlaceholderAPI](PlaceholderAPI)** — the four placeholders Enchantia registers
- 📚 **[Example Enchantments](Example-Enchantments)** — a tour of the 17 enchants that ship out of the box

---

## Why Enchantia

- **Config-only content.** New enchant = new YAML block. No recompiling, no plugin forking.
- **Real enchantments.** Enchanting table odds, anvil math, grindstone removal, item-compatibility
  checks — all vanilla, all free.
- **18 triggers, 25 actions, unlimited combinations.** Stack several effects from different
  triggers onto one enchant to build an actual *identity*, not just a single stat bump.
- **Consequences, not just power.** `cooldown-ticks`, `durability-cost`,
  `durability-set-percent`, and `backfire-chance` attach to any effect so power always costs
  something — or damage an item directly as its own action via `DURABILITY_DAMAGE`.
- **Formulas, not just flat numbers.** `"10 + level * 5"` or `"1 + level ^ 2"` — any numeric
  field can scale however you want.
- **Ten acquisition paths, table opt-in.** Anvil, `/enchantia give`, villager trades, mob drops,
  shaped or shapeless crafting, chest loot, biome-aware fishing, piglin bartering, and mobs that
  spawn already wielding it — plus the enchanting table itself, off by default per enchant until
  you turn it on.
- **Enchantment durability.** Give an enchant a finite number of charges before it vanishes from
  the item entirely — independent of the item's own physical durability.
- **Hot-reloadable.** `/enchantia reload` re-reads both YAML files and re-registers crafting
  recipes without a restart.

## Requirements

- Paper (or a Paper fork) **1.21.x**
- Java 21
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) — optional, auto-detected

## License

Free to download and run on any server, personal or commercial. The source is closed —
see the repository's `LICENSE` file for the full terms.
