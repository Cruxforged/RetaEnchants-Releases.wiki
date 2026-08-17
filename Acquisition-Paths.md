# Acquisition Paths

`enchantments.yml` defines *what an enchant is*. `acquisition.yml` defines **how a player
actually gets one** — kept as a separate file on purpose, since identity and obtainability
change for different reasons and on different schedules.

## Always available, no config needed

| Path | Notes |
|---|---|
| **Enchanting table** | Free — vanilla's own selection algorithm already considers every Enchantia enchant using its `weight` and cost fields from `enchantments.yml` |
| **Anvil** | Transfer (book → item) and upgrade (level + level = level+1) only — vanilla's native merge behavior, since these are real registered enchantments |
| **`/enchantia give <player> <enchant> [level]`** | The admin toolkit — see [Commands](Commands) |

## Configured per-enchant in `acquisition.yml`

Seven independent, optional paths. An enchant can have any combination of them, or none at all
(in which case it's only reachable via the three paths above). Entries are keyed by the same
enchant id used in `enchantments.yml`:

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

### craft

A shapeless crafting recipe that outputs the enchanted book directly, no RNG involved.

| Field | Meaning |
|---|---|
| `level` | Book level produced |
| `ingredients` | Plain `Material` names, e.g. `[BOOK, LAPIS_LAZULI, GLOWSTONE_DUST]` |

Recipes are (re-)registered on startup and on `/enchantia reload` — reload unregisters and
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
caught — dropped at the bobber, not swapped in for the vanilla fish/junk/treasure roll.

| Field | Meaning | Default |
|---|---|---|
| `chance` | 0..1, rolled independently on every successful catch | `0.02` |
| `level` | Book level caught | `1` |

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

Every path with an **identifiable receiving player** — `villager-trade`, `drop`, `craft`,
`fishing` — re-checks that player's `permission`/`required-level` gate from `enchantments.yml`
at the moment they'd actually receive the item. That's the same gate the enchanting table
enforces, applied consistently, so it can't be routed around by configuring one of these paths
instead of relying on the table alone.

`loot`, `piglin-barter`, and `mob-equipment` have no single recipient at the moment they're
generated (loot is rolled into a chest, not handed to a player; a spawning mob isn't "given" its
gear by anyone), so they're intentionally left ungated — same as vanilla loot generation itself.

## Reloading

`/enchantia reload` re-reads `acquisition.yml` the same as `enchantments.yml`. Every path above
is live again immediately, including `craft` (which normally can't change after a recipe is
registered — reload handles the unregister/re-register for you).

## Next

- [Defining Enchantments](Defining-Enchantments) — the enchant identity these paths hand out
- [Commands](Commands) — `/enchantia info` shows every configured acquisition path for an enchant
