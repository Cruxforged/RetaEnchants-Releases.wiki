# Particle Animations

`particles.yml` defines reusable, multi-tick particle animations, each with an id — referenced
from any enchant's `effects` via the `PARTICLE_ANIMATION` action instead of inlining shape/timing
fields on every single effect rule that wants one. Define an animation once, use it from as many
enchants as you like, and tweak how it looks in one place.

```yaml
# particles.yml
animations:

  growing_circle:
    type: ring
    particle: END_ROD
    radius: 2.0
    points: 30
    duration-ticks: 40
```

```yaml
# enchantments.yml
lucky_catch:
  # ...
  effects:
    - trigger: ON_FISHING_ACQUIRE
      action: PARTICLE_ANIMATION
      animation: growing_circle
```

The `PARTICLE_ANIMATION` action's only field is `animation` — the id of the animation to play,
looked up in `particles.yml`. Works on any trigger, same as `PARTICLE`/`PLAY_SOUND`. Always
centered on the player (not the trigger's target/impact location), so it reads as "something
happened to you" regardless of what triggered it.

## Animation types

| Field | Meaning | Default | Used by |
|---|---|---|---|
| `type` | Which shape/motion to play: `ring`, `burst`, or `spiral` | `ring` | all |
| `particle` | A [Particle](https://jd.papermc.io/paper/1.21/org/bukkit/Particle.html) enum name | `END_ROD` | all |
| `radius` | How far out the shape reaches (`ring`/`burst`), or the fixed radius of the column (`spiral`), in blocks | `2.0` | all |
| `points` | How many particles make up the shape per frame | `30` | all |
| `duration-ticks` | Total animation length, 20 ticks = 1 second | `40` | all |
| `height` | How high the column rises over the animation, in blocks | `2.0` | `spiral` only |
| `rotations` | Full 360° turns completed over the animation's whole duration | `2.0` | `spiral` only |

### `ring`

A ring of particles traced around the player, radius growing from `0` to `radius` and back down
to `0` over `duration-ticks` — one continuous `sin` curve across the whole animation, so it grows
then shrinks smoothly with no separate phases to configure. One frame is drawn every tick.

### `burst`

`points` particles fly outward from the player in every direction at once — spread evenly over a
full sphere, not just flat on the ground — from `0` out to `radius`, easing out (fast at first,
slowing near the end) for a punchy explosion feel. One-way only: unlike `ring`, it doesn't shrink
back, it just ends once `duration-ticks` is up.

```yaml
burst:
  type: burst
  particle: FLAME
  radius: 2.5
  points: 40
  duration-ticks: 20
```

### `spiral`

A ring of particles at a fixed `radius` that rotates while rising from the ground up to `height`
over `duration-ticks`, completing `rotations` full turns along the way — a twisting column
climbing past the player.

```yaml
rising_spiral:
  type: spiral
  particle: WITCH
  radius: 0.8
  points: 12
  height: 2.5
  rotations: 3
  duration-ticks: 40
```

An animation referencing an unknown `type` or an invalid `particle` is skipped entirely at
startup with a warning, same as any other malformed value in this plugin. An enchant's
`PARTICLE_ANIMATION` action referencing an animation id that isn't in `particles.yml` also warns
at startup (once, not on every trigger fire) and just no-ops at runtime.

## Next

- [Triggers & Actions](Triggers-and-Actions) — where `PARTICLE_ANIMATION` sits among every other action
- [Defining Enchantments](Defining-Enchantments) — how effects sit inside a full enchant definition
