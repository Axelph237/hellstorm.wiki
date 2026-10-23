# Getting started

This page takes you from an empty world to a game you can play. It explains what a Hellstorm map is made of, how the Zone Wand selects blocks, and how to start, join, and stop a game.

## What a map is

Each dimension of a world holds one map. The map is saved with the world, so building in the Overworld and building in the Nether gives you two separate maps. One game at a time runs on each map.

A map is made of these parts:

- **Rooms.** Boxes of space that players and zombies move through. Hellstorm uses rooms to know where each player is, which parts of the map are locked, and which spawn markers can spawn zombies. The commands call rooms, doors, and windows together "zones". See [Building Rooms](Building-Rooms).
- **Start rooms.** Rooms marked as the place where players spawn when the game starts. A map needs at least one.
- **Doors and debris.** Groups of ordinary blocks that players buy to open. Opening one unlocks the rooms behind it. See [Doors and Debris](Doors-and-Debris).
- **Windows.** Boarded openings in a room's outer wall. Zombies tear the boards off and climb in. Players repair them for points. See [Windows and Spawns](Windows-and-Spawns).
- **Spawn markers.** Blocks that mark where zombies appear, either inside a room or outside a window. See [Windows and Spawns](Windows-and-Spawns).
- **Machines.** The [wall-buys](Wall-Buys), the [Mystery Crate](Mystery-Crate), the [vending machines](Perk-Machines), the [upgrader](Upgrader), the [power switch and traps](Power-and-Traps). You place these as blocks, and the map finds them by itself.

When a game starts, the start rooms and every room you can walk to from them without buying a door are unlocked. Everything else stays locked until a door opens the way to it.

## Create a builder world

Hellstorm adds a world type named **Zombies Builder**. It is an empty void world: no terrain, no caves, and no structures. Apart from the small stone platform that Minecraft's void biome puts near spawn, there is nothing to clear before you build. The Nether and the End generate as usual.

To create one:

1. On the **Create New World** screen, set **Game Mode** to **Creative** and turn **Allow Commands** on.
2. On the **World** tab, set **World Type** to **Zombies Builder**.
3. Create the world.

You don't have to use this world type. Any world works.

## Get the tools

Open the **Hellstorm Map Tools** creative tab. It has the Zone Wand, the Zombie Spawn Marker, and every machine. You can also run this command:

```
/give @s hellstorm:zone_wand
```

Every `/hs` command that edits the map needs operator permission (level 2), and so does the Zone Wand. In a single-player world with commands allowed, you already have it.

## Select blocks with the Zone Wand

Rooms, doors, and windows are all made from the Zone Wand's selection. You select, then run a command that uses the selection.

1. Hold the Zone Wand and right-click a block. That block is the first corner. The corner is the block you look at, not the air in front of it.
2. Right-click a second block. The box between the two corners, including both corner blocks, joins the selection.
3. To add more boxes, click more pairs of corners. A box that lines up with one already selected merges into it. A box is merged when it sits beside another box and is the same size across, or when it is inside or around another box. Other boxes stay separate, so an L-shaped area is two pairs of clicks.

The wand reaches 32 blocks (`tools.reach` in the server config). While you hold it, the box under construction follows the cursor.

The selection lasts until something uses it or you clear it:

- A successful add, cut, or selection merge uses the selection and clears it.
- Sneak and right-click with the wand, or run `/hs zones cancel`, to clear it yourself.
- Logging out or changing dimension clears it.
- `/hs map export` reads the selection and leaves it in place.

Each player has their own selection. It is not saved.

When you finish a box that touches no room, the wand reminds you of the next command, `/hs zones add <room|window|door>`. A successful add prints nothing. The outlines change to show the result instead. See [Building Rooms](Building-Rooms) for what the outline colors mean.

## Edit mode and play mode

Each map is in one of two modes:

| Mode | What it does |
|---|---|
| `edit` | No game can start on the map. Use it while you build so nobody opens a game on a half-finished map. |
| `play` | Games can start. |

The mode only decides whether a game can start. You can edit the map in either mode. A new world starts in play mode, and importing a map pack also switches to play mode.

```
/hs map mode
/hs map mode edit
/hs map mode play
```

`/hs map mode` with no argument shows the current mode. You can't switch modes while a game runs on the map.

Spawn markers are visible between games in both modes. They hide while a game runs, from the moment the first player joins until the game ends.

## Build a map from start to finish

This is the usual order. Each step links to the page with the details.

1. Build the arena out of ordinary blocks. Leave holes in the outer walls where windows will go, and fill each door's opening with the blocks you want players to buy.
2. Optionally, run `/hs map mode edit` so no one starts a game early.
3. Mark the rooms with the Zone Wand and `/hs zones add room <room>`, or stand in a closed room and run `/hs zones detect <room>`. Mark at least one start room. See [Building Rooms](Building-Rooms).
4. Turn the blocking blocks between rooms into doors with `/hs zones add door <door> [cost]`. See [Doors and Debris](Doors-and-Debris).
5. Fill each window hole with any blocks, select it, and run `/hs zones add window <window>`. See [Windows and Spawns](Windows-and-Spawns).
6. Place Zombie Spawn Markers inside rooms and outside windows. See [Windows and Spawns](Windows-and-Spawns).
7. Place and set up the machines: [Wall-Buys](Wall-Buys), [Mystery Crate](Mystery-Crate), [Perk Machines](Perk-Machines), [Upgrader](Upgrader), and [Power and Traps](Power-and-Traps).
8. Run `/hs map validate` and fix every error. See [Validating Maps](Validating-Maps).
9. Run `/hs map mode play`.
10. Join and start a game to test it.

If you make a mistake while editing, `/hs undo` takes back the last `/hs zones` edit and `/hs redo` puts it back. See [Building Rooms](Building-Rooms).

## Start a game

Games are run with `/hs game`. Any player can join, leave, and check the status. Starting needs a player who is in the game, or an operator. Stopping needs an operator.

| Command | Who can run it | What it does |
|---|---|---|
| `/hs game join` | Anyone | Joins the game on the map in your current dimension. The first join opens the game. |
| `/hs game start` | Players in the game, operators | Starts the countdown. |
| `/hs game leave` | Anyone in a game | Leaves the game and gives back your own inventory. |
| `/hs game stop` | Operators | Ends the game at once and gives every player their inventory back. |
| `/hs game status` | Anyone | Shows the game's phase, and each player's points, kills, and headshots. |

### Open the game with the first join

The first `/hs game join` on a map opens the game. It fails in these cases:

- The map is in edit mode. The message tells you to run `/hs map mode play`.
- The map has validation errors. Each error is listed. See [Validating Maps](Validating-Maps).
- No start room has a spot to stand on. A spot needs a solid floor no taller than a full block, and two blocks of headroom.

Joining also fails when you are already in a game, and when the game is full. A game holds up to 4 players by default (`players.max_players` in the [server config](Configuration)).

### Wait in the lobby

Players who join before the start wait in the lobby. While you wait, the game takes nothing from you. You keep your own inventory, game mode, and position. You can't buy anything, and zombies don't target you. The HUD shows "Waiting to start" and the list of players.

### Start the countdown

When everyone is in, one of the players runs `/hs game start`. The countdown lasts 5 seconds (`rounds.countdown_ticks`, 100 ticks). When it ends, the game saves each player's inventory, effects, game mode, health, food, experience, and position. It then gives everyone the starting loadout and moves them to a start room in adventure mode. Round 1 begins.

A player who joins after the start watches as a spectator and spawns at the start of the next round.

### End the game

The game ends 10 seconds after every player is down (`rounds.game_over_ticks`, 200 ticks). It also ends when the last player leaves, or when an operator runs `/hs game stop`. When a game ends, the map resets. Doors close again, windows get all their boards back, and every player gets back what the game saved.

## Test a map

These operator commands help while you test. See [Commands](Commands) for the full list.

| Command | What it does |
|---|---|
| `/hs debug infinite_money <true\|false> [players]` | Purchases cost those players nothing. Without `players`, it applies to you. A server restart turns it off. |
| `/hs debug god <true\|false> [players]` | Those players ignore all damage. A server restart turns it off. |
| `/hs debug no_zombies <true\|false>` | Games spawn no zombies, so a round doesn't end while it is on. The setting is saved with the world. |
