# Mystery Crate

The Mystery Crate gives a random gun or item for points. A map can have several crate locations. Each game, the crate sits at one of them and moves to another after some rolls.

## Place crate locations

Place a **Mystery Crate** (`hellstorm:mystery_crate`) at each spot where the crate can appear. It's two blocks wide.

Outside a game, every location shows a closed crate. When a game's lobby opens, the crate picks one location at random. The others vanish in a puff of smoke, and players can walk through where they stood. They come back when the game ends.

## Set a location's pool and cost

Each location has its own pool and cost. Look at the crate and run one of these, or use its settings screen (see [Configuration](Configuration#machine-settings)):

| Command | What it does |
|---|---|
| `/hs box pool <id>` | Sets the pool this location rolls from. Default `hellstorm:default`. |
| `/hs box cost <points>` | Sets this location's price. |
| `/hs box cost default` | Uses `box.cost`, 950 by default. |
| `/hs box describe` | Shows the location's settings. |

## Pools

A pool is a datapack file at `data/<namespace>/hellstorm/box_pools/<name>.json` that lists what the crate can give, by weight. The shipped pool, `hellstorm:default`, is every installed TacZ gun except the ones the map's wall-buys sell:

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true
}
```

This pool adds weight to the M249 and removes the Glock:

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true,
  "entries": [ { "item": { "tacz_gun": "tacz:m249" }, "weight": 2 } ],
  "overrides": { "tacz:glock_17": { "weight": 0 } }
}
```

Guns from the crate can be upgraded unless their entry sets `"punchable": false`. A game builds each pool on its first roll, using the wall-buys as they are when play begins, and keeps it for the rest of the game. See [Datapacks](Datapacks#mystery-crate-pools) for every field.

## Roll the crate

1. Look at the crate and press the use key. The prompt shows the price.
2. The crate charges you, opens, and cycles guns for `box.roll_ticks`, 80 ticks (4 seconds).
3. The result hangs over the crate for `box.collect_ticks`, 240 ticks (12 seconds). Use the crate again to take it, for free. If nobody takes it, it bursts into smoke.

Taking a gun follows the [weapon-slot rule](Wall-Buys#weapon-slots). If you're at the limit and not holding a gun, you're asked to hold one, and can try again until time runs out.

The crate never gives you an item you already carry. If nothing new is left in the pool, you get your points back and see "The Mystery Crate has nothing new for you". The crate doesn't need power.

| Message | Why |
|---|---|
| The Mystery Crate isn't here | The crate is at another location this game. |
| The Mystery Crate is in use | Someone is rolling, or the lid is closing. |
| That's someone else's | Only the player who rolled can take the result. |
| The Mystery Crate is empty | The pool has nothing for this map. |

## When the crate moves

After a location has given `box.min_uses_before_move` results (4 by default), each roll there has a `box.move_chance` (15%) chance to move the crate instead. The roller gets their points back, the crate goes up in smoke with a laugh, everyone sees "The Mystery Crate moved", and the crate appears at another random location.

The crate never moves from a map's only location, or during a Fire Sale.

## Fire Sale

For the 30 seconds of the Fire Sale power-up, every crate location opens and a roll costs `box.fire_sale_cost`, 10 points. When it ends, every location except the crate's own closes once it is idle. See [Gameplay](Gameplay#power-ups).

The crate's other settings are in the [server config](Configuration). A result appearing sends the `mystery_box_opened` script event, and a move sends `mystery_box_moved`. See [Game Events](Game-Events).
