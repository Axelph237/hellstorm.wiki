Hellstorm can generate a map from rooms you build. You build rooms once, save them into a **room pack**, and every world made from the pack gets a different map, always playable, the same one again for the same seed.

## The two world types

On the Create New World screen, under World Type:

- **Map Workshop** is where you build rooms. It starts with a row of brick rooms and a hallway on a stone platform, each ready to save, and gives you the map maker's kit the first time you join.
- **Zombies Map** generates a map from room packs when the world is first made. Its **Customize** button picks which packs. With none ticked, every pack is used.

Packs live in `hellstorm/maps/` in your game folder (the server folder on a server), next to [map packs](Map-Packs). A pack someone shares with you goes there too, as a folder or a zip.

## Building a room

A room is a box of blocks: walls, floor, anything. Inside it, mark where things go with these blocks, all in the creative tab:

| Block | What it does |
| --- | --- |
| **Room Connector** | Marks an opening where another room can join. Fill the doorway with them, facing out of the room (place them looking out). |
| **Wall-Buy Placeholder** | Becomes a wall-buy, its gun chosen by the pack's rules. Faces where you stood. |
| **Vending Machine Placeholder** | Becomes a vending machine, its drink chosen by the pack's rules. |
| **Mystery Crate Placeholder** | Becomes a place the Mystery Crate can be. |
| **Upgrader Placeholder** | Becomes the upgrader. |
| **Power Switch Placeholder** | Becomes the power switch. |
| **Room Block** | Saves the room. |

Draw the room's zone with the [Zone Wand](Building-Rooms) as usual, and put in its [spawn markers and windows](Windows-and-Spawns). Machines you place directly, rather than placeholders, are saved with their settings.

**Connectors.** Touching connectors that face the same way and have the same settings are one opening. Use one as an op in creative to set:

- **Joined, it becomes**: a door to buy, or open. Where two rooms meet, the opening is a door if either side says so.
- **Group**: openings only join their own group, so a narrow `vent` never joins a `hall`. Blank fits any opening of the same size.

Two openings join when they're the same size and face each other. An opening nothing joins is walled up with the pack's seal block.

**Saving.** Place a Room Block near the room and use it. Set the pack, the room's name, its **tags** (such as `start`, `hallway`, `pack_a_punch`), its **weight** (how often it's picked; 0 means only when a rule needs it), **at most** how many a map has, and its box: **offset** from the Room Block and **size**, three numbers each. The box is outlined. **Done** saves the room, or says what's wrong. To save every room near you at once, run `/hs map saverooms`. A room needs at least one connector, each on the side it faces out of.

## The pack

```
hellstorm/maps/<pack>/
  pack.json         its name
  generation.json   its rules
  rooms/<room>.json and rooms/<room>.nbt, one pair per room
  datapack/         a datapack installed into worlds made from it: scripts, mob profiles, crate pools, ...
```

A new pack gets default rules. The workshop pack gets rules for its boilerplate.

## generation.json

```json
{
  "rooms": {"min": 10, "max": 16},
  "start": "start",
  "tags": [
    {"tag": "pack_a_punch", "min": 1, "max": 1, "depth": {"min": 4}},
    {"tag": "power", "min": 1, "max": 1, "depth": {"min": 1, "max": 4}}
  ],
  "features": {
    "vending_machine": {"count": {"min": 3, "max": 4}, "unique": true,
                        "pool": [{"item": "hellstorm:vigoraid"}, {"item": "hellstorm:load_up"}, {"item": "hellstorm:hellfire"}]},
    "wall_buy": {"pool": [{"item": "tacz:glock_17", "depth": {"max": 1}}, {"item": "tacz:ak47", "depth": {"min": 3}, "cost": 1400}]},
    "mystery_box": {"count": {"min": 2, "max": 3}, "depth": {"min": 1}}
  },
  "doors": {"base_cost": 750, "cost_per_depth": 250, "block": "minecraft:oak_planks", "power_from_depth": 6},
  "seal": "minecraft:bricks"
}
```

**Depth** is how many rooms a room is from the start room.

| Key | Default | What it does |
| --- | --- | --- |
| `rooms` | 8 to 14 | How many rooms a map has. |
| `start` | `start` | The tag of the room every map starts from. A map has one. |
| `tags` | none | Per tag: at least `min` and at most `max` rooms with it, each at a depth in `depth`. One upgrader room in a map is `"min": 1, "max": 1`, however many rooms you tag `pack_a_punch`. |
| `features` | every placeholder | Per placeholder (`wall_buy`, `vending_machine`, `mystery_box`, `upgrader`, `power_switch`): how many become machines (`count`; without it, all of them), at which depths, and what they're set to (`pool`, picked by `weight`; `unique` uses each entry once). A pool `item` is written as `/give` takes it. For a wall-buy, an id that isn't an item is a TacZ gun. |
| `doors` | 750, +250 per depth | What a door between rooms costs, what it's built of, and from which depth it needs the power. |
| `seal` | bricks | What walls up an opening nothing joined. |

Rules a map can't meet with your rooms (an upgrader at depth 4 when no room reaches that far) are reported when you generate.

## Generating

- **A world.** Make a Zombies Map world. The map is built at 0, 64, 0 from the world's seed when the world is first made, and you spawn in its start room. It never changes after that, even if the pack does.
- **Anywhere.** `/hs map generate <packs> [<seed>] [replace]` builds one where you stand. `<packs>` is pack names joined with `+`, or `all`. Without a seed it picks one and tells you, so you can make the same map again. It won't run during a game, or over a map unless you add `replace`.

Either way each pack's datapack is installed into the world's `datapacks/` and the server reloads.

When several packs are used, all their rooms can appear, and the first pack's rules decide the map.

## Always playable

Every room is reached from the start, the tag and feature rules are met or another layout is tried, and the map is [validated](Validating-Maps) like any other. Generated maps are in [play mode](Map-Packs).

Maps are on one floor for now, and the generated world is void around them.
