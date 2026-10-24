# Validating maps

```
/hs map validate
```

The validator checks the map in your dimension against the world's real blocks. Errors stop a game from starting. Warnings don't.

The chat shows `Map is valid`, `Map is valid, with warnings`, or `Unable to validate map`, followed by one `ERROR:` or `WARNING:` line per problem. A problem at a block includes its position, such as `at (3, 64, 9)`. While you hold the Zone Wand, those positions show as red boxes for errors and orange for warnings, until you validate again.

The validator also runs on these commands:

| Command | On an error |
|---|---|
| The first `/hs game join` | The join fails and lists the errors. |
| `/hs game start` | The start fails, lists the errors, and the lobby stays open. |
| `/hs map export <name>` | The export fails, unless you add `force`. See [Map Packs](Map-Packs). |
| `/hs map import <name>` | Nothing is blocked. The chat says whether the map is playable. |

## Errors

| Code | Message | Fix |
|---|---|---|
| `no_zones` | The map has no rooms | Add a room. The validator checks nothing else until you do. See [Building Rooms](Building-Rooms). |
| `empty_zone` | Room X has no boxes | Remove the room or add a box. This only comes from map data edited outside the game. |
| `no_start_zone` | No room is marked as a start room | Run `/hs zones set room <room> start true`. |
| `zone_overlap` | Rooms A and B overlap | Cut the shared space out of one room with `/hs zones cut room <room>`. The position is a corner of the overlap. This only comes from map data edited outside the game. |
| `unreachable_zone` | Room X can't be reached from a start room | Connect it with a doorway or a door. Rooms behind doors count as reachable. Run `/hs map paths` to see connections. |
| `power_switch_locked` | No power switch can be reached without the power | Every switch is behind a door that needs power, so the power never comes on. Move a switch, or make one door free of power. |
| `no_mob_for_round` | No mob profile can spawn in round N | Every profile allowed in that round has weight 0, is outside its `min_round`/`max_round`, or is broken, so the round would never end. Fix the [mob profiles](Mob-Profiles). |
| `empty_door` | Door X has no blocks | Add blocks with `/hs zones add door <door>`, or remove the door. This only comes from map data edited outside the game. |
| `door_not_between_zones` | Door X must stand between two rooms, but it borders none, or borders only A | Draw or extend rooms so one on each side comes within 2 blocks of the door. |
| `window_too_large` | Window X is WxH, over the WxH limit | The limits were lowered, or the map came from a server with higher ones. Raise `windows.max_width` and `windows.max_height`, or rebuild the window smaller. |
| `window_unknown_zone` | Window X doesn't open into a room | The block just inside the window is in no room, usually after a cut or redraw. Add a box covering the position, or remove the window. |

## Warnings

| Code | Message | Fix |
|---|---|---|
| `loophole` | Loophole found between A and B at (x, y, z) | The rooms are joined without their door. Close the gap at the position, raise a low wall to two blocks, or put a door in the second opening. See [Doors and Debris](Doors-and-Debris#the-loophole-warning). |
| `split_start_zone` | Start room X has N standing spots players can't walk to from the rest of it | Players spawn only in the largest group of spots. Cut the stray box, usually drawn past a wall, or connect the parts. |
| `closed_door_gap` | Rooms A and B are only joined through a closed door | The only way through is a closed iron door, fence gate, or trapdoor, which zombies can't open. Open it, remove it, or make it a Hellstorm door. See [Doors and Debris](Doors-and-Debris#vanilla-doors-that-arent-hellstorm-doors). |
| `spawn_outside_zone` | Spawn marker isn't inside a room or in front of a window | Move it into a room, or within 6 blocks in front of a window. See [Windows and Spawns](Windows-and-Spawns). |
| `zone_without_spawn` | Room X has no spawn markers | Zombies can still walk in from other rooms. Place a marker inside or outside one of its windows if zombies should come from here. |
| `window_without_spawn` | No spawn marker outside window X | Place a marker within range of the window's outer side. |
| `mob_too_big_for_window` | Mob profile P (WxH) can't fit through window X (WxH) | That [profile](Mob-Profiles) never spawns at this window. Enlarge the window or accept it. |
| `pap_unknown_punch_id` | Source: item is punchable, but its punch_id names no upgrade definition | The [upgrader](Upgrader) refuses the item. Fix the `punch_id` or add the definition. See [Datapacks](Datapacks). |
| `pap_no_upgrade_path` | Source: item is punchable, but it is not a TacZ gun and has no punch_id | Give it a `punch_id`, or stop marking it punchable. |
| `pap_bad_entry` | upgrade file F, "K": ... | An entry in an upgrade file was skipped: bad JSON, a bad id, a bad `method`, bad NBT, or no `item-id`. Fix the entry. See [Datapacks](Datapacks#upgrades). |
| `pap_missing_result` | upgrade definition ID: its item-id X is not an installed item or TacZ gun | The upgrader refuses items with this `punch_id`. Fix the id, or install the mod or gun pack. |
| `pap_unknown_gun_class` | upgrade defaults: "C" is not the class of any installed TacZ gun (they are ...) | No gun gets this default. Use one of the listed classes. |
| `feature_outside_room` | The power switch or upgrader at (x, y, z) isn't in or beside a room | Move it into a room, or draw a room around it. |
| `mob_profile_broken` | Mob profile P can't spawn: it ... | Its entity is missing, its `nbt` doesn't parse, or it isn't a mob. The game never picks it. |
| `wave_override_unspawnable` | Wave event E names mob profile P, which isn't loaded or can't spawn | That round falls back to the usual zombies if none of its profiles can spawn. |
| `box_pool_empty` | Mystery Crate pool X has nothing to give | It sets neither `include_all_tacz_guns` nor entries, or every gun in it is a wall-buy. The crate refuses every roll. |
| `feature_config` | The machine at (x, y, z): ... | Its settings no longer pass their own checks, such as a wall-buy for a gun that isn't installed. Set it again. |
| `bad_data_file` | Bad <kind> <id>: ... | A datapack file the last `/reload` skipped. Fix it and `/reload`. |

The first two upgrader warnings check every item the mod hands out. "Source" is one of `upgrade definition <id>`, `players.starting_guns`, `players.starting_items`, `wall-buy` (with its position), or `Mystery Crate pool <id>`. The server also logs these at startup and after `/reload`, and operators see a count and the first five when they log in.

## See how rooms connect

`/hs map paths` lists every pair of rooms that connect, treating unbought doors as shut.

| Line | Color | Meaning |
|---|---|---|
| `a <-> b: through (x, y, z)` | Green | Connected. A walker first crosses into the other room at that cell. |
| `a <-> b: only through a closed door at (x, y, z)` | Gold | Only a closed iron door, fence gate, or trapdoor joins them. |

Rooms joined only by a Hellstorm door don't appear. A listed pair that also has a door between them is a loophole. With no connections, the command says `No room connects to another`.

## Watch zombie paths

`/hs debug show_paths true` turns on path drawing, saved with the world. While you hold the Zone Wand, purple boxes mark where rooms connect, one cell for each pair. During a game, red lines show each zombie's path: to you, or to a point on the way when you're far off. Turn it off with `/hs debug show_paths false`.
