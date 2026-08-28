# Defining Enchantments

Every custom enchant lives under `enchantments:` in `enchantments.yml`, keyed by a unique id
(lowercase, snake_case by convention — it becomes part of the enchantment's namespaced key).
This file answers **what an enchant is**. *How a player gets one* lives in
[`acquisition.yml`](Acquisition-Paths) instead, on purpose — identity and obtainability change
for different reasons and on different schedules.

```yaml
enchantments:

  vampiric_edge:
    display-name: "Vampiric Edge"
    description: "Steals life from every strike."
    color: dark_red
    max-level: 3
    weight: 10
    enchanting-table: true
    smithing-table-apply: true
    anvil-cost: 2
    min-cost-base: 1
    min-cost-per-level: 10
    max-cost-base: 20
    max-cost-per-level: 10
    supported-tag: SWORDS
    conflicts-with: [toxic_strike, plague_bloom]
    effects:
      - trigger: ON_HIT
        action: LIFESTEAL
        power: 0.5
      - trigger: ON_HIT
        action: DAMAGE_BOOST
        power: 0.25
```

## Top-level fields

| Field | Meaning |
|---|---|
| `display-name` | Shown in tooltips, `/retaenchants list`/`info`, and chat messages |
| `description` | An italic grey lore line applied when the item is enchanted or combined. Supports [placeholders](#description-placeholders) |
| `color` | A [NamedTextColor](https://jd.advntr.dev/api/latest/net/kyori/adventure/text/format/NamedTextColor.html) name for the enchantment's display |
| `max-level` | Highest level obtainable via table/anvil/`/retaenchants give` (clamped) |
| `weight` | Enchanting-table selection weight, vanilla scale (Sharpness is 10, Silk Touch is 1) — only matters once `enchanting-table` (below) is `true` |
| `enchanting-table` | `true` opts this enchant into the enchanting table, offered using `weight` and the cost fields here. Defaults to `false` — off unless you turn it on. Doesn't affect the anvil, which always accepts transferring a book you already have regardless. See [Acquisition Paths](Acquisition-Paths#enchanting-table--opt-in) |
| `anvil-cost` | Vanilla "anvil cost" — how expensive combining this enchant is, vanilla scale |
| `min-cost-base` / `min-cost-per-level` | Enchanting-table minimum XP-level cost curve |
| `max-cost-base` / `max-cost-per-level` | Enchanting-table maximum XP-level cost curve |
| `supported-tag` | A field name in Paper's `ItemTypeTagKeys` (e.g. `SWORDS`, `PICKAXES`, `CHEST_ARMOR`, `ENCHANTABLE_FISHING`, `ENCHANTABLE_DURABILITY`) — which items this enchant can go on. **Only one tag is ever actually used** — Minecraft's enchantment data model can bind to a single tag or an explicit item list, never several tags at once. If you list more than one (`[ENCHANTABLE_BOW, SWORDS]`), only the first is used and the rest are ignored with a startup warning. Reach for a broader tag that already covers what you need instead — e.g. `ENCHANTABLE_WEAPON` (swords/bows/crossbows/tridents) or `ENCHANTABLE_MINING` (pickaxes/axes/shovels/hoes) — or list exact items in `supported-items` |
| `supported-items` | Exact `Material` list instead of a tag, e.g. `[DIAMOND_SWORD]` — use when there's no tag that fits (shields have no `ItemTypeTagKeys` entry, for example). **Can't be combined with `supported-tag`** — for the same data-model reason above, setting both makes `supported-items` win and `supported-tag` gets ignored with a startup warning |
| `conflicts-with` | List of other enchant ids that can't coexist on the same item — enforced natively, so the table/anvil won't even offer or merge them together |
| `permission` | Permission node required to *receive or apply* this enchant |
| `required-level` | Player XP level required to receive/apply it |
| `combinable` | `false` freezes this enchant's level: the anvil can still transfer it onto a fresh item, but can't raise a level it already has. Defaults to `true`. Use for something meant to stay at whatever level it was given (a boss drop, `/retaenchants give`) forever after |
| `smithing-table-apply` | `true` opts this specific enchant into the [smithing table application](#smithing-table-application) path, on top of the anvil. Defaults to `false` — off unless you turn it on, same opt-in shape as `enchanting-table`. Only takes effect while the global `smithing-table-apply` toggle in `config.yml` also stays `true` |
| `charges` | The enchantment itself vanishes from the item once its effects have fired this many times **in total**, across every effect rule it has. Omit for unlimited uses (default) — see [Enchantment Charges](#enchantment-charges) below. Not the item's own physical durability — that's a separate system, see `durability-cost`/`durability-set-percent` below. (Older configs may still say `durability` here — still works, but `charges` is the current name, chosen specifically to not be confused with the item's own durability) |
| `effects` | List of effect rules — see [Effects](#effects) below |

Only an `ENCHANTED_BOOK` item (never a plain `BOOK`) can carry any enchantment regardless of
`supported-tag` — that's a hardcoded vanilla rule, not something you configure here.

`supported-tag`/`supported-items` is enforced at the enchanting table, the anvil, *and* the
smithing table (below). Vanilla's own anvil doesn't normally check this at all for a book being
combined onto an item — it'll merge any enchantment onto any item type by default, book
restrictions be damned — so RetaEnchants strips a mismatched enchantment back out of the anvil's
preview result itself. An armor-only enchant's book genuinely can't be combined onto a sword or a
fishing rod. To test an enchant directly on a book:

```
/give @s enchanted_book[minecraft:stored_enchantments={levels:{"retaenchants:vampiric_edge":2}}]
```

## Smithing table application

The smithing table is a second, XP-free way to apply an enchanted book — put the item in the
equipment slot and the book in the addition slot and the result merges the book's stored
enchant(s) onto the item, following the exact same rules as the anvil (`supported-tag`/
`supported-items`, `conflicts-with`, `permission`/`required-level`, and `combinable` freezing the
level once set). It only activates when the addition slot actually holds a stored-enchant book, so
it never interferes with vanilla's netherite-upgrade or armor-trim recipes.

Two things gate it, both off unless you opt in:

- **Per enchant** — `smithing-table-apply: true` on that enchant in `enchantments.yml` (see the
  [field table](#top-level-fields) above). Defaults to `false`; the anvil still accepts an
  opted-out enchant normally, it just can't be applied at the smithing table.
- **Globally** — `smithing-table-apply: true` in `config.yml` (defaults `true`, i.e. the feature
  itself is on; set it `false` to kill the whole path regardless of any per-enchant opt-in).

Unlike vanilla's own smithing recipes, the template slot isn't decorative here: set
`smithing-table-cost-item` in `config.yml` (e.g. `EMERALD`) to require one there to activate the
preview at all — exactly 1 gets consumed per application, the same way the item being enchanted
and the book already are. Leave it blank for a template slot that's still ignored, making the
whole operation free.

## Description placeholders

`description` can reference the enchant's own config values instead of hardcoding them, so the
two can never drift apart:

| Placeholder | Renders as |
|---|---|
| `{level}` | The level actually on this item (or `max-level`, for `/retaenchants info`, which has no specific item) |
| `{max-level}` | `max-level` |
| `{weight}` | `weight` |
| `{anvil-cost}` | `anvil-cost` |
| `{required-level}` | `required-level` |
| `{charges}` | `charges`, or `∞` if it isn't set |
| `{charges-remaining}` | How many charges are left on *this specific item* (or `charges` itself for `/retaenchants info`, which has no specific item) |
| `{id}` | The enchant's id |
| `{display-name}` | `display-name` |

```yaml
description: "Works its magic {charges} times before fading — {charges-remaining} left on this one."
```

**`{charges}` is a constant — it always renders the enchant's configured total and never changes.**
If you want a number in the lore that actually counts down as the item gets used, you need
`{charges-remaining}`, not `{charges}`. Writing `{charges}` where you meant `{charges-remaining}`
is an easy mistake, and the item will look "stuck" at its starting value forever even though
charges are being spent correctly behind the scenes.

Using `{level}` means the rendered line differs level to level — handled automatically.
Leveling up an enchant (or combining it at an anvil) replaces the old level's lore line with the
new one, same as any other description change on reload.

## Description colors & styles

`description` accepts standard `&`-prefixed legacy color and formatting codes, same syntax as
any other Bukkit plugin: `&0`-`&9`/`&a`-`&f` for colors, `&l` bold, `&o` italic, `&n`
underline, `&m` strikethrough, `&k` obfuscated, `&r` to reset back to the default styling.

```yaml
description: "&c&lBURNS &7on contact — {charges-remaining} charges left."
```

Text with no `&` codes renders exactly as before: italic dark gray. The instant a line has *any*
`&` code at all, italic is off by default for the whole line — legacy codes can turn italic on
(`&o`) but have no way to turn it back off, so without this a color code alone (`&c`, `&r`, etc.)
would otherwise always inherit italic from the default and there'd be no way to write a
non-italic colored line. Add `&o` yourself if you actually want italic on styled text. This
applies everywhere a description renders: item lore and `/retaenchants info`.

## Effects

Each entry in `effects:` is one **trigger → action** rule:

```yaml
effects:
  - trigger: ON_HIT
    action: LIFESTEAL
    power: 0.5
```

A single enchant can list any number of effects, on the same trigger or different ones — that's
how the more elaborate example enchants (Stormcaller, Windwalker, Guardian Angel) combine several
behaviors into one coherent identity instead of a single stat bump. See
[Triggers & Actions](Triggers-and-Actions) for the full list of both, and every action's own
config fields.

### Per-effect consequences

Optional fields that sit alongside `trigger`/`action` on any effect rule:

| Field | Effect |
|---|---|
| `cooldown-ticks` | 20 ticks = 1 second. Stops a strong effect re-firing on every single hit — recommended for anything powerful (explosions, lightning) |
| `durability-cost` | Damages the **item itself** each time this effect fires — makes a powerful effect cost something, e.g. an `EXPLOSION` that chips away at the sword that caused it. For damaging an item as a *standalone* effect on its own trigger, rather than a side effect riding along with another action, use the [`DURABILITY_DAMAGE` action](Triggers-and-Actions#actions) instead |
| `durability-set-percent` | Sets the item's remaining durability directly to this percent of max (e.g. `5.0` leaves it at 5%) instead of adding a relative cost. Wins outright over `durability-cost` if both are present on one rule |
| `backfire-chance` | 0..1 chance the *same* action also lands on the wielder, not just the target — e.g. a poison enchant that risks poisoning its own bearer |

Any numeric field on an effect (including these four) accepts a [math formula](Math-Formulas)
instead of a flat number.

An unknown trigger/action name, a config key an action doesn't use (e.g. `radius` on
`EXP_BOOST`), or an action attached to a trigger it isn't designed for (e.g. `THORNS` on
`ON_HIT` instead of `ON_DAMAGED`) is never a crash — the enchant still loads, and the server log
just points out the mistake at startup.

## Enchantment charges

`charges: 10` gives an enchant a finite number of *charges*, separate from — and stackable
with — the item's own physical durability (`durability-cost`/`durability-set-percent` above).
This is intentionally a different word from "durability": it's the enchant's own use-count, not
the item's — those two run down independently and can even coexist on the same enchant.

```yaml
executioner:
  # ...
  charges: 10 # explosive power isn't infinite - the enchant itself is gone after 10 kills
  effects:
    - trigger: ON_KILL
      action: EXPLOSION
      power: 1.5
      cooldown-ticks: 40
```

Every time *any* of the enchant's effect rules fires, it spends one charge. An enchant with
several effects on the same trigger burns through charges faster, since each one fires (and
charges) independently — same as `cooldown-ticks`/`durability-cost` already do per rule. Once
charges hit zero, the enchantment is removed from the item outright (and its lore line
refreshed) — not just disabled.

Charges are tracked **per item instance** in that item's own persistent data, so two items
carrying the same enchant wear it down independently, and reload/level-ups/anvil transfers don't
touch the count.

Add an `ON_CHARGES_BREAK` effect to react to the moment charges hit zero and the enchant
disappears — a farewell message, a sound, a burst of particles:

```yaml
executioner:
  # ...
  charges: 10
  effects:
    - trigger: ON_KILL
      action: EXPLOSION
      power: 1.5
    - trigger: ON_CHARGES_BREAK
      action: MESSAGE
      text: "&7Executioner has run out of charges."
    - trigger: ON_CHARGES_BREAK
      action: PARTICLE
      particle: SMOKE
      count: 20
```

`ON_CHARGES_BREAK` fires once, for that one enchant only, at the exact moment it runs out —
regardless of which of its own effect rules spent the final charge. Since the enchant is already
gone from the item by then, it can't carry its own `cooldown-ticks`/`durability-cost`/
`backfire-chance` — those don't apply here.

`charges` was called `durability` before — easily confused with the item's own vanilla
durability, which is a completely separate thing (`durability-cost`/`durability-set-percent`
above). The old field name, and the old `{durability}`/`{durability-remaining}` placeholders and
`ON_DURABILITY_BREAK` trigger name, all still work exactly as before — nothing breaks — but
`charges`/`{charges}`/`{charges-remaining}`/`ON_CHARGES_BREAK` are the current names going
forward.

## Upgrading & combining

Level 1 + level 1 = level 2 (same as vanilla Sharpness/Protection/etc.) needs no config of its
own — it's the anvil's own native merge behavior, and it already applies to every RetaEnchants
enchant because these are real registered enchantments, not NBT hacks. What you control per
enchant is the curve it upgrades along: `max-level` caps how far it can go, and
`anvil-cost`/`min-cost-*`/`max-cost-*` set how many XP levels combining costs at each step.

## Soulbound-style "survives death" enchants

These aren't a special config flag — just an `ON_DEATH` effect using the `KEEP_ON_DEATH` action,
like any other effect rule:

```yaml
soulbound:
  display-name: "Soulbound"
  description: "Bound to you — it won't be lost when you fall."
  max-level: 3
  supported-tag: ENCHANTABLE_DURABILITY
  effects:
    - trigger: ON_DEATH
      action: KEEP_ON_DEATH
      durability-set-percent: 5
```

That also means they get `durability-cost`/`cooldown-ticks`/etc. for free — a future
"explodes on death" enchant would just be a different action on the same `ON_DEATH` trigger.

## Bows and arrows

An arrow doesn't normally carry a reference to the bow that fired it, so `ON_HIT` couldn't
otherwise see a bow's enchantments once the arrow lands. RetaEnchants tracks this itself — it
remembers the bow at `ON_SHOOT_BOW` and recalls it when the arrow hits — so `ON_HIT` works from
a bow the same way it does from a melee weapon. Thrown tridents already carry their own item and
just work. Hand-thrown items with no enchant slot of their own (snowballs, eggs, ender pearls)
have nothing to attribute a hit to, so they're intentionally not handled.

## Next

- [Triggers & Actions](Triggers-and-Actions) — every trigger and action, with their own fields
- [Math Formulas](Math-Formulas) — scale any numeric field by level
- [Acquisition Paths](Acquisition-Paths) — make the enchant obtainable in-game
