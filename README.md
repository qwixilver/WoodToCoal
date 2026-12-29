# Wood to Coal — Starbound Mod

A lightweight Starbound crafting and quality-of-life mod that lets you turn renewable Wooden Logs into Coal at existing furnaces. No custom items, stations, scripts, or dependencies.

## Recipe

| Input | Output |
| --- | --- |
| 3 Wooden Logs | 1 Coal |

The recipe is registered in the standard `craftingfurnace` group and unlocked by default through a player configuration patch. It is intended for Primitive, Industrial, and Atomic Furnaces, including village furnaces that use the same crafting group. Check the Ingredients or All tab.

## Install

1. Download the ZIP from [Releases](https://github.com/qwixilver/WoodToCoal/releases).
2. Extract the `WoodToCoal` folder into your Starbound `mods` directory.
3. Restart Starbound and open a compatible furnace.

For Steam users on Windows, the default location is `C:\Program Files (x86)\Steam\steamapps\common\Starbound\mods\`.

Install only one copy of the mod (manual or Workshop).

## Source

- `recipes/crafting/furnace/coalfromwood.recipe`: 3:1 recipe using vanilla item IDs `logblock` and `coalore`.
- `player.config.patch`: adds the coal blueprint to default tier-one blueprints.
- `_metadata`: mod information.

The first commit preserves the original July 2026 mod files. The recipe and JSON patch are statically validated; furnace variants and mod-pack compatibility have not been independently play-tested.

## Steam Workshop

[Wood to Coal on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3866115054)
