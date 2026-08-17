# PlaceholderAPI

If [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed,
Enchantia registers itself automatically — nothing to configure.

| Placeholder | Meaning |
|---|---|
| `%enchantia_level_<id>%` | Level of `<id>` on the player's main-hand item (`0` if absent) |
| `%enchantia_has_<id>%` | `true`/`false` for the same |
| `%enchantia_mainhand%` | e.g. `"Vampiric Edge II, Ignition I"`, or `"None"` |
| `%enchantia_total%` | Count of distinct Enchantia enchants currently equipped (held + worn) |

`<id>` is the enchant's id from `enchantments.yml` (e.g. `vampiric_edge`, not its display name).

## Not related: description placeholders

Don't confuse these with the `{level}`, `{durability}`, etc. placeholders usable **inside a
`description` field** in `enchantments.yml` — those are a separate, Enchantia-internal mechanism
for keeping lore text in sync with config values, and have nothing to do with PlaceholderAPI or
external plugins. See [Defining Enchantments](Defining-Enchantments#description-placeholders)
for those.
