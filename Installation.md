# Installation

## Requirements

| | |
|---|---|
| Server software | Paper (or a Paper fork) **1.21.11** |
| Java | 21 |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Optional — auto-detected if present, nothing to configure |

## Steps

1. Drop `Enchantia-<version>-all.jar` (from `build/libs/`) into your server's `plugins/` folder.
2. Start the server once. This generates three files under `plugins/Enchantia/`:
   - `config.yml` — general plugin settings
   - `enchantments.yml` — enchant definitions (what an enchant *is*)
   - `acquisition.yml` — acquisition rules (how a player *gets* one)
3. Edit `enchantments.yml` and `acquisition.yml` to taste, then either restart the server or
   run `/enchantia reload` to pick most changes up live — see [Commands](Commands) for exactly
   what reload can and can't change without a restart.

## Building from source

```
./gradlew build
```

The finished jar is `build/libs/Enchantia-<version>-all.jar`.

To spin up a local Paper test server with the plugin already installed:

```
./gradlew runServer
```

## Next

- [Quick Start](Quick-Start) — a few commands to try immediately
- [Defining Enchantments](Defining-Enchantments) — the full `enchantments.yml` reference
