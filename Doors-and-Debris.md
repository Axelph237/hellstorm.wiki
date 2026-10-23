# Doors and debris

A door is a group of ordinary blocks that players buy to open. It can look like anything: a wooden door, a pile of gravel, a wall of bookshelves. Opening it removes the blocks for the rest of the game and unlocks the rooms behind it. Debris is a door with a different look when it opens. Everything else about the two is the same.

All the commands on this page need operator permission.

## Make a door

1. Build the door out of any blocks, in the opening between two rooms.
2. Select a box around the door's blocks with the Zone Wand. See [Getting Started](Getting-Started#select-blocks-with-the-zone-wand).
3. Run the add command:

```
/hs zones add door <door> [cost]
```

| Argument | Values | Default | Meaning |
|---|---|---|---|
| `door` | 1 to 32 of `a` to `z`, `0` to `9`, and `_` | Required | The door to create, or the door to add blocks to. |
| `cost` | 0 or more | `doors.default_cost`, 750 | The price of a new door, in points. It is ignored when the door already exists. |

Every block in the selection that isn't air joins the door. If the door already exists, the blocks join it and the door keeps its price, so you build a door that isn't one box by running the command again with the same name. On success the command prints nothing, and the door's blocks get a gold outline.

These limits apply:

- A door holds at most 256 blocks.
- A block belongs to one door at most. Blocks that are already in another door are skipped.
- The command fails if no block would be added: the selection is empty, its blocks are already in this door, or they belong to other doors.

When blocks are skipped, the chat says how many.

### Place the door between two rooms

A door must border two rooms. Hellstorm finds them by looking out from each of the door's blocks, up to 2 blocks in every direction. You don't name the rooms, so redrawing a room never leaves a door pointing at the wrong one.

The door's blocks may sit inside the rooms' boxes. A door that nobody has bought is always a wall, whatever its blocks are. A door made of a wooden door, cobwebs, or carpet still keeps the rooms apart until a player buys it.

## Change a door

```
/hs zones set door <door> cost <points>
/hs zones set door <door> power <true|false>
/hs zones set door <door> style <door|debris>
```

| Setting | Values | Default | Meaning |
|---|---|---|---|
| `cost` | 0 or more | 750 | The price in points. |
| `power` | `true` or `false` | `false` | Whether the door can only be bought once the power is on. See [Power and Traps](Power-and-Traps). |
| `style` | `door` or `debris` | `door` | How the door looks when it opens, and what the prompt calls it. |

After each change, the chat shows the door's summary.

To change the door's blocks, use these commands:

| Command | What it does |
|---|---|
| `/hs zones add door <door>` | Adds the selection's blocks to the door. |
| `/hs zones cut door <door>` | Takes the selection's blocks out of the door. A door with no blocks left is removed. |
| `/hs zones cut` | Takes the selection out of every room and door it touches. |
| `/hs zones merge` | Merges the doors the selection touches into the one with the most blocks. The merged door keeps that door's cost, power setting, and style. |
| `/hs zones merge <from> <into>` | Merges door `from` into door `into` by name. |
| `/hs zones remove door <door>` | Deletes the door. Its blocks stay in the world as ordinary blocks. |

Outside a game, breaking one of a door's blocks takes it out of the door. Breaking the last block deletes the door. `/hs undo` doesn't track blocks broken by hand. See [Building Rooms](Building-Rooms#undo-and-redo).

`/hs zones list` shows a line for each door, for example:

```
Door 'hall_door': 6 blocks, 750 points, needs power, door, between [hall, start]
```

## Door or debris

The two styles differ only in these ways:

| | `door` | `debris` |
|---|---|---|
| The prompt says | `Door` | `Debris` |
| When bought | The blocks burst. | The blocks burst, and each block also throws its break particles. |

Both play the same sounds.

## Buy a door in a game

During a game, look at any block of a door. The prompt shows the style and the price, for example `Door [750]`. The price turns red when you can't afford it. A door that needs power shows `No power` until the power is on.

To buy it, right-click any of its blocks or press the Hellstorm use key. The use key defaults to O and is listed in **Controls** under **Hellstorm**. The click does nothing else, so a wooden door that is part of a Hellstorm door doesn't swing open.

The purchase is refused with a message and a denied sound in these cases:

| Message | Cause |
|---|---|
| Not enough points | You have fewer points than the cost. |
| The power must be on | The door needs power, and the power is off. |
| Wait for the game to start | You are waiting in the lobby or the countdown. |
| That door is already open | Someone bought it already. |

### What happens when a door opens

1. The cost comes off the buyer's points.
2. The door's real blocks disappear at once, with no drops and without disturbing the blocks around them. The doorway is open from that moment.
3. Copies of the blocks rise one block together, shrinking a little. Just under a second after the purchase, they swell past full size and then shrink to nothing. Debris also throws block-break particles where each block stood.
4. A cha-ching and an impact play at the door. The burst happens on the impact's peak.
5. The rooms that are now reachable unlock. Their spawn markers start to spawn zombies, and zombies can path through the doorway.

When the game ends, every block of every door comes back exactly as it was, including block contents such as a chest's items. If the server stops in the middle of a game, the next game restores the doors before it starts.

## Vanilla doors that aren't Hellstorm doors

Hellstorm treats vanilla blocks that open and close in these ways when it works out how rooms connect:

| Block | How zombies treat it |
|---|---|
| Wooden doors | Always open. Zombies open them, so two rooms joined by a plain wooden door are connected. |
| Iron doors, fence gates, and trapdoors | Zombies pass only while the block is open. When a closed one is the only way between two rooms, the validator warns about it. |

To make a doorway that players pay for, turn its blocks into a Hellstorm door with `/hs zones add door`.

## The loophole error

A door is useless if its two rooms are already joined some other way. The validator reports this as an error, and a map with errors can't start a game:

```
ERROR: Loophole found between hall and lab at (3, 64, 9)
```

The position is where a zombie could cross from one room into the other without the door. Common causes:

- A gap above or beside the door.
- Room boxes drawn taller than the wall between them, so they meet over the top of the wall.
- A second doorway between the same two rooms with no door in it.

To fix it, go to the position, then close the gap, shrink the room boxes so they stop at the wall, or put a door in the second doorway. A room that can also be reached the long way round, through a third room, is not a loophole. Run `/hs map paths` to see every connection between rooms. See [Validating Maps](Validating-Maps).

The validator also reports these door errors:

- A door with no blocks.
- A door that borders fewer than two rooms.

Both are explained on [Validating Maps](Validating-Maps).
