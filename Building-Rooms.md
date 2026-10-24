# Building rooms

A room is one or more boxes of space. Hellstorm uses rooms to track where players are, which parts of the map are locked, and which spawn markers are active.

Room names are 1 to 32 characters of `a` to `z`, `0` to `9`, and `_`, such as `start` or `hall_2`.

## Add a room from a selection

Select one or more boxes with the [Zone Wand](Getting-Started#select-blocks-with-the-zone-wand), then run:

```
/hs zones add room <room> [start]
```

`start` (`true` or `false`, default `false`) makes a new room a start room. It's ignored for a room that already exists.

A new name creates the room. An existing name adds the boxes to it, which is how you build L-shapes and side rooms. A new box inside one of the room's boxes is skipped, and existing boxes inside the new box are dropped. The command fails if any box overlaps a different room. On success it prints nothing and the outline appears.

### What to put in a room

- Include the air where players stand. A player is in a room when the block at their feet is in one of its boxes.
- A click puts the corner in the space in front of the face you click, so clicking the floor and a far wall's face selects just the air between them. Sneak-click to take a block itself, such as the ceiling. Two rooms that share a wall can't both take it.
- Two rooms connect where a player or zombie can walk from one to the other: where their boxes touch, or through a gap of up to 2 steps that belong to no room, such as a doorway (`map.max_passage_gap`). Walking means stepping, jumping up one block, or dropping down. Open air doesn't count: a wall two blocks high, or a fence, keeps two rooms apart even when their boxes reach above it. Ladders and other climbing aren't checked, so don't leave one over a wall.
- A door's blocks may sit inside a room. A closed door always counts as a wall.

## Mark a start room

```
/hs zones set room <room> start <true|false>
```

Players spawn on any standing spot in a start room, meaning a solid floor no taller than a full block with two blocks of headroom. The game uses only the largest group of spots that connect on foot. If a box reaches past a wall, the spots on the far side get no players and the validator warns about them.

## Detect a room

Stand inside a closed, unmapped room and let Hellstorm fill it.

1. Run `/hs zones detect <room>`.
2. Check the light blue preview boxes.
3. Run `/hs zones confirm` to add them, or `/hs zones cancel` to discard them.

The fill spreads through open space from your feet. It stops at blocks with a collision box, window barricades, door blocks (even cobwebs or vines), and existing rooms, so it takes only the air, not the walls. Carpets, slabs, stairs and paths on the floor join the room, and you can start standing on one. A detected room isn't a start room until you set it. Running `detect` again replaces the pending preview.

| Message | Fix |
|---|---|
| You're standing in room X, which is already mapped | Step into the unmapped space. |
| No closed room found within N blocks | The fill hit 32,768 blocks (`tools.detect_max_volume`), usually through an open doorway. Close the gaps, make the openings into doors first, or raise the limit. |
| Your feet are inside a solid block | Step off the carpet or slab into open air. |

## Cut, merge, and remove

| Command | What it does |
|---|---|
| `/hs zones cut` | Cuts the selection out of every room and door it touches. |
| `/hs zones cut room <room>` | Cuts the selection out of one room. |
| `/hs zones cut door <door>` | Cuts the selection's blocks out of one door. |
| `/hs zones merge` | Merges the rooms the selection touches into the largest, and the doors it touches into the one with the most blocks. Needs at least two of either. |
| `/hs zones merge <from> <into>` | Merges room `from` into room `into`. If they aren't both rooms, it tries them as doors. |
| `/hs zones remove room <room>` | Deletes the room. The blocks in the world stay. |
| `/hs zones list` | Lists every room, door, and window, such as `Room hall [start]: 2 boxes, 340 blocks`. |

A room or door cut down to nothing is removed. Cuts never touch windows. A merged room is a start room if any of its parts was. A merged door keeps the cost, power setting, and style of the door it merges into.

## Undo and redo

`/hs undo` takes back the last map edit and `/hs redo` puts it back. The chat names the edit, such as `Undid add room 'hall'`.

| Recorded | Not recorded |
|---|---|
| Every `/hs zones` add, cut, merge, remove, set, and confirm | Blocks you place or break by hand, including door blocks |
| The blocks a window add or remove changes | Spawn markers and machines |
| | `/hs map import` |

Each step restores only what it changed, so later edits survive. Each dimension keeps up to 64 steps, shared by everyone editing it, in memory only. A new edit clears the redo steps, and a restart clears the history.

## Read the outlines

While you hold the Zone Wand, the map draws outlines within 64 blocks (`tools.outline_range` in the client config).

| What you see | What it means |
|---|---|
| A thin outline with faintly tinted walls | A room. Each room's color comes from its name. |
| A thicker room outline | The room your cursor points at. |
| A green box | A selected box, or the box you're drawing. |
| A yellow box | A selected box that overlaps a room, or a box being drawn with no block under the cursor. |
| Light blue boxes | A pending detection. |
| A gold outline | Door blocks. |
| A thick box in a room's color | A window, in the color of the room it opens into. |
| A small box in a room's color | A spawn marker, in the color of the room it feeds. A line joins it to its window if it spawns outside one. |
| A small white box | A spawn marker that feeds no room. |
| A red or orange box | An error or warning from the last `/hs map validate`. |

With the `show_paths` debug rule on, you also see zombie paths. See [Validating Maps](Validating-Maps#watch-zombie-paths).
