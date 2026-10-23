# Commands

Every Hellstorm command starts with `/hs`. This page lists every command, its arguments, and who may run it.

## Who may run them

"Op" means permission level 2, the level that `/gamemode` and datapack functions need. Each branch of `/hs` checks the permission on its own, so players who aren't ops can still use the game commands.

| Command | Who may run it |
| --- | --- |
| `/hs game join`, `/hs game leave`, `/hs game status` | Everyone |
| `/hs game start` | Ops, and players who are in the game |
| `/hs game stop` | Ops |
| Every other `/hs` command | Ops |

A command marked "Player" in the tables below must be run by a player, because it uses your Zone Wand selection, the block you look at, or your inventory. The others also run from the server console, from a command block, or from a datapack function. They act on the level that runs them.

## How errors look

When a command fails, chat shows one message. The first line is a title in red and underlined, such as "Unable to add room". Under it is one line for each problem. Each line starts with `ERROR:` in red, then the message in white, with names, ids, numbers, and positions in gold. Some commands, such as `/hs map validate`, add `WARNING:` lines in yellow after the errors.

```
Unable to add room
ERROR: Select two corners with the Zone Wand first
```

Minecraft's own errors appear the same way. If you run a player command from the console, the title is followed by an `ERROR:` line that says a player is required.

## Argument types

| Type | What you type |
| --- | --- |
| Name | One word. Room, door, and window names are 1 to 32 characters of `a-z`, `0-9`, and `_`. |
| Pack name | One word of 1 to 32 lowercase letters, digits, `_`, or `-`. |
| Integer | A whole number. Each argument lists its limits. |
| Boolean | `true` or `false`. |
| Id | A namespaced id, such as `tacz:ak47` or `hellstorm:default`. |
| Position | A block position, such as `100 64 -20` or `~ ~ ~`. |
| Players | A player name or a selector, such as `@a`. |
| Text | The rest of the line, spaces included. |

## `/hs game`

You play one game per level, on that level's map. Two maps in two dimensions can each run a game at the same time. See [Gameplay](Gameplay).

| Command | Who | Player | What it does |
| --- | --- | --- | --- |
| `/hs game join` | Everyone | Yes | Joins the game in your level, and opens a lobby if there is none. The map must be valid and in play mode. Before the start you keep your own inventory. If the game has started, you spectate until the next round. |
| `/hs game leave` | Everyone | Yes | Leaves the game and gives back your inventory. The game ends when its last player leaves. |
| `/hs game start` | Ops, players in the game | No | Starts the countdown. |
| `/hs game stop` | Ops | No | Ends the game in the level and gives every player their inventory back. |
| `/hs game status` | Everyone | No | Shows the game's phase, and each player's points, kills, and headshots. |

## `/hs zones`

These commands build the map's rooms, doors, and windows. Most of them use the Zone Wand selection. An add, cut, or merge that uses the selection clears it when it succeeds. See [Building Rooms](Building-Rooms), [Doors and Debris](Doors-and-Debris), and [Windows and Spawns](Windows-and-Spawns).

### `/hs zones add`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones add room <room> [<start>]` | Yes | Adds the selection to the room, and makes the room if it is new. |
| `/hs zones add door <door> [<cost>]` | Yes | Adds the selection's blocks to the door, and makes the door if it is new. Air is skipped. A door holds at most 256 blocks. |
| `/hs zones add window <window> [<boards>]` | Yes | Makes the selection a window. Fill the hole with any blocks first, then select it. If the window exists, the opening moves and keeps its boards. |

| Argument | Type | What it is |
| --- | --- | --- |
| `room` | Name | The room. Existing rooms are suggested. |
| `start` | Boolean | Whether a new room is a start room. The default is `false`. An existing room keeps its own value. |
| `door` | Name | The door. Existing doors are suggested. |
| `cost` | Integer, 0 or more | What a new door costs. The default is `doors.default_cost`. An existing door keeps its cost. |
| `window` | Name | The window. Existing windows are suggested. |
| `boards` | Integer, 0 to 6 | How many boards a new window holds. 0 is an open hole that zombies climb through. The default is 6. |

The window's selection must be one box, one block thick, with a room on exactly one side and no room on the other. It can't be larger than `windows.max_width` by `windows.max_height`.

### `/hs zones cut`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones cut` | Yes | Takes the selection out of every room and door it touches. |
| `/hs zones cut room <room>` | Yes | Takes the selection out of one room. A room with nothing left is removed. |
| `/hs zones cut door <door>` | Yes | Takes the selection out of one door. A door with no blocks left is removed. |

### `/hs zones merge`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones merge` | Yes | Merges the rooms the selection touches into the biggest of them, and the doors it touches into the one with the most blocks. |
| `/hs zones merge <from> <into>` | No | Merges the room or door `from` into `into`. Both must be rooms, or both must be doors. |

A merged room is a start room if either room was. A merged door keeps the cost, power setting, and style of `into`.

### `/hs zones remove`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones remove room <room>` | No | Removes the room. |
| `/hs zones remove door <door>` | No | Removes the door. Its blocks stay in the world. |
| `/hs zones remove window <window>` | No | Removes the window and clears its opening. |

### `/hs zones set`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones set room <room> start <start>` | No | Makes the room a start room, or not. `start` is a boolean. |
| `/hs zones set door <door> cost <points>` | No | Sets the door's cost. `points` is an integer, 0 or more. |
| `/hs zones set door <door> power <required>` | No | Sets whether the door needs the power on. `required` is a boolean. |
| `/hs zones set door <door> style <style>` | No | Sets how the door opens. `style` is `door` or `debris`. |

### Other `/hs zones` commands

| Command | Player | What it does |
| --- | --- | --- |
| `/hs zones list` | No | Lists the map's rooms, doors, and windows. |
| `/hs zones detect <room>` | Yes | Fills the closed, unmapped space you stand in and shows it as a preview for the room. The fill stops at `tools.detect_max_volume` blocks. |
| `/hs zones confirm` | Yes | Adds the previewed space to its room. |
| `/hs zones cancel` | Yes | Clears your selection and discards any preview. |

## `/hs undo` and `/hs redo`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs undo` | No | Undoes the level's last map edit made with `/hs zones`. |
| `/hs redo` | No | Redoes the last edit that you undid. |

## `/hs map`

See [Validating Maps](Validating-Maps) and [Map Packs](Map-Packs).

| Command | Player | What it does |
| --- | --- | --- |
| `/hs map validate` | No | Checks the map and lists its errors and warnings. A player who runs it sees the problems marked in the world while they hold a map tool. |
| `/hs map paths` | No | Lists which rooms connect, and the cell a normal-sized zombie crosses through. It also lists connections that only a closed door makes. |
| `/hs map export <name> [force]` | No | Saves the map as `hellstorm/maps/<name>.zip` in the game folder, or the server folder on a server. |
| `/hs map import <name> [<pos>] [replace]` | No | Places the map pack `hellstorm/maps/<name>.zip` in this world. |
| `/hs map packs` | No | Lists the map packs in `hellstorm/maps/`. |
| `/hs map mode` | No | Shows whether the map is in edit mode or play mode. |
| `/hs map mode edit` | No | Puts the map in edit mode. Games can't start. |
| `/hs map mode play` | No | Puts the map in play mode. Games can start, and spawn markers hide while one runs. |

| Argument | Type | What it is |
| --- | --- | --- |
| `name` | Pack name | The map pack's name. `import` suggests the packs in `hellstorm/maps/`. |
| `force` | Literal | Exports the map even if it has errors. Without it, a map with errors isn't exported. |
| `pos` | Position | Where the pack's corner goes. The default is where it was when you exported it. |
| `replace` | Literal | Replaces the world's map. Without it, `import` refuses a world that already has a map. |

Export, import, and mode switches refuse while a game runs in the level. Export saves your Zone Wand selection if you have one. Otherwise it saves the map plus `export.margin` blocks around it. If the world has a datapack folder named `datapacks/<name>`, the pack includes it. Import installs the pack's datapack as `datapacks/<name>`, runs `/reload`, and puts the map in play mode.

## Machine commands

These commands change the machine you look at, within 8 blocks. All of them need a player. In creative mode you can also change a machine from its settings screen. See [Configuration](Configuration#machine-settings).

### `/hs wallbuy`

These commands work on a Wall-Buy or a Vending Machine. See [Wall-Buys](Wall-Buys) and [Perk Machines](Perk-Machines).

| Command | What it does |
| --- | --- |
| `/hs wallbuy set <cost> held` | Sells the item in your main hand for `cost`. |
| `/hs wallbuy set <cost> gun <gun>` | Sells the TacZ gun `gun` for `cost`. |
| `/hs wallbuy ammo <cost> [<upgradedCost>]` | Sets the ammo refill cost, and optionally the refill cost for an upgraded gun. |
| `/hs wallbuy repurchase <mode>` | Sets what happens when a player buys an item they already have. |
| `/hs wallbuy power <needed>` | Sets whether the machine needs the power on. |
| `/hs wallbuy describe` | Shows the machine's settings. |

| Argument | Type | What it is |
| --- | --- | --- |
| `cost` | Integer, 0 or more | The price in points. |
| `gun` | Id | A TacZ gun id. Every installed gun is suggested. |
| `upgradedCost` | Integer, 0 or more | The ammo refill cost for an upgraded gun. If you leave it out, it keeps its value. |
| `mode` | Word | `refill_ammo` charges the ammo cost and refills the gun. `top_up` charges the cost and fills the stack back to its count. `duplicate` charges the cost and gives another. `deny` refuses. |
| `needed` | Boolean | Whether the machine needs the power on. |

`/hs wallbuy set` resets the repurchase mode to the item's default. That is `refill_ammo` for a TacZ gun, `top_up` for an item that stacks, and `deny` for anything else.

### `/hs box`

These commands work on a Mystery Crate location. See [Mystery Crate](Mystery-Crate).

| Command | What it does |
| --- | --- |
| `/hs box pool <pool>` | Sets which pool the crate rolls from. `pool` is an id. `hellstorm:default` and every loaded pool are suggested. |
| `/hs box cost default` | Makes the crate cost `box.cost`. |
| `/hs box cost <points>` | Sets the crate's own cost. `points` is an integer, 0 or more. |
| `/hs box describe` | Shows the crate's settings. |

### `/hs upgrader`

These commands work on Dante's Toil. See [Upgrader](Upgrader).

| Command | What it does |
| --- | --- |
| `/hs upgrader cost default` | Makes the machine cost `pap.default_cost`. |
| `/hs upgrader cost <points>` | Sets the machine's own cost. `points` is an integer, 0 or more. |

### `/hs trap`

These commands work on a Trap Controller. A value set to `default` follows the `[traps]` section of the server config. See [Power and Traps](Power-and-Traps).

| Command | What it does |
| --- | --- |
| `/hs trap name default` | Clears the trap's name. |
| `/hs trap name <name>` | Names the trap. `name` is text, up to 32 characters. |
| `/hs trap cost default` | Makes the trap cost `traps.default_cost`. |
| `/hs trap cost <value>` | Sets the trap's cost. `value` is an integer, 0 or more. |
| `/hs trap active default` | Makes the trap stay on for `traps.default_active_ticks`. |
| `/hs trap active <value>` | Sets how many ticks the trap stays on. `value` is an integer, 1 or more. |
| `/hs trap cooldown default` | Makes the trap's cooldown `traps.default_cooldown_ticks`. |
| `/hs trap cooldown <value>` | Sets the trap's cooldown in ticks. `value` is an integer, 0 or more. |
| `/hs trap power <required>` | Sets whether the trap needs the power on. `required` is a boolean. |
| `/hs trap signal <strength>` | Sets the redstone signal strength. `strength` is an integer, 1 to 15. |
| `/hs trap describe` | Shows the trap's settings. |

### `/hs power`

| Command | What it does |
| --- | --- |
| `/hs power cost <points>` | Sets what the Power Switch costs to pull. `points` is an integer, 0 or more. 0 is free. |

## `/hs scripts`

See [Scripting](Scripting).

| Command | Player | What it does |
| --- | --- | --- |
| `/hs scripts reload` | No | Rebuilds the scripts of the game in this level from the loaded datapacks, and lists any load errors. A game must be open in the level. Run `/reload` first to pick up changed files. |
| `/hs scripts check` | No | Counts the loaded scripts and event definitions. If a game is open in the level, it also loads them against that game with commands switched off, and lists any errors. |

## `/hs mobtest`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs mobtest <profile>` | Yes | Spawns a mob from the profile where you look, with the game's AI and you as its target. It reports how well the game can drive the mob, which AI it got, the size it moves as, and which windows on the map it is too big for. |

`profile` is the id of a mob profile. Every loaded profile is suggested. See [Mob Profiles](Mob-Profiles).

## `/hs give`

| Command | Player | What it does |
| --- | --- | --- |
| `/hs give <gun>` | Yes | Gives you the TacZ gun `gun`, with a full magazine and 8 magazines of reserve ammo. |

`gun` is a TacZ gun id. Every installed gun is suggested.

## `/hs debug`

Debug rules are saved with the world. Cheats are set per player and cleared when the server restarts. See [Configuration](Configuration#debug-rules) for what each rule does.

| Command | Player | What it does |
| --- | --- | --- |
| `/hs debug` | No | Lists every debug rule and its value. |
| `/hs debug <rule>` | No | Shows one rule's value. |
| `/hs debug <rule> <value>` | No | Sets one rule. `value` is a boolean. |
| `/hs debug infinite_money <on> [<players>]` | Without `players` | Purchases cost nothing for these players. |
| `/hs debug god <on> [<players>]` | Without `players` | These players take no damage, in or out of a game. |

| Argument | Type | What it is |
| --- | --- | --- |
| `rule` | Literal | `show_errors`, `show_paths`, or `no_zombies`. |
| `value` | Boolean | The rule's new value. |
| `on` | Boolean | Turns the cheat on or off. |
| `players` | Players | Who gets the cheat. The default is you. |
