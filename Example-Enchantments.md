# Example Enchantments

RetaEnchants ships with **23 example enchantments** covering every mechanic the plugin supports.
They're meant to be read directly in `enchantments.yml` as a working reference while you write
your own — every one of them is a real, functional enchant, not a stub.

## Single-focus enchants

These pair one clear idea with one or two effects — the simplest pattern to copy for a new enchant.

| Enchant | Slot | What it does |
|---|---|---|
| **Vampiric Edge** | Sword | Lifesteal + a damage boost on every hit |
| **Ignition** | Sword | Sets targets ablaze on hit |
| **Executioner** | Sword | A killing blow explodes — gated behind a permission and player level, and [charge-limited](Defining-Enchantments#enchantment-charges) to 10 kills before the enchant itself is spent |
| **Toxic Strike** | Sword | Poisons on hit, with a 15% [backfire chance](Defining-Enchantments#per-effect-consequences) of poisoning yourself too |
| **Thorned Plating** | Chestplate | Reflects damage + reduces it, plus a cooldown-limited emergency heal at low health (`ON_LOW_HEALTH`) |
| **Prospector** | Pickaxe | Bonus XP and a magnet radius on block break |
| **Lucky Catch** | Fishing rod | Bonus XP on every catch |
| **Arcane Angler** | Fishing rod | Boosts the chance of catching a custom-enchant book on every cast (`FISHING_LUCK`) |
| **Soulbound** | Any durable item | Survives death — see [Soulbound-style enchants](Defining-Enchantments#soulbound-style-survives-death-enchants) below |
| **Piercing Shot** | Bow | Extra arrow damage — `combinable: false`, so it stays fixed at whatever level it was given |
| **Springheel** | Boots | A double-jump hop, plus reduced fall damage |
| **Bulwark** | Shield | Reflects damage and knocks back attackers on a blocked hit |
| **Prankster** | Sword | Nausea, a launch, a "denied" sound, and note particles on hit — a joke enchant, no bonus damage |
| **Replenishing** | Hoe | Auto-replants whatever fully-grown crop it just broke, consuming a matching seed from the player's inventory (`ON_CROP_BREAK` + `REPLANT_CROP`) |
| **Bountiful Harvest** | Hoe | Harvests and replants a 3x3 area of fully-grown crops around the one it broke (`HARVEST_AREA`) — conflicts with Replenishing, since it already replants the center block itself |
| **Runic Infusion** | Sword | Right-click grants Vampiric Edge onto the item itself (`ON_INTERACT` + `APPLY_ENCHANT`) — an item that upgrades itself when used |
| **Spawner Snatcher** | Shears | Breaking a monster spawner gives it back as a placeable item preserving its mob type (`ON_SPAWNER_BREAK` + `SILK_TOUCH_SPAWNER`) — gated behind a permission and player level, and [charge-limited](Defining-Enchantments#enchantment-charges) to 1 use, so the enchant is spent the moment it does its job |

### Soulbound, in full

```yaml
soulbound:
  display-name: "Soulbound"
  description: "Bound to you — it won't be lost when you fall."
  max-level: 3
  supported-tag: ENCHANTABLE_DURABILITY
  effects:
    - trigger: ON_DEATH
      action: KEEP_ON_DEATH
      # An absolute outcome, not a cost: left at exactly 5% durability at level 1 (one hit from
      # breaking, regardless of how undamaged it was before dying), rising to 20% at level 2 and
      # 35% at level 3 - investing in the enchant buys a less dramatic outcome.
      durability-set-percent: 5
```

Not a special config flag — just an `ON_DEATH` effect using `KEEP_ON_DEATH`, like any other
effect rule. That's also why it can carry a `durability-set-percent` consequence: being saved
from death isn't free.

## Enchants worth conflicts

**Vampiric Edge**, **Toxic Strike**, and **Plague Bloom** all list each other in
`conflicts-with` — a blade can't both feed on blood and drip poison, and can't carry two
different poison-flavored identities at once. Native anvil/table exclusivity means the game
won't even offer or merge them together.

**Replenishing** and **Bountiful Harvest** conflict with each other too, for a simpler reason:
Bountiful Harvest's area harvest already replants the block that triggered it, so stacking
Replenishing on top would just be a redundant no-op rather than a real interaction.

## Multi-effect showcase enchants

The remaining enchants combine several effects — sometimes across several different triggers —
into one coherent identity, rather than treating each effect as its own standalone enchant.
This is the pattern to study once you're ready to build something more ambitious than a single
stat bump.

### Stormcaller (sword)
*"Thunder answers every strike."*

Four effects across two triggers: a cooldown-limited, durability-costing `LIGHTNING` strike on
hit, a knockback on the same hit, a thunder sound cue, and a firework on kill. The lightning
effect alone would be a fine enchant; stacked with the others it reads as one identity — a
pocket Channeling with its own flair.

### Windwalker (boots)
*"The wind never lets you fall for long."*

A sneak-triggered dash (`BLINK`, costing durability), a jump-triggered double-jump hop
(`LAUNCH`), and reduced fall damage to soften the landing from either. Three triggers, one
mobility identity.

### Earthbreaker (leggings)
*"The ground pays for every fall you take."*

Turns fall damage into a weapon: a `GROUND_SLAM` on landing (its `power` scales via a
[formula](Math-Formulas), `"1 + level * 0.5"`), a particle burst for impact (`count` also
formula-driven), and damage reduction so the wearer doesn't pay the same price they're dealing
out.

### Guardian Angel (chestplate)
*"When the totem saves you, it saves all of you."*

All four effects fire together off the single moment a totem saves you (`ON_TOTEM_USE`): heal,
cleanse negative effects, a firework, and a level-up sound. One trigger, one dramatic payoff.

### Plague Bloom (sword)
*"Death here is only the beginning of the spreading."*

Poisons on hit like Toxic Strike, but on a kill the poison doesn't die with its host — a
`POTION_CLOUD` spreads it to anyone nearby. Two triggers building one theme: this blade's poison
outlives its target.

### Treasure Hunter (fishing rod)
*"The sea shares its bounty gladly with you."*

Bonus XP, food saturation, and a sound cue, all on `ON_FISH_CATCH` — a fishing rod that rewards
every single catch, not just the rare treasure rolls.

## Where they get obtained

Several of these are also wired into [`acquisition.yml`](Acquisition-Paths) as worked examples
of every path type:

| Enchant | Acquisition path(s) shown |
|---|---|
| Vampiric Edge | Villager trade (Librarian) **and** a block-break bonus while harvesting crops that applies directly to a carried sword, no book involved |
| Toxic Strike | Villager trade (Cleric — a different profession, to show it's configurable) |
| Thorned Plating | Mob drop (Zombie, Skeleton) |
| Prospector | Crafting recipe **and** a block-break bonus while mining ore |
| Lucky Catch | Mob drop (Drowned) **and** fishing — two independent paths to the same book |
| Piercing Shot | Mob equipment (Skeletons/Strays occasionally spawn already carrying it) |
| Guardian Angel | Chest loot (Ancient City, End City Treasure — rare enough for the deepest structures) |
| Treasure Hunter | Piglin bartering |
| Spawner Snatcher | Chest loot (Ancient City, Stronghold Corridor — rare enough for a late-game power spike) |

## Next

- [Defining Enchantments](Defining-Enchantments) — write your own from scratch
- [Triggers & Actions](Triggers-and-Actions) — the full action catalog these enchants draw from
- [Acquisition Paths](Acquisition-Paths) — the eight acquisition types shown above, in full
