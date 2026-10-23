# Building rooms

A room is one or more boxes of space. Hellstorm uses rooms to know where each player is, which parts of the map are locked, and which spawn markers can spawn zombies. Doors stand between rooms, and windows open into them. This page covers how to draw rooms, edit them, and read the outlines.

In the commands, `zones` means rooms, doors, and windows together. All `/hs zones` commands need operator permission.

## Room names

A room's name is 1 to 32 characters. Use lowercase letters `a` to `z`, digits, and `_`. For example, `start`, `hall_2`, or `lab`.

## Add a room from a selection

1. Select one or more boxes with the Zone Wand. See [Getting Started](Getting-Started#select-blocks-with-the-zone-wand).
2. Run the add command:

```
/hs zones add room <room> [start]
```

| Argument | Values | Default | Meaning |
|---|---|---|---|
| `room` | A room name | Required | The room to create, or the room to add boxes to. |
| `start` | `true` or `false` | `false` | Whether a new room is a start room. It is ignored when the room already exists. |

If no room has that name, the command creates it. If the room exists, the selection's boxes join it, and the room keeps its own start setting. A room is the union of its boxes, so you build an L-shaped room or a corridor with side rooms by adding more boxes to the same name. A box that lies inside one of the room's existing boxes is skipped. Existing boxes that lie inside the new box are dropped.

The command fails if any box of the selection overlaps a different room. Rooms never overlap each other.

On success the command prints nothing, and the room's outline appears.

### Decide what goes in a room

Draw the room around the space that players and zombies walk through. A few rules help:

- Include the air where players stand. A player counts as in a room when the block at their feet is inside one of its boxes.
- A corner is the block you click, so clicking the floor and the ceiling takes them into the room. That is fine, but two rooms that share a wall can't both take it in.
- Two rooms connect where their boxes touch and a zombie can step across, or through a gap of up to 2 blocks that belong to no room, such as a doorway or an arch. The gap size is `map.max_passage_gap` in the [server config](Configuration).
- A door's blocks may sit inside a room's boxes. A closed door always counts as a wall, so the rooms stay apart until a player buys it.

## Mark a start room

Players spawn in start rooms when the game starts. A map needs at least one. To change a room after you create it, run:

```
/hs zones set room <room> start <true|false>
```

Players spawn on any standing spot in a start room: a solid floor no taller than a full block, with two blocks of headroom. Only the largest group of spots that players can walk between is used. If you drew a box past a wall by mistake, the spots on the far side get no players, and the validator warns about them. See [Validating Maps](Validating-Maps).

## Detect a room automatically

Instead of clicking corners, you can stand inside a closed room and let Hellstorm fill it.

1. Stand in the room, on open ground, outside every existing room.
2. Run `/hs zones detect <room>`.
3. Check the light blue boxes that preview the result.
4. Run `/hs zones confirm` to add the boxes to the room, or `/hs zones cancel` to discard them.

Detection spreads through every connected block of open space, starting at your feet. It stops at any block that has a collision box, at window barricades, and at space that already belongs to a room. It adds only the open space, not the walls, floor, or ceiling. If the room you name already exists, the detected boxes join it. A detected room is not a start room until you set it with `/hs zones set room`.

Detection fails in these cases:

| Message | Cause | Fix |
|---|---|---|
| You're standing in room X, which is already mapped | Your feet are inside an existing room. | Step into the unmapped space you want to add. |
| No closed room found within N blocks | The fill reached the limit of 32,768 blocks (`tools.detect_max_volume`). An open doorway or a gap usually lets the fill escape. | Close the gaps, make the openings into doors first, or raise the limit. |
| Your feet are inside a solid block | The block at your feet has a collision box. Carpet and slabs count. | Step into open air. |

Blocks with a collision box, such as carpets, slabs, and stairs, are left out of a detected room. If players will stand on them, add a box over them by hand.

The pending detection is kept until you confirm it, cancel it, or run `detect` again. `/hs zones cancel` also clears your Zone Wand selection.

## Cut part of a room away

To take space out of rooms, select it and run one of these commands:

```
/hs zones cut
/hs zones cut room <room>
/hs zones cut door <door>
```

| Command | What it cuts |
|---|---|
| `/hs zones cut` | The selection, from every room and every door it touches. |
| `/hs zones cut room <room>` | The selection, from that room only. |
| `/hs zones cut door <door>` | The selection's blocks, from that door only. |

A cut splits the room's boxes around the cut. A room or a door cut down to nothing is removed. The command fails when the selection touches nothing it can cut. Windows are never cut. Remove a window instead, as described in [Windows and Spawns](Windows-and-Spawns).

## Merge rooms

Merging joins rooms into one. You can merge by selection or by name.

```
/hs zones merge
/hs zones merge <from> <into>
```

| Form | What it does |
|---|---|
| `/hs zones merge` | Merges the rooms the selection touches into the one with the largest volume. It also merges the doors the selection touches into the door with the most blocks. It needs at least two rooms or two doors. |
| `/hs zones merge <from> <into>` | Merges room `from` into room `into`. If the two names are not both rooms, it tries them as two doors. |

The merged room is a start room if any of the merged rooms was one. A merged door keeps the cost, power setting, and style of the door it merges into. A merge by selection clears the selection. A merge by name doesn't use it.

## Remove a room

```
/hs zones remove room <room>
```

The room is deleted. The blocks in the world don't change.

## List the map

```
/hs zones list
```

The list shows every room, door, and window. A room line looks like `Room hall [start]: 2 boxes, 340 blocks`. Door and window lines are described on [Doors and Debris](Doors-and-Debris) and [Windows and Spawns](Windows-and-Spawns).

## Undo and redo

```
/hs undo
/hs redo
```

`/hs undo` takes back the last map edit, and `/hs redo` puts it back. The chat says which edit, for example `Undid add room 'hall'`.

These edits are recorded:

- Every `/hs zones` add, cut, merge, remove, and set.
- `/hs zones confirm` after a detection.
- The blocks that a window add or remove changes. Undoing a window add puts back whatever filled the hole.

These are not recorded:

- Blocks you place or break by hand, including a block broken out of a door.
- Placing or breaking spawn markers and machines.
- `/hs map import`.

Each step puts back only the rooms, doors, windows, and blocks that step changed, so other changes made since then survive. Each dimension keeps its own history of up to 64 steps, shared by everyone editing that map. A new edit clears the redo steps. The history is kept in memory only, so a server restart clears it.

## Read the outlines

While you hold the Zone Wand in your main hand, the map draws outlines for everything within 64 blocks. The range is `tools.outline_range` in the client config.

| What you see | What it means |
|---|---|
| A thin outline in one color, with faintly tinted walls | A room. Each room gets its own color, picked from its name, so it stays the same between sessions. |
| A room's outline drawn thicker | The room your cursor points at. |
| A green box | A box of your selection, or the box you are drawing. |
| A yellow box | A selected box that overlaps a room. The box you are drawing also turns yellow when the cursor is on no block within reach. |
| Light blue boxes | A pending room detection, waiting for `/hs zones confirm`. |
| A gold outline | The blocks of a door. |
| A thick box in a room's color | A window. It takes the color of the room it opened into when you made it. |
| A small box in a room's color | A spawn marker, in the color of the room it feeds. A line runs from it to its window when it spawns outside one. |
| A small white box | A spawn marker that feeds no room. The validator warns about it. |
| A red box | A validation error at that block. |
| An orange box | A validation warning at that block. |

Validation boxes come from the last `/hs map validate` you ran, and they stay until you run it again. See [Validating Maps](Validating-Maps).

With the `show_paths` debug rule on, you also see purple boxes on the doorway cells zombies use between rooms, and red lines along each zombie's path during a game. See [Validating Maps](Validating-Maps#watch-zombie-paths).
