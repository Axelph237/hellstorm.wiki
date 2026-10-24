# Doors and debris

A door is a group of ordinary blocks that players buy to open, such as a wooden door, a pile of gravel, or a wall of bookshelves. Opening it removes the blocks for the rest of the game and unlocks the rooms behind it. Debris is a door that looks different when it opens.

## Make a door

Build the door in the opening between two rooms, select a box around it with the [Zone Wand](Getting-Started#select-blocks-with-the-zone-wand), and run:

```
/hs zones add door <door> [cost]
```

| Argument | Values | Default |
|---|---|---|
| `door` | 1 to 32 of `a` to `z`, `0` to `9`, and `_` | Required |
| `cost` | 0 or more | `doors.default_cost`, 750. Ignored for an existing door. |

Every non-air block in the selection joins the door. Running it again with the same name adds more blocks and keeps the price, which is how you build a door that isn't one box. On success the blocks get a gold outline.

- A door holds at most 256 blocks.
- A block belongs to at most one door. Blocks already in another door are skipped, and the chat says how many.
- The command fails if no block would be added.

A door must border two rooms. Hellstorm finds them by looking up to 2 blocks out from each door block, so redrawing a room never leaves a door pointing at the wrong one. A door nobody has bought is always a wall, even if it's made of a wooden door, cobwebs, or carpet.

## Change a door

| Command | Default | What it sets |
|---|---|---|
| `/hs zones set door <door> cost <points>` | 750 | The price. |
| `/hs zones set door <door> power <true\|false>` | `false` | Whether it can only be bought with the power on. See [Power and Traps](Power-and-Traps). |
| `/hs zones set door <door> style <door\|debris>` | `door` | How it opens and what the prompt calls it. |

To change a door's blocks, use `/hs zones add door`, `/hs zones cut door`, or `/hs zones merge` (see [Building Rooms](Building-Rooms#cut-merge-and-remove)). `/hs zones remove door <door>` deletes the door and leaves its blocks as ordinary blocks. Outside a game, breaking a door block by hand takes it out of the door, and breaking the last one deletes the door. `/hs undo` doesn't track hand-broken blocks.

`/hs zones list` shows each door like this:

```
Door 'hall_door': 6 blocks, 750 points, needs power, door, between [hall, start]
```

## Buying a door

The prompt shows the style and price, such as `Door [750]`, or `No power` if it needs power. Right-click any of its blocks or press the use key. The click does nothing else, so a wooden door that is part of a Hellstorm door doesn't swing open.

| Refusal | Cause |
|---|---|
| Not enough points | You can't afford it. |
| The power must be on | The door needs power. |
| Wait for the game to start | You're in the lobby or countdown. |
| That door is already open | Someone bought it. |

When it opens, the real blocks vanish at once with no drops, and the doorway is open. Copies of the blocks rise a block, swell, and shrink to nothing about a second later, on the peak of the impact sound. Debris also throws block-break particles. The rooms behind unlock, and zombies can path through. Their spawn markers start spawning once a player walks in (see [Windows and Spawns](Windows-and-Spawns#when-a-marker-spawns)).

When the game ends, every door comes back exactly as it was, block contents included. If the server stops mid-game, the next game restores the doors first.

## Vanilla doors that aren't Hellstorm doors

| Block | How zombies treat it |
|---|---|
| Wooden doors | Always open. Two rooms joined by one are connected. |
| Iron doors, fence gates, and trapdoors | Passable only while open. If a closed one is the only way between two rooms, the validator warns. |

## The loophole warning

```
WARNING: Loophole found between hall and lab at (3, 64, 9)
```

The two rooms are already joined without the door, so buying it unlocks nothing. The game still starts. The position is where a zombie can cross. Usual causes:

- A gap above or beside the door.
- A wall only one block high between rooms whose boxes touch. Players and zombies jump it.
- A second doorway between the same rooms with no door in it.

Close the gap, raise the wall to two blocks, or put a door in the second doorway. A room also reachable the long way, through a third room, is not a loophole. `/hs map paths` shows every connection. See [Validating Maps](Validating-Maps) for the other door errors.
