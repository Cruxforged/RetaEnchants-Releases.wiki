# Commands

An admin toolkit for testing and managing custom enchantments without fighting vanilla's
item-compatibility rules via raw `/give` NBT. Root command: `/retaenchants` (alias `/re`).
Every subcommand requires the **`retaenchants.admin`** permission (op-only by default).

## `/retaenchants list`

Prints every registered enchant: id, display name, and max level.

```
17 RetaEnchants enchantment(s):
  vampiric_edge - Vampiric Edge (max level 3)
  ignition - Ignition (max level 3)
  ...
```

## `/retaenchants info <enchant>`

Full detail on one enchant — tab-completes against every registered id. Laid out as a card: a
divider, the enchant's name in its own `color` with the id beside it, the rendered description,
then bullet-point stats, then an **Acquisition** section (only shown if at least one path is
configured) and an **Effects** section, closed off with another divider.

- Rendered description (placeholders resolved at `max-level`, since there's no specific item)
- Max level, weight, anvil cost
- Permission and required-level gates, if set
- Conflicts, if any
- Whether it's `combinable`
- Charges (how many uses before it disappears), if set
- Every configured [acquisition path](Acquisition-Paths) — villager trade, drop, craft, loot,
  fishing, piglin barter, mob equipment. A `fishing` path's per-biome chances and
  `additional-drops` are broken out as their own lines, not just the flat top-level `chance`
- Every effect rule, as `TRIGGER → Action`

## `/retaenchants give <player> <enchant> [level]`

Hands the target player a ready-to-use enchanted book — bypasses supported-item/table
restrictions since it's placed directly via API, not the enchanting table. `level` defaults to
`1` and is clamped to the enchant's `max-level` (with a message telling you so, if it clamped).
If the player's inventory is full, the book drops at their feet instead of being lost.

## `/retaenchants reload`

Re-reads both `enchantments.yml` and `acquisition.yml` without a restart, re-registers every
craft recipe, and re-renders lore on every already-enchanted item every online player is
currently carrying (inventory, armor, offhand, ender chest) — so an edited `description` shows up
immediately on items players already have, not just on freshly-enchanted ones.

**Live immediately after reload:**
- Effects (triggers, actions, all their fields)
- Descriptions — including on items already in a player's hands, not just newly-enchanted ones
- `permission` / `required-level`
- Every `acquisition.yml` path — villager trades, drops, crafting recipes, loot, fishing,
  piglin bartering, mob equipment

**Needs a full server restart:**
- `display-name`
- Cost fields (`weight`, `anvil-cost`, `min-cost-*`, `max-cost-*`)
- `supported-items` / `supported-tag`
- `conflicts-with`

If you add a brand-new enchant id to `enchantments.yml` and reload, that id **won't work until a
restart** — a new enchant can't be registered with Minecraft's own enchantment registry without
one. The reload command tells you this explicitly if it detects new ids.

## Next

- [Quick Start](Quick-Start) — these commands in a five-minute walkthrough
- [Acquisition Paths](Acquisition-Paths) — what `/retaenchants info` is summarizing
