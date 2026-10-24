# Commands

Every Hellstorm command starts with `/hs`. `/hsz` is short for `/hs zones`: `/hsz add room hall` is `/hs zones add room hall`.

## Who may run them

"Op" means permission level 2, the level `/gamemode` needs.

| Command | Who may run it |
| --- | --- |
| `/hs game join`, `/hs game leave`, `/hs game status` | Everyone |
| `/hs game start` | Ops, and players in the game |
| Every other `/hs` command | Ops |

Commands marked "Player" use your Zone Wand selection, the block you look at, or your inventory, so a player must run them. The rest also run from the console, a command block, or a datapack function, and act on the level that runs them.

When a command fails, chat shows a red title such as "Unable to add room", then one `ERROR:` line per problem. `/hs map validate` adds yellow `WARNING:` lines after the errors.

Room, door, and window names are 1 to 32 characters of `a-z`, `0-9`, and `_`. Pack names also allow `-`. Integers are 0 or more unless a row says otherwise.

## `/hs game`

One game runs per level, on that level's map. See [Gameplay](Gameplay).

| Command | Player | What it does |
| --- | --- | --- |
| `/hs game join` | Yes | Joins the game in your level, and opens a lobby if there is none. The map must be valid and in play mode. If the game has started, you spectate until the next round. |
| `/hs game leave` | Yes | Leaves the game and gives back your inventory. The game ends when its last player leaves. |
| `/hs game start` | No | Checks the map again and starts the countdown in a game rebuilt from the map as it is now, so changes made while the lobby was open count. A map with errors is refused and the lobby stays open. |
| `/hs game stop` | No | Ends the game and gives every player their inventory back. |
| `/hs game status` | No | Shows the phase as a sentence (such as "Round 3: 12 zombies still to spawn, 4 alive"), and each player's points, kills and headshots, and whether they're alive, down, spectating, or waiting for the start. |

## `/hs zones`

These build the map's rooms, doors, and windows. An add, cut, or merge that uses the Zone Wand selection clears it on success. See [Building Rooms](Building-Rooms), [Doors and Debris](Doors-and-Debris), and [Windows and Spawns](Windows-and-Spawns).

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones add room <room> [<start>]` | Yes | Adds the selection to the room, creating it if new. `start` (default `false`) applies only to a new room. |
| `/hs zones add door <door> [<cost>]` | Yes | Adds the selection's non-air blocks to the door, creating it if new. `cost` applies only to a new door, default `doors.default_cost`. A door holds at most 256 blocks. |
| `/hs zones add window <window> [<boards>]` | Yes | Makes the filled hole in the selection a window with `boards` boards, 0 to 6, default 6. An existing window moves and keeps its boards. |
| `/hs zones set window <window> boards <0-6>` | Yes | Changes a window's boards and puts them on. |
| `/hs zones cut` | Yes | Takes the selection out of every room and door it touches. |
| `/hs zones cut room <room>` | Yes | Takes the selection out of one room. A room cut to nothing is removed. |
| `/hs zones cut door <door>` | Yes | Takes the selection out of one door. A door with no blocks left is removed. |
| `/hs zones merge` | Yes | Merges the rooms the selection touches into the biggest, and the doors into the one with the most blocks. |
| `/hs zones merge <from> <into>` | No | Merges room or door `from` into `into`. Both must be the same kind. |
| `/hs zones remove room <room>` | No | Removes the room. |
| `/hs zones remove door <door>` | No | Removes the door. Its blocks stay in the world. |
| `/hs zones remove window <window>` | No | Removes the window and clears its opening. |
| `/hs zones set room <room> start <true\|false>` | No | Makes the room a start room, or not. |
| `/hs zones set door <door> cost <points>` | No | Sets the door's cost. |
| `/hs zones set door <door> power <true\|false>` | No | Sets whether the door needs power. |
| `/hs zones set door <door> style <door\|debris>` | No | Sets how the door opens. |
| `/hs zones list` | No | Lists the map's rooms, doors, and windows. |
| `/hs zones detect <room>` | Yes | Previews the closed, unmapped space you stand in as part of the room, up to `tools.detect_max_volume` blocks. |
| `/hs zones confirm` | Yes | Adds the previewed space to its room. |
| `/hs zones desel` | Yes | Clears your Zone Wand selection. |
| `/hs zones cancel` | Yes | Clears your selection and any preview. |

A merged room is a start room if either room was. A merged door keeps the cost, power setting, and style of `into`.

## `/hs undo` and `/hs redo`

| Command | What it does |
| --- | --- |
| `/hs undo` | Undoes the level's last `/hs zones` edit. |
| `/hs redo` | Redoes the last undone edit. |

## `/hs map`

See [Validating Maps](Validating-Maps) and [Map Packs](Map-Packs).

| Command | What it does |
| --- | --- |
| `/hs map validate` | Lists the map's errors and warnings. A player who runs it sees them marked in the world while holding a map tool. |
| `/hs map paths` | Lists which rooms connect, and where a walker crosses. Also lists connections only a closed door makes. |
| `/hs map export <name> [force]` | Saves the map as `hellstorm/maps/<name>.zip`. `force` exports even with errors. |
| `/hs map import <name> [<pos>] [replace]` | Places the pack in this world. `pos` sets its corner and defaults to where it was exported from. Add `replace` if the world already has a map: it takes the old map's machines, markers and barricades out first. |
| `/hs map packs` | Lists the packs in `hellstorm/maps/`. |
| `/hs map mode [edit\|play]` | Shows or sets the map's mode. Games can't start in edit mode. |

Export, import, and mode switches refuse while a game runs.

## Machine commands

These change the machine you look at, within 8 blocks, so a player must run them. In creative mode you can use the machine's [settings screen](Configuration#machine-settings) instead.

### `/hs wallbuy`

Works on a Wall-Buy or a Vending Machine. See [Wall-Buys](Wall-Buys) and [Perk Machines](Perk-Machines).

| Command | What it does |
| --- | --- |
| `/hs wallbuy set <cost> held` | Sells the item in your main hand. |
| `/hs wallbuy set <cost> gun <gun>` | Sells a TacZ gun. |
| `/hs wallbuy ammo <cost> [<upgradedCost>]` | Sets the refill cost, and optionally the refill cost for an upgraded gun. |
| `/hs wallbuy repurchase <mode>` | Sets what buying again does: `refill_ammo`, `top_up`, `duplicate`, or `deny`. |
| `/hs wallbuy power <true\|false>` | Sets whether it needs power. |
| `/hs wallbuy describe` | Shows its settings. |

`set` resets the repurchase mode to `refill_ammo` for a TacZ gun, `top_up` for an item that stacks, and `deny` for anything else.

### `/hs box`

Works on a Mystery Crate location. See [Mystery Crate](Mystery-Crate).

| Command | What it does |
| --- | --- |
| `/hs box pool <pool>` | Sets the pool the crate rolls from. |
| `/hs box cost <points\|default>` | Sets the crate's cost. `default` uses `box.cost`. |
| `/hs box describe` | Shows its settings. |

### `/hs upgrader`

Works on Dante's Toil. See [Upgrader](Upgrader).

| Command | What it does |
| --- | --- |
| `/hs upgrader cost <points\|default>` | Sets the machine's cost. `default` uses `pap.default_cost`. |

### `/hs trap`

Works on a Trap Controller. `default` uses the `[traps]` server setting. See [Power and Traps](Power-and-Traps).

| Command | What it does |
| --- | --- |
| `/hs trap name <name\|default>` | Sets the name, up to 32 characters, spaces allowed. `default` is "Trap". |
| `/hs trap cost <points\|default>` | Sets the cost. |
| `/hs trap active <ticks\|default>` | Sets how long the signal stays on, 1 or more. |
| `/hs trap cooldown <ticks\|default>` | Sets the cooldown. |
| `/hs trap power <true\|false>` | Sets whether it needs power. |
| `/hs trap signal <strength>` | Sets the redstone signal strength, 1 to 15. |
| `/hs trap describe` | Shows its settings. |

### `/hs power`

| Command | What it does |
| --- | --- |
| `/hs power cost <points>` | Sets what the Power Switch costs. 0 is free. |

## Other commands

| Command | Player | What it does |
| --- | --- | --- |
| `/hs scripts reload` | No | Rebuilds the scripts of the game in this level and lists load errors. Needs an open game. Run `/reload` first to pick up changed files. See [Scripting](Scripting). |
| `/hs scripts check` | No | Counts the loaded scripts and event defs. With a game open, also loads them with commands off and lists errors. |
| `/hs mobtest <profile>` | Yes | Spawns a mob from the profile where you look, with you as its target, and reports how well the game can drive it. See [Mob Profiles](Mob-Profiles#test-a-profile-with-hs-mobtest). |
| `/hs give <gun>` | Yes | Gives you a TacZ gun with a full magazine and 8 magazines of reserve. |

## `/hs debug`

Debug rules are saved with the world. Cheats apply per player and clear on restart. See [Configuration](Configuration#debug-rules).

| Command | Player | What it does |
| --- | --- | --- |
| `/hs debug [<rule>]` | No | Shows every rule, or one rule. |
| `/hs debug <rule> <true\|false>` | No | Sets `show_errors`, `show_paths`, or `no_zombies`. |
| `/hs debug infinite_money <true\|false> [<players>]` | Without `players` | Purchases cost those players nothing. `players` defaults to you. |
| `/hs debug god <true\|false> [<players>]` | Without `players` | Those players take no damage. |
