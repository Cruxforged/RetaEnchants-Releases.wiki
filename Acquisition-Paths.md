# Acquisition Paths

`enchantments.yml` defines *what an enchant is*. `acquisition.yml` defines **how a player
actually gets one** — kept as a separate file on purpose, since identity and obtainability
change for different reasons and on different schedules.

## Always available, no config needed

| Path | Notes |
|---|---|
| **Anvil** | Transfer (book → item) and upgrade (level + level = level+1) only — vanilla's native merge behavior, since these are real registered enchantments. Works regardless of whether the enchant is opted into the enchanting or smithing table below |
| **`/retaenchants give <player> <enchant> [level]`** | The admin toolkit — see [Commands](Commands) |

## Enchanting table — opt-in

Unlike the anvil and `/retaenchants give`, the enchanting table is **off by default** for every
enchant. Set `enchanting-table: true` on an enchant in `enchantments.yml` to make vanilla's own
selection algorithm start considering it there, weighted by that enchant's `weight` and cost
fields the same way it would for Sharpness or Protection:

```yaml
vampiric_edge:
  # ...
  weight: 10
  enchanting-table: true
```

Every enchant in the bundled `enchantments.yml` sets this to `true` so the example pack stays
playable out of the box — a custom enchant you write yourself starts opted **out**, reachable
only through the anvil, `/retaenchants give`, and whatever `acquisition.yml` paths you configure
for it, until you explicitly turn the table on for it too.

## Smithing table — opt-in

Also **off by default** for every enchant, same shape as the enchanting table above but a second
way to *apply* a book you already have rather than a way to *obtain* one. Set
`smithing-table-apply: true` on an enchant in `enchantments.yml` and it can be applied at a
smithing table — equipment in the base slot, book in the addition slot — following the exact same
`supported-tag`/`conflicts-with`/`permission` rules as the anvil, with no XP cost. See [Smithing
table application](Defining-Enchantments#smithing-table-application) for the full mechanics,
including the optional `smithing-table-cost-item` (in `config.yml`, global) that requires an item
in the table's third slot to activate it at all. A global `smithing-table-apply: false` in
`config.yml` disables the whole path regardless of any per-enchant opt-in.

## Configured per-enchant in `acquisition.yml`

Eight independent, optional paths. An enchant can have any combination of them, or none at all
(in which case it's only reachable via the anvil, `/retaenchants give`, and the table if opted in
above). Entries are keyed by the same enchant id used in `enchantments.yml`:

```yaml
acquisition:

  vampiric_edge:
    villager-trade:
      profession: LIBRARIAN
      chance: 0.1
      price: 14
      level: 1
      max-uses: 3

  lucky_catch:
    drop:                    # a drowned dropping a fishing enchant is thematic...
      chance: 0.03
      level: 1
      entity-types: [DROWNED]
    fishing:                 # ...and it can just as well catch itself, independently
      chance: 0.02
      level: 1
      # see the fishing section below for per-biome chances and bonus additional-drops
```

An id here that doesn't match any enchant in `enchantments.yml` is ignored with a startup
warning — never a crash, same as any other typo in this plugin.

### villager-trade

A matching villager occasionally offers this as a trade instead of a vanilla one.

| Field | Meaning | Default |
|---|---|---|
| `profession` | Any vanilla `Villager.Profession` (`LIBRARIAN`, `CLERIC`, `ARMORER`, `BUTCHER`, `CARTOGRAPHER`, `FARMER`, `FISHERMAN`, `FLETCHER`, `LEATHERWORKER`, `MASON`, `SHEPHERD`, `TOOLSMITH`, `WEAPONSMITH`) | `LIBRARIAN` |
| `chance` | 0..1, rolled independently every time that villager offers a new trade slot — competes with vanilla trades, not a guarantee | `0.1` |
| `price` | Emerald cost | `12` |
| `level` | Book level offered | `1` |
| `max-uses` | Trade uses before restock | `3` |

### drop

A matching entity's death can drop an enchanted book.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every matching death | `0.02` |
| `level` | Book level dropped | `1` |
| `entity-types` | e.g. `[ZOMBIE, SKELETON]` — omit/empty for any entity | any |

### block-break

A matching block break has a chance to drop an enchanted book, tossed naturally at the block's
own location alongside whatever it normally drops.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every matching break | `0.01` |
| `level` | Book/enchant level granted | `1` |
| `block-types` | e.g. `[IRON_ORE, DEEPSLATE_IRON_ORE]` — omit/empty for any block | any |
| `tool-types` | e.g. `[IRON_PICKAXE, DIAMOND_PICKAXE]` — what must be in the player's main hand — omit/empty for any (or no) tool | any |
| `apply-directly` | `true` skips the book — see below | `false` |

```yaml
prospector:
  block-break:
    chance: 0.015
    level: 1
    block-types: [IRON_ORE, DEEPSLATE_IRON_ORE, GOLD_ORE, DEEPSLATE_GOLD_ORE, DIAMOND_ORE, DEEPSLATE_DIAMOND_ORE, ANCIENT_DEBRIS]
    tool-types: [WOODEN_PICKAXE, STONE_PICKAXE, IRON_PICKAXE, GOLDEN_PICKAXE, DIAMOND_PICKAXE, NETHERITE_PICKAXE]
```

Scope `block-types` to blocks that aren't trivially placed-and-broken for free (ores, not
dirt/cobblestone) if you're worried about a player farming this by placing and re-breaking the
same block — the plugin doesn't distinguish a player-placed block from a naturally-generated one.

Scope `tool-types` when the block break alone isn't a strong enough signal — e.g. mining ore
bare-handed still fires `BlockBreakEvent`, so `prospector` above requires an actual pickaxe in
hand for the roll to happen at all.

#### apply-directly (skip the book)

With `apply-directly: true`, a successful roll doesn't drop a book at all — it applies the
enchant straight to the first item in the player's inventory (storage, armor, off-hand) that can
actually take it, checked the same way the enchanting table/anvil would (`supported-tag`/
`supported-items`, existing level, `conflicts-with`). If nothing in the inventory qualifies, it
falls back to dropping the book as normal, so the roll is never wasted.

This is how you make a *harvesting* action reward a *different* item — e.g. a sword-only enchant
that occasionally lands on your sword while you're harvesting crops, without needing a hoe-only
enchant at all:

```yaml
vampiric_edge:
  block-break:
    chance: 0.01
    level: 1
    block-types: [WHEAT, CARROTS, POTATOES, BEETROOTS]
    apply-directly: true
```

Vampiric Edge only supports `SWORDS`, so the hoe doing the harvesting is skipped automatically —
the enchant lands on a sword elsewhere in the player's inventory instead. The player gets a
short chat message when this happens (`lang/*.yml` → `acquisition.applied-directly`).

### craft

A crafting recipe that outputs the enchanted book directly, no RNG involved — shapeless
(default) or shaped.

| Field | Meaning | Default |
|---|---|---|
| `level` | Book level produced | — |
| `shaped` | `false` = shapeless (a flat ingredient list, any arrangement), `true` = shaped (a specific grid layout) | `false` |
| `ingredients` | Shapeless only — plain `Material` names, e.g. `[BOOK, LAPIS_LAZULI, GLOWSTONE_DUST]` | — |
| `shape` | Shaped only — 1-3 rows, e.g. `["III", "IBI", "III"]` for a 3x3 grid. Each row is 1-3 characters; a space means that grid cell is left empty | — |
| `key` | Shaped only — maps each shape symbol to a `Material` name, e.g. `{I: IRON_INGOT, B: BOOK}` | — |

```yaml
prospector:
  craft: # shapeless (default) - any arrangement of these three items
    level: 1
    ingredients: [BOOK, IRON_INGOT, IRON_INGOT, REDSTONE]

executioner:
  craft: # shaped - the exact 3x3 layout below, nothing else
    level: 1
    shaped: true
    shape: ["NIN", "IBI", "NIN"]
    key: { N: NETHERITE_SCRAP, I: IRON_INGOT, B: BOOK }
```

An invalid shape (inconsistent row lengths, more than 3 rows, a symbol missing from `key`) is
never a crash — the recipe is skipped with a startup warning, same as any other malformed value
in this plugin's config.

Recipes are (re-)registered on startup and on `/retaenchants reload` — reload unregisters and
re-registers every craft recipe for you, even though vanilla recipes normally can't change after
registration.

### loot

Adds the book into vanilla loot generation — dungeon, mineshaft, village, bastion,
buried-treasure chests, etc. — via every matching loot-table roll.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every matching loot-table roll | `0.02` |
| `level` | Book level generated | `1` |
| `loot-tables` | The value half of the vanilla loot table key, everything after `minecraft:`, e.g. `["chests/simple_dungeon", "chests/buried_treasure"]`. Omit/empty to match **any table under `chests/`** — i.e. any chest, anywhere, without listing them all | any chest |

### fishing

A chance for a fishing rod to reel in this book as a bonus **alongside** whatever was actually
caught — not swapped in for the vanilla fish/junk/treasure roll. It's tossed from the bobber
with the exact same velocity vanilla itself throws a caught fish at the player with, landing
right at their feet — not dropped with zero motion, where a small item could sit in the water
and sink, drift under ice, or go unnoticed.

The roll happens on *every* successful catch regardless of what vanilla awarded — it doesn't need
the player to have also gotten the rare vanilla treasure roll.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every successful catch. Also the fallback used for any `biomes` map entry that omits its own value | `0.02` |
| `level` | Book level caught | `1` |
| `biomes` | Biome names, checked against the bobber's own location. Vanilla biomes need no namespace (`RIVER` means `minecraft:river`); a custom biome added by a datapack needs its full namespaced key, e.g. `terralith:andesite_caves`. Omit/empty to match any biome at the top-level `chance`. Accepts **either** a plain list `[RIVER, SWAMP, terralith:andesite_caves]` (all listed biomes share the top-level `chance`) **or** a map of biome → chance for per-biome odds, e.g. `{RIVER: 0.05, SWAMP: 0.08, "terralith:andesite_caves": 0.1}` | any |
| `additional-drops` | Optional list of bonus items, each rolled **independently** right after the book is awarded — a bonus catch on top of the bonus catch. Each entry: `item` (`Material` name, required), `amount` (default `1`), `chance` (0..1, default `1.0`) | none |

**Optional RetaCore bridge:** if [RetaCore](https://github.com/Cruxforged/RetaCore) is installed,
a player's RetaCore "fishing" skill level raises the odds of *every* fishing acquisition roll on
this page — both the book itself and its `additional-drops` — by a straight percent-per-level
multiplier, stacking with (not replacing) any fishing-rod luck enchant's own bonus. Configured in
this plugin's own `config.yml`, not `acquisition.yml`:

```yaml
retacore-integration:
  fishing-level-bonus-percent: 2.0   # +2% per RetaCore fishing level, e.g. level 5 = +10%
```

Entirely read-only and one-directional (RetaEnchants never writes anything into RetaCore) —
no-ops completely if RetaCore isn't installed, same fail-soft shape as every other Cruxforged
cross-plugin integration. See RetaCore's own `docs/API.md` for the contract, and its
`docs/Skills.md` for what else levels up the "fishing" skill (catching fish is one path among
several — RetaCore's own `FishingListener` grinds it too, independent of this bridge).

Give the win some fanfare with an `ON_FISHING_ACQUIRE` effect on the enchant itself — any action
works (`PARTICLE`, `PLAY_SOUND`, `MESSAGE`, a `FIREWORK`, whatever fits), same as any other
trigger:

```yaml
lucky_catch:
  # ...
  effects:
    - trigger: ON_FISHING_ACQUIRE
      action: PARTICLE
      particle: HAPPY_VILLAGER
      count: 20
    - trigger: ON_FISHING_ACQUIRE
      action: PLAY_SOUND
      sound: entity.player.levelup
```

Biome mismatches near coastlines are a common surprise here: Minecraft splits several ocean
biomes into shallow/deep variants (`ocean` vs `deep_ocean`, `frozen_ocean` vs
`deep_frozen_ocean`, etc.) — if `biomes` only lists the shallow one, fishing over deeper water
silently won't match. Check the actual biome at the bobber (F3 debug screen) if a `biomes`-scoped
fishing rule doesn't seem to be firing.

```yaml
lucky_catch:
  fishing:
    level: 1
    chance: 0.02
    biomes:
      RIVER: 0.05
      SWAMP: 0.08
      OCEAN: 0.02
    additional-drops:
      - item: NAUTILUS_SHELL
        amount: 1
        chance: 0.25
      - item: PRISMARINE_CRYSTALS
        amount: 2
        chance: 0.5
```

A `biomes` map entry naming an unknown biome, or an `additional-drops` entry naming an unknown
`item`, is skipped with a startup warning rather than a crash — same as any other malformed value
in this plugin's config.

### piglin-barter

A chance for a piglin to barter this book back when a player trades it gold.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently every time a piglin finishes bartering | `0.02` |
| `level` | Book level bartered | `1` |

### mob-equipment

A chance for a naturally-spawning mob to already be wielding/wearing a copy of the item with
this enchant on it — kill it (equipment drop is vanilla's own chance, not guaranteed) or just
admire the danger. **Spawner-based spawns are intentionally excluded**, so a mob farm can't be
used to mass-produce free equipment.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every matching natural spawn | `0.01` |
| `level` | Level the equipped copy carries | `1` |
| `entity-types` | Required, at least one — e.g. `[SKELETON, STRAY]` | — |
| `item` | `Material` name for the equipped piece, e.g. `BOW` or `IRON_SWORD` | — |
| `slot` | `HAND`, `OFF_HAND`, `HEAD`, `CHEST`, `LEGS`, or `FEET` | `HAND` |

## Permission & required-level gating

Every path with an **identifiable receiving player** — `villager-trade`, `drop`, `block-break`,
`craft`, `fishing` — re-checks that player's `permission`/`required-level` gate from `enchantments.yml`
at the moment they'd actually receive the item. That's the same gate the enchanting table
enforces, applied consistently, so it can't be routed around by configuring one of these paths
instead of relying on the table alone.

`loot`, `piglin-barter`, and `mob-equipment` have no single recipient at the moment they're
generated (loot is rolled into a chest, not handed to a player; a spawning mob isn't "given" its
gear by anyone), so they're intentionally left ungated — same as vanilla loot generation itself.

## Reloading

`/retaenchants reload` re-reads `acquisition.yml` the same as `enchantments.yml`. Every path above
is live again immediately, including `craft` (which normally can't change after a recipe is
registered — reload handles the unregister/re-register for you).

## Next

- [Defining Enchantments](Defining-Enchantments) — the enchant identity these paths hand out
- [Commands](Commands) — `/retaenchants info` shows every configured acquisition path for an enchant
