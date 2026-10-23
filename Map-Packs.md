# Map packs

A map pack is one file that holds a whole map: its blocks, its rooms, doors, windows, and machines, and the datapack that goes with it. You export a map to a pack, share the file, and import it into another world. This page covers the commands, what a pack contains, and where the files go.

All the commands on this page need operator permission.

## Where packs are kept

Packs are `.zip` files in the `hellstorm/maps/` folder of the game folder. On a dedicated server, that is the server's folder. In single player, it is the folder Minecraft runs from, the one that holds `saves/` and `mods/`. A pack named `crypt` is the file `hellstorm/maps/crypt.zip`.

To install a pack someone sent you, copy the `.zip` file into that folder. To list the packs there, run:

```
/hs map packs
```

A pack's name is 1 to 32 characters: lowercase letters, digits, `_`, and `-`. Files in the folder with other names don't appear in the list.

## Export a map

```
/hs map export <name> [force]
```

| Argument | Meaning |
|---|---|
| `name` | The pack's name. The file is `hellstorm/maps/<name>.zip`. An existing file with that name is replaced. |
| `force` | Export even if the map has validation errors. |

The command exports the map in your current dimension. What it saves depends on your Zone Wand selection:

| Selection | Area saved |
|---|---|
| You have a selection | The smallest box that holds the whole selection. The selection stays in place afterwards. |
| No selection | Every room box, machine, spawn marker, window, and door block, plus 6 blocks around them for walls, floors, and spawn areas. The margin is `export.margin` in the [server config](Configuration), from 0 to 64. |

The export fails in these cases:

- A game is running on the map. Run `/hs game stop` first.
- The map has validation errors and you didn't add `force`. The chat lists each error. See [Validating Maps](Validating-Maps).
- The map is empty and nothing is selected.

On success, the chat gives the size of the area, its corner, and the file it wrote.

### Include a datapack

If the world has a datapack folder with the same name as the pack, `datapacks/<name>` in the world's folder, the export puts it in the pack. Use this for the map's [scripts](Scripting), [mob profiles](Mob-Profiles), and other [datapack](Datapacks) content. A datapack with any other name is left out.

## Import a map

```
/hs map import <name>
/hs map import <name> replace
/hs map import <name> <pos>
/hs map import <name> <pos> replace
```

| Argument | Meaning |
|---|---|
| `name` | The pack to import, from `hellstorm/maps/`. Press Tab to pick from the packs there. |
| `pos` | Where the pack's lowest corner goes. Without it, the pack goes back where it was exported from. Relative coordinates such as `~ ~ ~` work. |
| `replace` | Replace the map this dimension already has. |

The import goes into your current dimension. It does these things in order:

1. If the pack has a datapack, it writes the datapack to `datapacks/<name>` in the world's folder, replacing any folder with that name.
2. It places the pack's blocks, with its corner at `pos`. The chunks there don't need to be loaded.
3. It makes the pack's map the dimension's map, moved to the new corner.
4. It switches the map to play mode.
5. If it installed a datapack, it runs `/reload`.
6. It validates the map and says whether it is playable. Run `/hs map validate` for the details.

The import fails in these cases:

- A game is running on the map. Run `/hs game stop` first.
- The dimension already has a map and you didn't add `replace`. A single spawn marker or machine counts as a map.
- The file is missing or isn't a usable pack. The chat gives the reason.

`replace` replaces the map's rooms, doors, windows, and machine list. It doesn't clear the old map's blocks from the world. Import into empty space, or clear the old blocks first.

`/hs undo` doesn't undo an import.

## What a pack contains

A pack is a zip file with these entries:

| Entry | What it holds |
|---|---|
| `map.json` | The pack's format, its name, the corner it was exported from, its size, and the map: rooms, start rooms, doors with their costs and settings, windows with their board counts, and the positions of machines and spawn markers. Positions are relative to the corner. |
| `structure/<x>_<y>_<z>.nbt` | The blocks, in pieces of up to 48 by 48 by 48 blocks, numbered from the corner. |
| `datapack/...` | The files of the world's `datapacks/<name>` folder, when there is one. |

Machines keep their settings, because each machine stores its settings in its own block. A wall-buy comes back with its gun, price, and facing.

Entities are not saved. Item frames, armor stands, paintings, and mobs don't come along.

The current pack format is 1. A pack in any other format is refused.

## Packs from other people

Hellstorm checks a pack as it reads it, and refuses one that breaks any of these rules:

- The pack holds only `map.json`, structure pieces, and datapack files.
- A datapack path uses only letters, digits, `_`, `.`, `-`, and `/`, and never `..`.
- The pack has at most 20,000 entries and unpacks to at most 512 MB.
- Every structure piece lies inside the map's size.
- No piece and no manifest is damaged.

A pack's datapack can hold Lua scripts. Scripts run in Hellstorm's sandbox. See [Scripting](Scripting).

## Switch between edit mode and play mode

```
/hs map mode
/hs map mode edit
/hs map mode play
```

| Command | What it does |
|---|---|
| `/hs map mode` | Shows the map's mode. |
| `/hs map mode edit` | No game can start on the map. |
| `/hs map mode play` | Games can start. |

The mode only controls whether a game can start. You can edit a map in either mode. A new world starts in play mode, and importing a pack switches to play mode. You can't switch while a game runs on the map.

Spawn markers show between games in both modes and hide while a game runs. Switching the mode also shows any markers that an older world or a crash left hidden. See [Getting Started](Getting-Started#edit-mode-and-play-mode).
