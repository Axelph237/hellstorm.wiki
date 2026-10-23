# Windows and spawns

Zombies come into the map in two ways. They climb in through boarded windows in a room's outer wall, or they appear at spawn markers inside a room. This page covers how to make windows, where to put spawn markers, and how the two link up.

All the commands on this page need operator permission.

## Make a window

A window is an opening in a room's outer wall, one block thick, filled with barricade blocks. Zombies tear the boards off from outside and climb through. Players put the boards back for points.

1. Build the room's wall with a hole where the window goes.
2. Fill the hole with any blocks. The Zone Wand selects the blocks you look at, so the hole needs something in it to click.
3. Click two opposite corners of the filled hole with the Zone Wand, so the selection is that one box.
4. Run the add command:

```
/hs zones add window <window> [boards]
```

| Argument | Values | Default | Meaning |
|---|---|---|---|
| `window` | 1 to 32 of `a` to `z`, `0` to `9`, and `_` | Required | The window's name. |
| `boards` | 0 to 6 | 6 | How many boards a new window holds. |

The blocks in the hole become barricade blocks with all their boards on. On success the command prints nothing, and the window gets an outline in its room's color.

A window with 0 boards is an open hole. Zombies climb straight through it, and there is nothing to repair.

### Window rules

The command fails unless the selection meets all of these rules:

- The selection is exactly one box. If you selected several, sneak and right-click with the wand, or run `/hs zones cancel`, and select only the opening.
- The opening is one block thick.
- A room is on exactly one side. The block just inside the bottom middle of the opening must be in a room, and the block just outside must be in no room. That is how Hellstorm tells inside from outside.
- The opening is at most 5 blocks wide and 4 blocks tall. The limits are `windows.max_width` and `windows.max_height` in the [server config](Configuration). Each can be set from 1 to 16.
- The opening doesn't overlap another window.

The boards always sit on the room side of the opening.

### Move, change, or remove a window

Running `/hs zones add window` with a name that already exists moves that window. The old opening is cleared to air, the window is placed at the new selection, and it keeps its board count. The `boards` argument only counts when the window is new.

To change a window's board count, remove the window and add it again with the new count.

```
/hs zones remove window <window>
```

Removing a window clears its opening to air. `/hs undo` takes back an add or a remove, blocks included. Undoing an add puts back whatever filled the hole. `/hs zones cut` never cuts windows.

`/hs zones list` shows a line for each window, for example:

```
Window front: 3x2 into 'hall', 6/6 boards
```

### What passes through a window

| Who | Passes through |
|---|---|
| Players | Never, at any board count. |
| Game zombies | Only when the window has 0 boards. |
| Other mobs | Never. |
| Arrows and other entities that aren't mobs | Always. |

Barricades also stop room detection, whatever their board count.

## Place spawn markers

A spawn marker is the **Zombie Spawn Marker** block from the **Hellstorm Map Tools** creative tab. Place it like any block. The map finds it by itself, and breaking it removes it from the map. Placing and breaking markers isn't recorded by `/hs undo`.

Markers have no collision, and they can't be broken outside creative mode. They show between games, in both edit mode and play mode. While a game runs on the map, from the first `/hs game join` until the game ends, every marker is invisible, so players never see where zombies come from.

Where you put a marker decides how its zombies arrive:

| Where the marker is | What happens |
|---|---|
| Inside a room | Zombies appear at the marker, inside that room. |
| Outside every room, in front of a window | The marker links to that window. Its zombies appear outside, break in through the window, and enter the room behind it. |
| Outside every room, with no window in range | The marker spawns nothing. The validator warns about it. |

### Link a marker to a window

A marker outside every room links to the nearest window it stands in front of. In front means on the window's outer side of the wall. The marker must be within 6 blocks of the window's outside spot, which is the block just outside the bottom middle of the opening. The range is `windows.link_range` in the [server config](Configuration).

You don't run a command to link them. Move the marker and the link follows. While you hold the Zone Wand, a line runs from each linked marker to its window. See [Building Rooms](Building-Rooms#read-the-outlines) for the colors.

A window feeds the room that holds the block just inside its opening, as the rooms are drawn now. If you redraw the rooms behind a window, its markers feed whichever room is behind it after the change.

### When a marker spawns zombies

A marker spawns zombies only when all of these are true:

- The room it feeds is unlocked.
- The room it feeds is one that a player is in, or within 1 connection of one (`spawning.adjacent_hops`).
- No player is within 6 blocks of the marker (`spawning.min_distance`).

Markers closer to the players are picked more often. The weight falls off over `spawning.falloff_blocks`, 24 by default. See [Gameplay](Gameplay) and [Configuration](Configuration) for the numbers.

A mob too big for a window's opening never spawns at that window's markers. The validator warns about each window and [mob profile](Mob-Profiles) that don't fit.

## Zombies breaking in

A zombie from a window marker walks to the window. Each zombie picks its own column of the opening, so several can work on one window at once. It tears off one board every 1.5 seconds (`windows.tear_ticks`, 30 ticks), with the sound of a zombie breaking a wooden door. When no boards are left, it climbs through into the room.

The last board nailed on is the first one torn off. Windows with a sill work. The sill can be a full block, a stair, or a slab below the opening on the outside.

## Repair boards for points

During a game, look at a window with boards missing. The prompt says `Rebuild barricade`.

1. Hold right-click, or hold the Hellstorm use key, on the window. The use key defaults to O and is listed in **Controls** under **Hellstorm**.
2. A **Rebuilding** bar fills on your HUD. When it is full, one board goes back on with a wooden clatter, and the bar starts again for the next board.
3. Keep holding until the window is full.

A board takes 0.75 seconds (`windows.repair_ticks`, 15 ticks). Each board pays 10 points (`economy.repair`), up to 500 repair points per player per round (`economy.repair_cap_per_round`). While a board pays, you hear a cha-ching that only you hear. After you reach the cap, boards still go on but stop paying.

If you let go for more than a quarter of a second, or turn to another window, the current board starts over.

The Carpenter power-up puts every board on every window back at once. Every window also gets all its boards back when a game opens and when it ends.
