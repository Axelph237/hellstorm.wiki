# Validating maps

The validator checks that a map can be played before anyone tries. It reports errors, which stop a game from starting, and warnings, which point at likely mistakes but don't stop anything. This page lists every problem it can report, what each means, and how to fix it.

All the commands on this page need operator permission.

## Run the validator

```
/hs map validate
```

The validator reads the map in your current dimension and the world's real blocks.

If the map has errors, the chat shows `Unable to validate map`, then one `ERROR:` line for each error, then one `WARNING:` line for each warning. If it has only warnings, the chat shows `Map is valid, with warnings` and the warnings. If it has neither, the chat shows `Map is valid`.

Names, numbers, positions, and commands in each message are gold. A problem at a block has its position added, as in `at (3, 64, 9)`, unless the message already names it. A problem about a whole room names the room and has no position.

While you hold the Zone Wand, each problem with a position shows as a box at that block: red for an error, orange for a warning. The boxes stay until you run `/hs map validate` again, so run it again after a fix to clear them.

## When the validator runs

You can run it yourself at any time. It also runs in these places:

| When | What happens on an error |
|---|---|
| The first `/hs game join` on a map, the one that opens the game | The join fails and lists each error. No game opens. |
| `/hs map export <name>` | The export fails and lists each error, unless you add `force`. See [Map Packs](Map-Packs). |
| `/hs map import <name>` | Nothing is blocked. The chat says whether the imported map is playable. |

Warnings never block anything.

## Errors

A map with any of these can't start a game.

| Code | Message | What it means | How to fix it |
|---|---|---|---|
| `no_zones` | The map has no rooms | The map has no rooms at all. When this happens, the validator checks nothing else. | Add a room. See [Building Rooms](Building-Rooms). |
| `empty_zone` | Room X has no boxes | A room exists but has no space in it. The commands remove a room when you cut it to nothing, so this comes from map data edited outside the game. | Remove the room with `/hs zones remove room <room>`, or add a box to it. |
| `no_start_zone` | No room is marked as a start room (/hs zones set room \<room\> start true) | Players have nowhere to spawn. | Run `/hs zones set room <room> start true` on at least one room. |
| `zone_overlap` | Rooms A and B overlap | Two rooms share space. The position is a corner of the shared part. The commands refuse to make overlapping rooms, so this comes from map data edited outside the game. | Cut the shared space out of one room with `/hs zones cut room <room>`. |
| `unreachable_zone` | Room X can't be reached from a start room | No chain of open passages and doors leads from any start room to this room. Rooms behind doors count as reachable. | Connect the room with a doorway or a door. Run `/hs map paths` to see which rooms connect. |
| `loophole` | Loophole found between A and B at (x, y, z) | A door stands between rooms A and B, but the two rooms are already joined without it, so buying the door unlocks nothing. The position is where a zombie could cross. | Close the gap at the position, shrink the room boxes so they stop at the wall, or put a door in the second opening. See [Doors and Debris](Doors-and-Debris#the-loophole-error). |
| `empty_door` | Door X has no blocks. Select some with the Zone Wand, then /hs zones add door X | A door exists but has no blocks. The commands remove a door when its last block goes, so this comes from map data edited outside the game. | Select blocks and run `/hs zones add door <door>`, or run `/hs zones remove door <door>`. |
| `door_not_between_zones` | Door X must stand between two rooms, but it borders none | No room comes within 2 blocks of the door's blocks. | Draw the rooms on each side so they reach within 2 blocks of the door. |
| `door_not_between_zones` | Door X must stand between two rooms, but it borders only A | Only one room comes within 2 blocks of the door. | Draw or extend the room on the other side. |
| `window_too_large` | Window X is WxH, over the WxH limit | The window is bigger than `windows.max_width` by `windows.max_height`. New windows can't be too big, so this happens after the limits are lowered, or in a map from a server with bigger limits. | Raise the limits in the [server config](Configuration), or remove the window and make a smaller one. |
| `window_unknown_zone` | Window X doesn't open into a room. The block just inside it, at (x, y, z), is in no room. Redraw the room behind it or remove the window | The block just inside the window's opening belongs to no room, so the window feeds no room. This usually happens after a room behind the window was cut or redrawn. | Add a box to the room behind the window that covers the position, or remove the window. |

## Warnings

A map with only warnings can still start a game.

| Code | Message | What it means | How to fix it |
|---|---|---|---|
| `split_start_zone` | Start room X has N standing spots players can't walk to from the rest of it. Players won't spawn there; remove the box if it's a mistake | Players spawn only in the largest group of standing spots in a start room. This start room has another group they can't walk to, usually a box drawn past a wall. The position is one of the spots. | Cut the stray box out of the room, or connect the two parts. |
| `closed_door_gap` | Rooms A and B are only joined through a closed door. Zombies can't open it: open it, remove it, or make it a door players buy (/hs zones add door) | The only way between the two rooms is a closed iron door, fence gate, or trapdoor. Zombies don't open those. The position is the closed block. | Open it, remove it, or turn it into a Hellstorm door. See [Doors and Debris](Doors-and-Debris#vanilla-doors-that-arent-hellstorm-doors). |
| `spawn_outside_zone` | Spawn marker isn't inside a room or in front of a window | The marker is outside every room and links to no window, so it never spawns zombies. | Move it into a room, or in front of a window within `windows.link_range` (6 blocks). See [Windows and Spawns](Windows-and-Spawns). |
| `zone_without_spawn` | Room X has no spawn markers | No marker inside the room, and no marker at a window that opens into it. Zombies never spawn in this room. They can still walk in from other rooms. | Place a marker in the room or outside one of its windows, if zombies should come from there. |
| `window_without_spawn` | No spawn marker outside window X (place one within 6.0 blocks of its outer side) | No marker links to this window, so zombies never break in through it. | Place a marker outside the window, within range of its outer side. |
| `mob_too_big_for_window` | Mob profile P (WxH) can't fit through window X (WxH) | The mob in this [mob profile](Mob-Profiles) is wider or taller than the window's opening. One warning appears for each window and profile. That profile never spawns at this window's markers. | Make the window bigger, or accept that this profile won't come through it. |
| `pap_unknown_punch_id` | Source: item is punchable, but its punch_id names no upgrade definition | An item the mod hands out can be put in the [upgrader](Upgrader), but its `punch_id` names no upgrade definition. The upgrader refuses it and hands it back. | Fix the `punch_id`, or add the upgrade definition in a datapack. See [Datapacks](Datapacks). |
| `pap_no_upgrade_path` | Source: item is punchable, but it is not a TacZ gun and has no punch_id | An item that isn't a TacZ gun is marked punchable but has no `punch_id`, so the upgrader has nothing to turn it into. | Give it a `punch_id`, or stop marking it punchable. |

The two upgrader warnings check every item the mod hands out. The message starts with where the item comes from:

| Source in the message | Where the item comes from |
|---|---|
| `upgrade definition <id>` | The result of an upgrade definition. |
| `players.starting_guns` | The starting guns in the [server config](Configuration). |
| `players.starting_items` | The starting items in the server config. |
| `wall-buy` | A wall-buy on the map. The warning has the wall-buy's position. See [Wall-Buys](Wall-Buys). |
| `Mystery Crate pool <id>` | An entry in a [Mystery Crate](Mystery-Crate) pool. |

Hellstorm also writes these upgrader problems to the server log when the server starts and after `/reload`. When an operator logs in, the chat shows how many there are and the first five.

## See how rooms connect

```
/hs map paths
```

This lists every pair of rooms that zombies can move between, and the cell they cross at. It uses the world's real blocks and treats every door nobody has bought as shut. Each line has one of these forms:

| Line | Color | What it means |
|---|---|---|
| `a <-> b: through doorway (x, y, z)` | Green | The rooms connect through a doorway outside both rooms, at that cell. |
| `a <-> b: through (x, y, z) / (x, y, z)` | Green | The rooms' boxes touch, and zombies cross between those two cells. |
| `a <-> b: connected, but no walkable 1x2 crossing (too low, too narrow, or no floor)` | Red | The rooms connect, but a normal zombie, one block wide and two tall, can't walk across. |
| `a <-> b: only through a closed door at (x, y, z)` | Gold | The only way between them is a closed iron door, fence gate, or trapdoor. |

If no rooms connect, the command says `No room connects to another`.

Pairs of rooms joined only by a Hellstorm door don't appear, because a shut door is a wall. A pair that appears and also has a door between them is a loophole.

## Watch zombie paths

The `show_paths` debug rule draws paths in the world:

```
/hs debug show_paths true
```

While you hold the Zone Wand, purple boxes mark the doorway cells zombies use between rooms. During a game, red lines also show each zombie's current path. The rule is saved with the world. Turn it off with `/hs debug show_paths false`. See [Commands](Commands) for the other debug rules.
