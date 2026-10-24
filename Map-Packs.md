# Map packs

A map pack is one `.zip` file holding a whole map, with its blocks, zones, machines, and datapack.

Packs live in `hellstorm/maps/` in the game folder. On a server that's the server folder. In single player it's the folder that holds `saves/` and `mods/`. To install a pack, copy it there. `/hs map packs` lists them. Pack names are 1 to 32 characters of lowercase letters, digits, `_`, and `-`, and files with other names aren't listed.

## Export a map

```
/hs map export <name> [force]
```

This writes the map in your dimension to `hellstorm/maps/<name>.zip`, replacing any file with that name. `force` exports even with validation errors.

| Zone Wand selection | Area saved |
|---|---|
| Yes | The smallest box holding the whole selection. |
| No | Every room box, machine, spawn marker, window, and door block, plus a 6-block margin for walls and floors (`export.margin`, 0 to 64). |

The export fails if a game is running, if the map has errors and you didn't add `force`, or if the map is empty and nothing is selected. On success the chat gives the area's size, its corner, and the file.

If the world has a datapack named `datapacks/<name>`, the export includes it. Put the map's [scripts](Scripting), [mob profiles](Mob-Profiles), and other [datapack](Datapacks) content there.

## Import a map

```
/hs map import <name> [<pos>] [replace]
```

| Argument | Meaning |
|---|---|
| `pos` | Where the pack's lowest corner goes. Defaults to where it was exported from. |
| `replace` | Replaces the dimension's existing map. |

The import goes into your dimension, in this order:

1. Writes the pack's datapack to `datapacks/<name>`, replacing any folder there.
2. Places the blocks. The chunks don't need to be loaded.
3. Makes the pack's map the dimension's map, moved to the new corner.
4. Switches to [play mode](Getting-Started#edit-mode-and-play-mode).
5. Runs `/reload` if it installed a datapack.
6. Validates the map and says whether it's playable.

The import fails if a game is running, if the dimension already has a map and you didn't add `replace` (one spawn marker or machine counts), or if the file isn't a usable pack.

`replace` takes the old map's machines, spawn markers and window barricades out of the world first, then swaps the zones and machine list. Terrain and door blocks stay. A machine that isn't part of the game's map sells nothing. `/hs undo` can't undo an import.

## What a pack contains

| Entry | What it holds |
|---|---|
| `map.json` | The format version, the name, the export corner, the size, and the map's rooms, doors, windows, machine positions, and spawn markers, relative to the corner. |
| `structure/<x>_<y>_<z>.nbt` | The blocks, in pieces up to 48 blocks on a side. |
| `datapack/...` | The world's `datapacks/<name>` folder, if there is one. |

Machines keep their settings, which live in their blocks. Entities aren't saved, so item frames, armor stands, paintings, and mobs are left behind. The pack format is 1, and other formats are refused.

## Packs from other people

Hellstorm refuses a pack that breaks any of these rules:

- It holds only `map.json`, structure pieces, and datapack files.
- Datapack paths use only letters, digits, `_`, `.`, `-`, and `/`, and never `..`.
- It has at most 20,000 entries and unpacks to at most 512 MB.
- Every structure piece fits inside the map's size.
- No piece or manifest is damaged.

A pack's datapack can hold Lua scripts, which run in a sandbox. Their commands can still change the world. See [Scripting](Scripting).
