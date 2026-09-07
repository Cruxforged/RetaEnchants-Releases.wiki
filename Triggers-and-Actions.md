# Triggers & Actions

Every effect rule in `enchantments.yml` pairs one **trigger** (when it fires) with one
**action** (what it does), plus optional [consequences](Defining-Enchantments#per-effect-consequences)
and any number of action-specific fields. Any numeric field listed below also accepts a
[math formula](Math-Formulas) instead of a flat number.

## Triggers

| Trigger | Fires when |
|---|---|
| `ON_HIT` | A weapon (melee or thrown) lands on a living entity |
| `ON_KILL` | That hit was fatal |
| `ON_DAMAGED` | The wearer of an armor piece takes any damage |
| `ON_SHOOT_BOW` | A bow or crossbow is fired |
| `ON_BLOCK_BREAK` | A tool breaks a block |
| `ON_CONSUME` | A food or drink item is eaten/drunk |
| `ON_BLOCK_PLACE` | A block is placed |
| `ON_FISH_CATCH` | A fishing rod reels in a catch |
| `ON_DEATH` | The wearer/holder of the item dies (the item's own owner — not a kill) |
| `ON_JUMP` | The wearer of a boot jumps |
| `ON_SNEAK` | The holder starts sneaking |
| `ON_SPRINT` | The holder starts sprinting |
| `ON_BLOCK_WITH_SHIELD` | The holder blocks an attack with a shield |
| `ON_FALL_DAMAGE` | The wearer of an armor piece takes fall damage specifically |
| `ON_ITEM_PICKUP` | The holder picks up a dropped item |
| `ON_LOW_HEALTH` | The wearer's health drops below `config.yml`'s `low-health-threshold` — re-checks on **every damage tick** spent below the threshold, so give it a `cooldown-ticks` unless you want it firing constantly |
| `ON_TOTEM_USE` | The holder is saved from death by a Totem of Undying |
| `ON_REVIVE` | The holder respawns after dying — fires against whatever's equipped (main hand, off hand, armor) at that moment, so it mainly matters on a `keepInventory` server or once gear makes its way back to the player |
| `ON_ELYTRA_GLIDE` | The wearer of a chestplate starts gliding with an elytra |
| `ON_CHARGES_BREAK` | This enchant's own `charges` count just hit zero and it was removed from the item — see [Enchantment Charges](Defining-Enchantments#enchantment-charges). Can't carry `cooldown-ticks`/`durability-cost`/`backfire-chance` of its own, since the enchant is already gone by the time it fires. Was called `ON_DURABILITY_BREAK` before — the old name still works |
| `ON_FISHING_ACQUIRE` | This specific enchant's book was just awarded to a player via its own `fishing` [acquisition rule](Acquisition-Paths#fishing) — not a rod's already-equipped enchant catching something, a brand new book being given out |
| `ON_CROP_BREAK` | A tool breaks a **fully-grown** wheat/carrots/potatoes/beetroots/nether wart crop specifically (also fires `ON_BLOCK_BREAK` for the same break) — an immature crop broken early doesn't trigger this |
| `ON_SPAWNER_BREAK` | A tool breaks a monster spawner block specifically (also fires `ON_BLOCK_BREAK` for the same break) |

## Actions

An action attached to a trigger it isn't designed for still loads fine — it just usually no-ops
at runtime (e.g. `THORNS` needs an attacker to reflect onto, so it does nothing on
`ON_BLOCK_BREAK`) and the server logs a warning explaining why, so "why isn't this doing
anything" becomes a log line instead of a mystery. The **Designed for** column below is that
same advisory list.

| Action | Fields | Designed for |
|---|---|---|
| `DAMAGE_BOOST` | `power` (default `1.0`, per-level) | `ON_HIT` |
| `LIFESTEAL` | `power` (default `1.0`, per-level) | `ON_HIT`, `ON_KILL` |
| `EXPLOSION` | `power` (default `1.0`, per-level) — hard-capped by `config.yml`'s `max-explosion-power` regardless of what this says | `ON_HIT`, `ON_KILL` |
| `IGNITE` | `seconds-per-level` (default `1.0`, per-level) | `ON_HIT`, `ON_KILL` |
| `APPLY_POTION` | `effect` (potion effect key, e.g. `poison`), `duration-ticks` (default `60`), `amplifier-per-level` (default `0`) | any |
| `KNOCKBACK` | `power` (default `0.5`, per-level) | `ON_HIT`, `ON_BLOCK_WITH_SHIELD` |
| `THORNS` | `percent-per-level` (default `10.0`) | `ON_DAMAGED`, `ON_BLOCK_WITH_SHIELD` |
| `DAMAGE_REDUCTION` | `percent-per-level` (default `10.0`) | `ON_DAMAGED`, `ON_BLOCK_WITH_SHIELD`, `ON_FALL_DAMAGE` |
| `EXP_BOOST` | `power` (default `1.0`, per-level) | `ON_KILL`, `ON_BLOCK_BREAK`, `ON_FISH_CATCH`, `ON_ITEM_PICKUP` |
| `FISHING_LUCK` | `percent-per-level` (default `10.0`, per-level) — boosts the chance of catching any custom-enchant book (from every enchant's own `fishing` [acquisition rule](Acquisition-Paths#fishing)) by this percentage; multiple matching rules on the rod stack additively before being applied | `ON_FISH_CATCH` only |
| `HEAL` | `power` (default `1.0`, per-level) | any |
| `DURABILITY_REPAIR` | `amount-per-level` (default `1.0`, per-level) | any |
| `DURABILITY_DAMAGE` | `amount-per-level` (default `1.0`, per-level), `set-percent` (optional, flat — wins outright over `amount-per-level` if present) — damages the item itself as its own action, the same two modes as the [`durability-cost`/`durability-set-percent` consequences](Defining-Enchantments#per-effect-consequences) offer, just usable on its own trigger instead of only riding along with another action | any |
| `MAGNET` | `radius` (default `4.0`, flat) | any |
| `LIGHTNING` | — | `ON_HIT`, `ON_KILL` |
| `KEEP_ON_DEATH` | — (see [Soulbound-style enchants](Defining-Enchantments#soulbound-style-survives-death-enchants)) | `ON_DEATH` only |
| `FREEZE` | `seconds-per-level` (default `1.5`, per-level) | `ON_HIT`, `ON_KILL` |
| `LAUNCH` | `power` (default `0.8`, per-level) — launches the **wielder** when there's no target (e.g. `ON_JUMP`) | `ON_HIT`, `ON_JUMP`, `ON_SNEAK` |
| `POTION_CLOUD` | `effect`, `radius` (default `3.0`, flat), `duration-ticks` (default `100`), `amplifier-per-level` (default `0`) — an AoE lingering potion cloud | `ON_HIT`, `ON_KILL`, `ON_DAMAGED` |
| `BLINK` | `distance` (default `6.0`, flat) — a short self-teleport forward | `ON_SNEAK`, `ON_DAMAGED` |
| `CLEANSE` | — removes negative potion effects, self only | `ON_CONSUME`, `ON_TOTEM_USE`, `ON_LOW_HEALTH`, `ON_REVIVE` |
| `SATURATE` | `power` (default `2.0`, per-level) — food saturation | `ON_CONSUME`, `ON_KILL`, `ON_BLOCK_BREAK` |
| `GROUND_SLAM` | `power` (default `2.0`, per-level), `radius` (default `4.0`, flat) — AoE knockback + damage around the wielder | `ON_JUMP`, `ON_KILL` |
| `FIREWORK` | — cosmetic | `ON_KILL`, `ON_FISH_CATCH`, `ON_TOTEM_USE`, `ON_REVIVE`, `ON_FISHING_ACQUIRE`, `ON_CHARGES_BREAK` |
| `PLAY_SOUND` | `sound` (default `entity.experience_orb.pickup`), `volume` (default `1.0`, flat), `pitch` (default `1.0`, flat) — cosmetic | any |
| `PARTICLE` | `particle` (default `CRIT`), `count` (default `10.0`, flat), `spread` (plain double, default `0.3`), `speed` (plain double, default `0.05`) — cosmetic; fire several with different cooldowns/params for a custom animation | any |
| `PARTICLE_ANIMATION` | `animation` — id of a shape defined in [`particles.yml`](Particle-Animations): a `ring` that grows then shrinks, a `burst` exploding outward in every direction, or a rotating rising `spiral`. Always centered on the player. See [Particle Animations](Particle-Animations) for the full field reference | any |
| `GRANT_ADVANCEMENT` | `advancement` — the namespaced key of a real Minecraft advancement, e.g. one added by your own datapack (`mypack:got_seal_of_hafguf`); `criterion` (optional) — award just that one criterion instead of the whole thing. Omit `criterion` to award *every* remaining criterion at once, completing the advancement outright. An unknown/malformed `advancement` key just no-ops — nothing crashes if the datapack hasn't loaded yet or the key's wrong | any |
| `REPLANT_CROP` | `cost-type` (default `item`) — `item` consumes `cost-amount` (default `1`, flat) of the matching seed from the player's inventory before replanting (wheat seeds, carrot, potato, beetroot seeds, or nether wart; creative-mode players are never charged); `exp` spends `cost-amount` player levels instead; `none` replants for free. `cost-item` (optional) overrides which item is consumed instead of the crop's own seed. If the player can't afford the cost, the crop just isn't replanted — the block break itself still happens normally | `ON_CROP_BREAK` only |
| `HARVEST_AREA` | `radius` (default `1.0`, flat) — also harvests every other fully-grown crop in a `radius`-block square around the broken one (1 = 3x3), replanting all of them, including the one that triggered it; drops respect the tool (Fortune, etc.) same as a normal break | `ON_CROP_BREAK` only |
| `SILK_TOUCH_SPAWNER` | No params. Vanilla Java never drops a spawner block regardless of tool — this gives the player a placeable spawner item preserving whichever mob it was set to spawn, letting them pick it up like Bedrock Edition's Silk Touch does. Pair with `charges: 1` for a one-time-use enchant | `ON_SPAWNER_BREAK` only |
| `APPLY_ENCHANT` | `enchant` — the id of another enchant defined in `enchantments.yml`; `level` (default `1`, flat) — the level to apply; `respect-conflicts` (default `true`) — no-op instead of applying if the item already carries an enchant that conflicts with the target one. Also no-ops if the target enchant's own `permission`/`required-level` gate isn't met, if the item type can't hold it, or if it's already at or above the target level. Lets an enchant grant *another* enchant onto the item it's on — e.g. an item that upgrades itself when used | `ON_INTERACT`, `ON_CONSUME`, `ON_HIT`, `ON_KILL` |

**"per-level" vs "flat"** — see [Math Formulas](Math-Formulas) for exactly what a bare number
means for each: per-level fields scale linearly by default (`power: 0.5` means "0.5 × level"),
flat fields stay exactly as written regardless of level, unless you supply a formula string that
references `level` yourself.

A config key an action doesn't recognize (e.g. `radius` on `EXP_BOOST`) is simply ignored — never
a crash — but the server log points it out at startup so a typo doesn't go unnoticed silently.

## Requiring an enchant in a datapack advancement

`GRANT_ADVANCEMENT` is the bridge for gating your own datapack's advancements behind actually
receiving one of RetaEnchants's custom books — nothing RetaEnchants-specific needed on the datapack
side, just a normal advancement with a criterion that's never satisfied by anything in vanilla:

```json
// data/mypack/advancement/got_seal_of_hafguf.json
{
  "criteria": {
    "got_it": {
      "trigger": "minecraft:impossible"
    }
  },
  "display": {
    "title": { "text": "Sealed Fate" },
    "description": { "text": "Obtain the Seal of Hafguf" },
    "icon": { "id": "minecraft:totem_of_undying" }
  }
}
```

Then complete that criterion from the enchant's own effects, on whichever trigger actually means
"the player just got this" — `ON_FISHING_ACQUIRE` for a fishing-only enchant, for example:

```yaml
seal_of_hafguf:
  # ...
  effects:
    - trigger: ON_FISHING_ACQUIRE
      action: GRANT_ADVANCEMENT
      advancement: mypack:got_seal_of_hafguf
      criterion: got_it
```

`criterion` here matches the criteria key from the advancement JSON (`got_it` above) — leave it
off entirely and RetaEnchants awards every remaining criterion at once instead, which is simpler for
a single-criterion advancement like this one. If the enchant is also obtainable other ways
(`/retaenchants give`, an anvil transfer, a villager trade, a mob drop...) and you want *any* of
those to count too, there's no single "received this enchant, however it happened" trigger yet —
attach the same `GRANT_ADVANCEMENT` effect to each acquisition-specific trigger you care about.

## Next

- [Defining Enchantments](Defining-Enchantments) — how effects sit inside a full enchant definition
- [Math Formulas](Math-Formulas) — the formula syntax referenced throughout this page
