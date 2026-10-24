# Getting started

## What a map is

Each dimension of a world holds one map, saved with the world, and runs one game at a time. A map is made of these parts:

| Part | What it is | Page |
|---|---|---|
| Rooms | Boxes of space that players and zombies move through. Commands call rooms, doors, and windows together "zones". | [Building Rooms](Building-Rooms) |
| Start rooms | Rooms where players spawn. A map needs at least one. | [Building Rooms](Building-Rooms#mark-a-start-room) |
| Doors and debris | Groups of ordinary blocks that players buy to open. | [Doors and Debris](Doors-and-Debris) |
| Windows | Boarded openings that zombies tear open and players repair. | [Windows and Spawns](Windows-and-Spawns) |
| Spawn markers | Blocks where zombies appear, inside a room or outside a window. | [Windows and Spawns](Windows-and-Spawns) |
| Machines | [Wall-buys](Wall-Buys), the [Mystery Crate](Mystery-Crate), [vending machines](Perk-Machines), the [upgrader](Upgrader), and the [power switch and traps](Power-and-Traps). The map finds them once you place them. | |

When a game starts, the start rooms and every room you can walk to from them without buying a door are unlocked. The rest stay locked until a door opens the way. Zombies spawn only in the start rooms and in rooms a player has walked into.

## Create a builder world

The **Zombies Builder** world type is an empty void overworld, apart from the small stone platform near spawn. On **Create New World**, set **Game Mode** to **Creative**, turn **Allow Commands** on, and on the **World** tab set **World Type** to **Zombies Builder**. Any other world type works too.

## Get the tools

The **Hellstorm Map Tools** creative tab has the Zone Wand, the Zombie Spawn Marker, and every machine. You can also run `/give @s hellstorm:zone_wand`.

The Zone Wand and every `/hs` command that edits the map need operator permission (level 2). In single player with commands allowed, you have it.

## Select blocks with the Zone Wand

Rooms, doors, and windows all start from a Zone Wand selection.

1. Right-click a block for the first corner. The corner is the space in front of the face you look at: clicking the floor puts it in the air over the floor, clicking a wall puts it in the air beside the wall, and clicking a ceiling puts it in the air below. Sneak and right-click to take the block you look at itself. The click never uses the block: no door opens and no lever flips.
2. Right-click a second time. The box between the two corners, both included, joins the selection.
3. Click more pairs to add more boxes. A box merges with a selected box when it sits beside it at the same size across, or when one is inside the other. Otherwise it stays separate, so an L-shaped area takes two pairs of clicks.

The wand reaches 32 blocks (`tools.reach`). `/hsz` is short for `/hs zones`, so `/hsz add room hall` is `/hs zones add room hall`. Each player has their own selection, and it isn't saved. These clear it:

- A successful add, cut, or selection merge.
- `/hs zones desel` (or `/hsz desel`), or `/hs zones cancel`, which also drops a detection preview.
- Logging out or changing dimension.

`/hs map export` uses the selection but leaves it in place.

## Edit mode and play mode

| Mode | Effect |
|---|---|
| `edit` | No game can start. Use it while you build. |
| `play` | Games can start. |

`/hs map mode` shows the mode, and `/hs map mode edit` or `/hs map mode play` switches it. You can edit the map in either mode. A new world starts in play mode, and importing a map pack switches to play mode. You can't switch while a game runs.

Spawn markers show between games in both modes. They hide from the first join until the game ends. Switching modes also shows markers that an older world or a crash left hidden.

## Build a map

1. Build the arena out of ordinary blocks. Leave holes where windows go, and fill each doorway with the blocks players will buy.
2. Optionally run `/hs map mode edit`.
3. Mark rooms with `/hs zones add room <room>` or `/hs zones detect <room>`, including at least one start room. See [Building Rooms](Building-Rooms).
4. Turn the blocking blocks between rooms into doors with `/hs zones add door <door> [cost]`. See [Doors and Debris](Doors-and-Debris).
5. Fill each window hole, select it, and run `/hs zones add window <window>`. See [Windows and Spawns](Windows-and-Spawns).
6. Place Zombie Spawn Markers inside rooms and outside windows.
7. Place and set up the machines.
8. Run `/hs map validate` and fix every error. See [Validating Maps](Validating-Maps).
9. Run `/hs map mode play`, then join and start a game to test it.

`/hs undo` and `/hs redo` step through your `/hs zones` edits. See [Building Rooms](Building-Rooms#undo-and-redo).

## Start a game

| Command | Who can run it | What it does |
|---|---|---|
| `/hs game join` | Anyone | Joins the game on this dimension's map. The first join opens the game. |
| `/hs game start` | Players in the game, and operators | Starts the countdown. |
| `/hs game leave` | Anyone in a game | Leaves and gives back your inventory. |
| `/hs game stop` | Operators | Ends the game and gives everyone their inventory back. |
| `/hs game status` | Anyone | Shows the phase, and each player's points, kills, and headshots. |

The first join fails if:

- The map is in edit mode.
- The map has validation errors. Each one is listed. See [Validating Maps](Validating-Maps).
- No start room has a standing spot, meaning a solid floor no taller than a full block with two blocks of headroom.

Joining also fails if you're already in a game or the game is full (`players.max_players`, 4 by default).

The game ends when every player is down, when the last player leaves, or on `/hs game stop`. The map then resets. [Gameplay](Gameplay) covers the lobby, countdown, starting loadout, and game over.

## Test a map

| Command | What it does |
|---|---|
| `/hs debug infinite_money <true\|false> [players]` | Purchases cost nothing. Without `players`, it applies to you. Resets on server restart. |
| `/hs debug god <true\|false> [players]` | Those players take no damage. Resets on server restart. |
| `/hs debug no_zombies <true\|false>` | Games spawn no zombies, so rounds don't end. Saved with the world. |

See [Commands](Commands) for the rest.
