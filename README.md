# CustomRecipes

CustomRecipes is a Spigot/Paper/Purpur plugin that lets server owners define fully
custom crafting, smelting, brewing, smithing, and other "workstation" recipes
through simple YAML files, without writing a single line of code. Recipes can
consume or produce items from popular custom-item plugins (MythicMobs,
ItemsAdder, Oraxen, Nexo, MMOItems, ExecutableItems, HavenBags), enforce
world/biome/time/weather/advancement conditions, run commands on craft, apply
cooldowns, and be managed entirely in-game through a GUI.

> **About this repository.** This repo is a fork of
> [mehboss/CustomRecipes](https://github.com/mehboss/CustomRecipes), the
> original CustomRecipes project created and maintained by **mehboss**
> (with contributions from **Valorless**). It is kept here by
> [SyntaxStudiosRE](https://github.com/SyntaxStudiosRE) as the build source used
> for our own Purpur-based Minecraft server. All credit for the plugin's design
> and implementation belongs to the upstream authors — please refer to the
> [original repository](https://github.com/mehboss/CustomRecipes) and its
> [wiki](https://github.com/mehboss/CustomRecipes/wiki) for the canonical
> documentation, releases, and support channels.

## Features

Based on what is actually implemented in `src/`:

- **Recipe types for every vanilla workstation** — shaped and shapeless
  crafting, furnace, blast furnace, smoker, campfire, stonecutter, brewing
  stand, anvil, grindstone, smithing table (transform/trim), and the 1.21+
  Crafter block.
- **Custom items as ingredients or results.** Recipes can reference items from
  other plugins with a `namespace:id` key instead of a vanilla `Material`,
  resolved at runtime when the plugin is installed:
  - `MythicMobs` (items API, requires MC 1.16+)
  - `ItemsAdder`
  - `Oraxen`
  - `Nexo`
  - `MMOItems`
  - `ExecutableItems`
  - `HavenBags`
- **Recipe conditions** — restrict a recipe by world (allow/deny), biome
  (allow/deny), in-game time ranges, weather, player advancements, and moon
  phase (`me.mehboss.utils.libs.RecipeConditions`).
- **Recipe blacklisting / overrides** — disable specific vanilla recipes
  server-wide, disable all vanilla recipes, require a permission to craft a
  given vanilla or custom recipe, and per-world recipe disabling
  (`blacklisted.yml`).
- **Per-recipe cooldowns** per player, persisted across restarts
  (`cooldowns.yml`).
- **Commands, leftover items, run-on-craft console commands, potion effects,
  and custom NBT tags** as part of a recipe's result.
- **In-game recipe GUI** to create, edit, and delete recipes without touching
  YAML (`/crecipe gui`), plus a dedicated **NBT item editor**
  (`/crecipe edititem`) and a **recipe booklet** GUI (`/crecipe book` /
  `/recipes`).
- **Auto-discovery** of custom recipes in the vanilla recipe book on join.
- **PlaceholderAPI** expansion, **AdvancedEnchantments** / **EcoEnchants**
  awareness, and cross-version compatibility helpers (reflection-based) that
  span Minecraft 1.8 through the current 1.21.x line, including the
  pre/post-1.20.5 item name API split.
- **Folia support** (declared in `plugin.yml`), an update checker against the
  plugin's SpigotMC resource page, and bStats metrics.

## Requirements

- A Spigot/Paper/Purpur (or Folia) server. Built against `spigot-api`, so any
  compatible fork should work.
- Minecraft **1.8 or newer** — legacy code paths exist for pre-1.9 anvils
  (`AnvilManager_1_8`), and version gates throughout the codebase progressively
  enable features for 1.9, 1.12, 1.13, 1.14, 1.15, 1.16, 1.20.5, 1.21, 1.21.4,
  and 1.21.6.
- A JDK matching whatever Minecraft version your server runs.

### Optional soft-dependencies

None of these are required to run the plugin — CustomRecipes detects them at
runtime and enables the related integration only if they're installed:

| Plugin | Used for |
|---|---|
| MythicMobs | Custom items as recipe ingredients/results |
| ItemsAdder | Custom items as recipe ingredients/results |
| Oraxen | Custom items as recipe ingredients/results |
| Nexo | Custom items as recipe ingredients/results |
| MMOItems | Custom items as recipe ingredients/results |
| ExecutableItems | Custom items as recipe ingredients/results |
| HavenBags | Custom items as recipe ingredients/results (bundled example recipe) |
| PlaceholderAPI | Recipe-related placeholders |
| AdvancedEnchantments / EcoEnchants | Enchantment awareness in item builders |

`plugin.yml` also lists `Eco`, `MythicCrucible`, `LoneLibs`, `ProtocolLib`,
`SCore`, and `MythicLib` as soft-dependencies — these are transitive
dependencies of the plugins above (e.g. `SCore` backs the ExecutableItems API,
`MythicLib` backs MMOItems) rather than integrations CustomRecipes talks to
directly.

## Installation

1. Build the plugin (see [Building](#building)) or obtain a build of
   `CustomRecipes-<version>.jar`.
2. Drop the jar into your server's `plugins/` folder.
3. Start the server once to generate the default configuration files.
4. Edit the generated files under `plugins/CustomRecipes/` to add your own
   recipes and items, then run `/crecipe reload` (or restart) to apply
   changes.

## Configuration

On first run the plugin generates the following under
`plugins/CustomRecipes/`:

| File | Purpose |
|---|---|
| `config.yml` | Global settings — debug flags, update checker, command messages. |
| `blacklisted.yml` | Blacklist/override vanilla recipes, gate craftable recipes behind permissions, per-world disabling. |
| `cooldowns.yml` | Internally managed — stores each player's remaining recipe cooldowns across restarts. Do not edit by hand. |
| `recipes/*.yml` | One file per custom recipe. Ships with four examples: `CursedPick.yml` (crafting), `CursedSword.yml` (shapeless crafting), `WheatSand.yml` (furnace), `HavenBag.yml` (crafting, requires HavenBags). |
| `items/*.yml` | Standalone custom item definitions, not tied to a recipe. Ships with one example: `LuckyPickaxe.yml`. |

Each recipe file supports fields such as `Enabled`, `Shapeless`, `Group`,
`Cooldown`, `Placeable`, `Exact-Choice`, `Custom-Tagged`, `Identifier`,
`Converter` (recipe/workstation type), `Permission`, `Auto-Discover-Recipe`,
`Book-Category`, a `Result` block (item, name, lore, enchantments, item flags,
attributes, custom NBT tags), `Effects`, `Commands`, the `ItemCrafting`
shape + `Ingredients` map, `ItemsLeftover`, ingredient-matching `Flags`, and an
optional `Conditions_All` / `Conditions_Any` block. A minimal furnace recipe
looks like this (`resources/recipes/WheatSand.yml`):

```yaml
WheatSand:
  Enabled: true
  Exact-Choice: true
  Auto-Discover-Recipe: true
  Identifier: WHEATSAND
  Converter: FURNACE
  Book-Category: 'MISC'
  Cook-Time: 20 # in ticks, 20 ticks per second
  Experience: 1
  Result:
    Item: SAND
    Amount: 1
  ItemCrafting:
  - WXX
  - XXX
  - XXX
  Ingredients:
    W:
      Material: WHEAT_SEEDS
      Amount: 1
  Disabled-Worlds: []
```

To reference a custom item from a supported plugin instead of a vanilla
`Material`, use a `namespace:id` key, e.g. `mythicmobs:MyCustomSword` or
`itemsadder:my_pack:my_item`.

Full field-by-field documentation lives on the
[upstream wiki](https://github.com/mehboss/CustomRecipes/wiki).

## Commands

All subcommands live under `/crecipe` (aliases: `crecipes`, `customrecipe`,
`customrecipes`, `customr`, `cr`):

| Command | Description |
|---|---|
| `/crecipe` | Shows plugin info. |
| `/crecipe help` | Displays the help page. |
| `/crecipe list` | Lists all registered recipes. |
| `/crecipe items` | Lists all registered standalone custom items. |
| `/crecipe give <player> <recipe/item> [amount]` | Gives a player a custom recipe result or item. |
| `/crecipe gui` | Opens the in-game recipe creation/editing menu. |
| `/crecipe book` | Opens the custom recipe booklet. |
| `/crecipe create <type> <id> [permission]` | Creates a new recipe of the given type. |
| `/crecipe show <id>` | Shows a recipe's details. |
| `/crecipe remove <id>` | Removes a recipe. |
| `/crecipe edititem` | Opens the NBT item editor. |
| `/crecipe reload` | Reloads configs and re-registers all recipes. |
| `/crecipe debug` | Toggles crafting debug output. |
| `/crecipe crafterdebug` | Toggles debug output for the Crafter block (1.21+). |

Two extra top-level commands are also registered:

- `/recipes` (alias `/recipe`) — shortcut to the recipe booklet, enabled while
  `Recipes-Alias: true` in `config.yml`.
- `/edititem` (aliases `ei`, `edit`) — shortcut to the NBT item editor.

## Permissions

`plugin.yml` declares:

| Permission | Default | Description |
|---|---|---|
| `crecipe.*` | op | Grants every command below. |
| `crecipe.recipes` | op | Allows the recipe command. |
| `crecipe.gui` | op | Allows the gui command. |
| `crecipe.help` | op | Allows the help command. |
| `crecipe.book` | op | Allows the book command. |

In addition, every `/crecipe <subcommand>` is gated at runtime behind
`crecipe.<subcommand>` (e.g. `crecipe.list`, `crecipe.give`, `crecipe.reload`),
and each individual recipe can define its own crafting permission via that
recipe's `Permission:` field (for example `crecipe.recipe.cursedpick`) or a
vanilla-recipe permission in `blacklisted.yml` (e.g. `crecipe.soup`).

## Building

The project is a standard Maven build (Java 8 source/target, sources under
`src/`, resources under `resources/`):

```bash
mvn clean package
```

The `maven-shade-plugin` produces a minimized, relocated jar at
`target/CustomRecipes-<version>.jar` (NBT-API and XSeries are relocated to
avoid classpath conflicts with other plugins).

## License

Licensed under the [Mozilla Public License 2.0](LICENSE), inherited from the
upstream project.
