# Windows and spawns

Zombies enter the map in two ways. They break in through boarded windows in a room's outer wall, or they appear at spawn markers inside a room.

## Make a window

A window is a one-block-thick opening in a room's outer wall, filled with barricade blocks.

1. Leave a hole in the wall and fill it with any blocks, so the Zone Wand has something to click.
2. Select the filled hole as one box.
3. Run:

```
/hs zones add window <window> [boards]
/hs zones set window <window> boards <0-6>
```

`window` is 1 to 32 of `a` to `z`, `0` to `9`, and `_`. `boards` is 0 to 6, default 6. The blocks become barricades with all their boards on, and the window gets an outline in its room's color. A 0-board window is an open hole with nothing to repair.

The command fails unless:

- The selection is exactly one box, one block thick.
- A room is on exactly one side. The block just inside the bottom middle of the opening must be in a room, and the block just outside must not be.
- The opening is at most 5 wide and 4 tall (`windows.max_width` and `windows.max_height`, each 1 to 16).
- It doesn't overlap another window.

The boards sit on the room side.

### Move, change, or remove a window

Adding a window with an existing name moves it. The old opening becomes air and the window keeps its board count. To change the board count, remove the window and add it again.

`/hs zones remove window <window>` clears the opening to air. `/hs undo` reverses an add or remove, blocks included.

`/hs zones list` shows each window like this:

```
Window front: 3x2 into 'hall', 6/6 boards
```

| Who | Passes through a window |
|---|---|
| Players and non-game mobs | Never. |
| Game zombies | Only at 0 boards. |
| Arrows and other non-mob entities | Always. |

Barricades also stop room detection.

## Place spawn markers

Place a **Zombie Spawn Marker** from the creative tab. Breaking it removes it from the map. `/hs undo` doesn't track markers. Markers have no collision and hide while a game runs.

| Where the marker is | What happens |
|---|---|
| Inside a room | Zombies appear there. |
| Outside every room, in front of a window | It links to the window. Its zombies appear outside and break in. |
| Outside every room, with no window in range | It spawns nothing, and the validator warns. |

### Link a marker to a window

A marker outside every room links to the nearest window it's in front of, on the window's outer side and within 6 blocks of the block just outside the bottom middle of the opening (`windows.link_range`). There's no command. Move the marker and the link follows.

A window feeds whichever room holds the block just inside its opening, so redrawing the rooms behind it changes the room it feeds.

### When a marker spawns

A marker spawns only in a room someone has discovered. The start rooms are discovered when the game starts. Any other room is discovered the first time a player in play walks into it, and stays discovered for the rest of the game. Buying a door doesn't discover the rooms behind it: someone has to go in. Downed players and spectators don't discover rooms.

Markers within 6 blocks of a player don't spawn (`spawning.min_distance`), unless every marker is that close. Among the rest, a marker nearer the players is picked more often, falling off over `spawning.falloff_blocks` (24). A mob too big for a window never spawns at that window's markers, and the validator warns about each window and [mob profile](Mob-Profiles) that don't fit.

## Breaking in and repairing

A zombie from a window marker walks to the window, picks its own column so several can work at once, and tears off one board every 30 ticks (`windows.tear_ticks`). The last board nailed on is the first torn off. With no boards left, it climbs in. Sills work, whether a full block, stair, or slab.

To repair, look at the window (the prompt says `Rebuild barricade`) and hold right-click or the use key. A board goes back every 15 ticks (`windows.repair_ticks`) and pays 10 points (`economy.repair`), up to 500 per player per round (`economy.repair_cap_per_round`). Each window also pays a player at most 100 points a round (`economy.repair_cap_per_window`). Rebuilding the same window over and over stops paying after ten boards. A different window still pays, and the next round resets them all. Past either cap, boards still go on but pay nothing. Letting go for more than a quarter second, or turning to another window, restarts the current board.

Every window gets all its boards back when a game opens and when it ends, and when anyone picks up a Carpenter.
