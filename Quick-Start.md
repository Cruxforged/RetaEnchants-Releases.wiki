# Quick Start

All `/retaenchants` commands (alias `/re`) require the `retaenchants.admin` permission
(op-only by default).

```
/retaenchants list                          # every registered enchant
/retaenchants info vampiric_edge            # full details: effects, gates, acquisition paths
/retaenchants give <player> <enchant> [lvl] # hand someone a ready-to-use enchanted book
/retaenchants reload                        # re-read the yml files without a restart
```

## A five-minute tour

1. **See what's loaded:**
   ```
   /retaenchants list
   ```
   Prints every enchant id, display name, and max level currently registered.

2. **Inspect one:**
   ```
   /retaenchants info vampiric_edge
   ```
   Shows its rendered description, max level/weight/anvil-cost, any permission or
   required-level gate, conflicts, charges (if it has any), every configured acquisition
   path, and its full effect list (trigger → action).

3. **Get a book in hand:**
   ```
   /retaenchants give <yourname> vampiric_edge 2
   ```
   Levels above `max-level` are clamped automatically, with a message telling you so.

4. **Change something and reload:**
   Open `enchantments.yml`, tweak an effect's `power`, save, then run:
   ```
   /retaenchants reload
   ```
   Effects, descriptions, permissions, required-level, and every `acquisition.yml` path
   (villager trades, drops, crafting, loot, fishing, piglin bartering, mob equipment) are live
   immediately. `display-name`, costs, `supported-items`/`supported-tag`, and `conflicts-with`
   need a full restart — RetaEnchants will tell you which, if you touched one.

5. **Try the enchanting table.** The bundled example enchants all have `enchanting-table: true`
   set, so they show up at the table, anvil, and grindstone using their own `weight` and
   `anvil-cost`/`min-cost-*`/`max-cost-*` — no extra step needed for these. A custom enchant you
   write yourself starts opted **out** of the table until you add that field — see
   [Acquisition Paths](Acquisition-Paths#enchanting-table--opt-in).

## What ships out of the box

21 example enchantments covering every mechanic RetaEnchants supports — read them directly in
`enchantments.yml` as a reference while you write your own. See
[Example Enchantments](Example-Enchantments) for a guided tour, including highlights like
**Vampiric Edge** (lifesteal), **Soulbound** (survives death, at a durability cost that shrinks
as you level it up), **Windwalker** (sneak-dash + double-jump boots combo), and **Guardian
Angel** (heal + cleanse + fireworks the moment a totem saves you).

## Next

- [Defining Enchantments](Defining-Enchantments) — write your own enchant from scratch
- [Acquisition Paths](Acquisition-Paths) — make it obtainable in-game beyond `/retaenchants give`
