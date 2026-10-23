# Mystery Crate

The Mystery Crate is a charred wooden crate that gives out random guns. A player pays to roll it and gets a random gun or item. A map can have several crate locations. In each game the crate sits at one of them, and it moves to another after some rolls.

## Place crate locations

1. Take a **Mystery Crate** (`hellstorm:mystery_crate`) from the Hellstorm Map Tools creative tab.
2. Place it at a spot where the crate can appear. The crate is two blocks wide. It faces you, with its long side across your view. The second half goes toward the side of the clicked block you aimed at, or the other way if there's no room.
3. Repeat for every other spot.

Either half works the same. Breaking one half removes the other. The crate can't be broken outside creative mode and drops nothing.

Outside a game, every location shows a closed crate. When a game's lobby opens, the crate picks one location at random. The other locations vanish in a puff of smoke, and players can walk through where they stood. When the game ends, every location shows again.

## Set a location's pool and cost

Each location has its own pool and cost. The commands act on the crate you're looking at, within 8 blocks, and need operator permission.

| Command | What it does |
|---|---|
| `/hs box pool <id>` | Sets which pool this location rolls from. The pool must be loaded. The default is `hellstorm:default`. |
| `/hs box cost <points>` | Sets this location's price, 0 or more. |
| `/hs box cost default` | Goes back to the game's `box.cost`, 950 by default. |
| `/hs box describe` | Shows the location's settings in chat. |

You can also use the crate outside a game, in creative mode, with operator permission. Its settings screen has a **Pool** choice listing the loaded pools and a **Cost** field. Leave **Cost** empty to use the default.

## Box pools

A pool is a datapack file at `data/<namespace>/hellstorm/box_pools/<name>.json`. Its id is `<namespace>:<name>`. Pools reload with `/reload`. A file with errors is logged and skipped.

| Field | Default | Meaning |
|---|---|---|
| `include_all_tacz_guns` | `false` | Adds every installed TacZ gun at weight 1. |
| `exclude_wall_buys` | `false` | Removes every item the map's wall-buys sell. |
| `entries` | none | A list of `{ "item": <item>, "weight": <n> }`. `weight` defaults to 1. An entry for an item already in the pool replaces it. |
| `overrides` | none | A map from a gun id or item id to `{ "weight": <n> }`. It applies to every pool item with that id. Weight 0 removes the item. |

An `item` is either a TacZ gun or any item:

```json
{ "tacz_gun": "tacz:m249" }
{ "item": "minecraft:golden_apple", "count": 2 }
```

A gun can add `"unlimited_ammo": true`. Guns from the crate can be upgraded unless the entry sets `"punchable": false`. Another item can carry `"nbt"`. See [Datapacks](Datapacks).

The shipped pool, `hellstorm:default`, is every TacZ gun minus the map's wall-buy guns:

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true
}
```

A pool that adds a heavier machine gun and removes a pistol:

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true,
  "entries": [ { "item": { "tacz_gun": "tacz:m249" }, "weight": 2 } ],
  "overrides": { "tacz:glock_17": { "weight": 0 } }
}
```

A game builds each pool the first time a player rolls from it, and keeps it for the rest of the game. It sees the wall-buys as they are set when play begins.

## Roll the crate

1. Look at the crate. The prompt shows "Mystery Crate" and the price.
2. Use it: right-click or press the use key (O by default). The roll is charged, the lid opens, and guns rise out of the crate, flicking past until one settles. The roll takes `box.roll_ticks`, 80 ticks (4 seconds).
3. The result hangs over the crate for `box.collect_ticks`, 240 ticks (12 seconds). Use the crate again to take it. Taking it is free.
4. If nobody takes it in time, it bursts into smoke and the lid closes.

Taking a gun follows the weapon-slot rule. At the gun limit it replaces the gun in your hand. If you aren't holding a gun then, you're told to hold the one you want to swap, and you can try again until the time runs out. See [Wall-Buys](Wall-Buys#weapon-slots).

The crate never gives you an item you already carry. If nothing new is left in the pool, your points come back and you see "The Mystery Crate has nothing new for you". The crate doesn't need power.

Other refusals:

| Message | Why |
|---|---|
| The Mystery Crate isn't here | This location doesn't have the crate this game. |
| The Mystery Crate is in use | Someone is rolling, or the lid is closing. |
| That's someone else's | The result belongs to the player who rolled. |
| The Mystery Crate is empty | The pool has nothing in it for this map. |

## When the crate moves

After a location has given out `box.min_uses_before_move` results (4 by default), each roll there has a `box.move_chance` (15%) chance to move the crate instead. When it moves:

1. The player who rolled gets their points back.
2. The gun and then the crate go up in smoke, with a laugh and wailing at the old spot.
3. Everyone sees "The Mystery Crate moved".
4. The crate appears at another location, picked at random, and the count starts over.

The crate never moves from a map's only location, and never during a Fire Sale.

## Fire Sale

The Fire Sale power-up lasts 30 seconds. While it runs, every crate location opens and a roll costs `box.fire_sale_cost`, 10 points. When it ends, every location except the crate's own closes once it is idle. A location still offering a result closes after the result is taken or expires. See [Gameplay](Gameplay#power-ups).

## Settings

These are game settings. Change them in the server config or a map's own settings. See [Configuration](Configuration).

| Setting | Default | Meaning |
|---|---|---|
| `box.cost` | 950 | Price of a roll, unless the location sets its own. |
| `box.fire_sale_cost` | 10 | Price of a roll during a Fire Sale. |
| `box.roll_ticks` | 80 | How long a roll lasts. |
| `box.collect_ticks` | 240 | How long the roller has to take the result. |
| `box.min_uses_before_move` | 4 | Results a location gives before the crate can move. |
| `box.move_chance` | 0.15 | Chance per roll, after that, that the crate moves. |

## Scripts

A result appearing sends `mystery_box_opened`, and a move sends `mystery_box_moved`. See [Game Events](Game-Events).
