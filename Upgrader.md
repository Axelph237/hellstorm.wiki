# Upgrader

The upgrader is Hellstorm's weapon upgrade machine. Players see it as **Dante's Toil**: a table with a skull and three lit candles. A player lays the item they're holding on it, the item burns, and an upgraded item takes its place. Its block id is `hellstorm:pap_machine`, and its commands are under `/hs upgrader`.

## Place the upgrader

1. Take **Dante's Toil** (`hellstorm:pap_machine`) from the Hellstorm Map Tools creative tab.
2. Place it. It's two blocks wide and faces you, with its long side across your view. The second half goes toward the side of the clicked block you aimed at, or the other way if there's no room.

Either half works the same. Breaking one half removes the other. The candles give off light level 9. It can't be broken outside creative mode and drops nothing.

## Set the cost

| Command | What it does |
|---|---|
| `/hs upgrader cost <points>` | Sets this machine's price, 0 or more. |
| `/hs upgrader cost default` | Goes back to the game's `pap.default_cost`, 5000 by default. |

The command acts on the upgrader you're looking at, within 8 blocks, and needs operator permission. You can also use the machine outside a game, in creative mode, with operator permission, to open its settings screen. Leave **Cost** empty to use the default.

An upgrade definition can set its own price, which wins over both. The order is the definition's `cost`, then the machine's cost, then `pap.default_cost`. The prompt always shows the machine's cost.

## Upgrade an item

The upgrader always needs power.

1. Hold the item in your main hand and look at the upgrader. The prompt shows "Dante's Toil" and the price.
2. Use it. The price is charged, and one item leaves your hand and lies on the table. It burns for `pap.process_ticks`, 60 ticks (3 seconds).
3. The fire goes out and a bell rings. Use the upgrader again to take the result. Taking it is free. It goes into your main hand if that's empty, or else into your inventory.
4. You have `pap.collect_ticks`, 240 ticks (12 seconds). After that the item is lost, and you see "Your upgraded item was lost".

Only the player who put the item in can take it. Anyone else gets "The machine is busy". If you use it while your item burns, you see "Your item is still being upgraded".

A refused item stays in your hand and costs nothing:

| Message | Why |
|---|---|
| Hold the item you want to upgrade | Your main hand is empty. |
| This item can't go in Dante's Toil | The item isn't punchable. |
| This item's upgrade doesn't exist | Its `punch_id` names no loaded upgrade definition. |
| This item has no upgrade | It's punchable but has no `punch_id`, and it isn't a TacZ gun. |
| This weapon is fully upgraded | The gun has reached `pap.max_tier`. |
| This item's upgrade isn't installed | The definition's result item or gun isn't installed. |
| The machine is busy | Someone else's item is on the table. |
| The power must be on | The power is off. |

## What can be upgraded

An item can go in only when its NBT has a `pap` compound with `punchable` set. These are punchable already:

- every TacZ gun a wall-buy sells
- every TacZ gun from the Mystery Crate, unless its pool entry sets `"punchable": false`
- the starting guns

The `pap` compound:

| Key | Meaning |
|---|---|
| `punchable` | `1b` lets the upgrader take the item. |
| `punch_id` | The id of an upgrade definition. When present, it wins over the default gun upgrade and the tier limit. |
| `tier` | How many default upgrades a gun has had. Written by the upgrader. |
| `damage_multiplier`, `magazine_multiplier`, `rpm_multiplier` | The gun's stat multipliers. Written by the upgrader. A definition's result can carry them too. |

To make any item punchable, give it the NBT:

```
/give @s minecraft:iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}
```

To sell it, see [Wall-Buys](Wall-Buys#punchable-items).

## The default upgrade for TacZ guns

A TacZ gun with no `punch_id` gets the default upgrade. Each upgrade adds one tier and:

| Change | Setting | Default |
|---|---|---|
| Damage | `pap.damage_multiplier` | ×2 |
| Magazine size and reserve | `pap.magazine_multiplier` | ×1.5 |
| Fire rate | `pap.rpm_multiplier` | ×1.2 |

The gun comes out with full ammo, named "Upgraded" and the gun's name. A gun can be upgraded `pap.max_tier` times, once by default. With a higher limit, each tier multiplies again. These multipliers stack with perks such as Hellfire.

Refilling an upgraded gun at a wall-buy costs the wall-buy's upgraded ammo cost, 4500 by default.

## Upgrade definitions

To upgrade an item that isn't a TacZ gun, or to turn a gun into something else, write an upgrade definition. It is a datapack file at `data/<namespace>/hellstorm/punch/<name>.json`, and its id is `<namespace>:<name>`. Put that id in the item's `pap.punch_id`.

| Field | Required | Meaning |
|---|---|---|
| `result` | Yes | What the item becomes: a TacZ gun (`{ "tacz_gun": "..." }`) or any item (`{ "item": "...", "count": ..., "nbt": {...} }`). |
| `name` | No | A lang key for the result's name. |
| `cost` | No | The price of this upgrade. Without it, the machine's cost. |
| `carry_over` | No | `{ "ammo": true, "attachments": true }` copies the old gun's ammo or attachments onto the new one. Both default to false, and both apply only when the item and the result are TacZ guns. |

The mod ships one, `hellstorm:iron_sword`. It turns an iron sword into a diamond sword with Sharpness III, named "Upgraded Sword", for 2500 points:

```json
{
  "result": {
    "item": "minecraft:diamond_sword",
    "nbt": { "Enchantments": [ { "id": "minecraft:sharpness", "lvl": 3 } ] }
  },
  "name": "item.hellstorm.punch.iron_sword",
  "cost": 2500
}
```

For a second upgrade, give an item result its own `pap` NBT with another `punch_id`. A `tacz_gun` result can't carry NBT, but it is punchable unless it sets `"punchable": false`, so it can take the default gun upgrade afterward.

Definitions reload with `/reload`. To override a shipped definition, reuse its id. A file with errors is logged and skipped.

## Checks before play

At server start and after `/reload`, the server checks every punchable item the mod hands out: definition results, the starting loadout, the map's wall-buys, and the crate pools. It flags a `punch_id` with no definition, and a punchable item with no upgrade. Problems go to the server log, and operators get a summary in chat when they join. `/hs map validate` lists them as warnings, which don't stop a game. See [Validating Maps](Validating-Maps).

## Settings

These are game settings. See [Configuration](Configuration).

| Setting | Default | Meaning |
|---|---|---|
| `pap.default_cost` | 5000 | Price, unless the machine or the definition sets one. |
| `pap.process_ticks` | 60 | How long the item burns. |
| `pap.collect_ticks` | 240 | How long the owner has to take the result. |
| `pap.max_tier` | 1 | How many times a TacZ gun can take the default upgrade. |
| `pap.damage_multiplier` | 2.0 | Damage multiplier per tier. |
| `pap.magazine_multiplier` | 1.5 | Magazine and reserve multiplier per tier. |
| `pap.rpm_multiplier` | 1.2 | Fire rate multiplier per tier. |

## Scripts

Putting an item in sends `upgrader_used`, with the player and the gun id or item id. See [Game Events](Game-Events).
