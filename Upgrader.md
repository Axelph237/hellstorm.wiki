# Upgrader

The upgrader is called **Dante's Toil** in game, a table with a skull and three candles. A player lays an item on it, the item burns, and an upgraded item takes its place. Its block id is `hellstorm:pap_machine`, and its commands are under `/hs upgrader`.

Place **Dante's Toil** from the creative tab. It's two blocks wide, and its candles give light level 9.

## Cost

Look at the upgrader and run one of these, or use its settings screen (see [Configuration](Configuration#machine-settings)):

| Command | What it does |
|---|---|
| `/hs upgrader cost <points>` | Sets this machine's price. |
| `/hs upgrader cost default` | Uses `pap.default_cost`, 5000 by default. |

An upgrade definition's own `cost` wins over both. The prompt always shows the machine's cost.

## Upgrade an item

The upgrader always needs power.

1. Hold the item and press the use key on the upgrader. It charges you and the item burns on the table for `pap.process_ticks`, 60 ticks (3 seconds).
2. When a bell rings, use it again to take the result, for free. It goes into your main hand if that's empty, or else your inventory.
3. You have `pap.collect_ticks`, 240 ticks (12 seconds). After that the item is lost, and you see "Your upgraded item was lost".

Only the player who put the item in can take it out.

A refused item stays in your hand and costs nothing:

| Message | Why |
|---|---|
| Hold the item you want to upgrade | Your main hand is empty. |
| This item can't go in Dante's Toil | The item isn't punchable. |
| This item's upgrade doesn't exist | Its `punch_id` names no loaded upgrade definition. |
| This item has no upgrade | It's punchable, has no `punch_id`, and isn't a TacZ gun. |
| This weapon is fully upgraded | The gun is at `pap.max_tier`. |
| This item's upgrade isn't installed | The result item or gun isn't installed. |
| The machine is busy | Someone else's item is on the table. |
| Your item is still being upgraded | Your item is still burning. |
| The power must be on | The power is off. |

## What can be upgraded

An item is punchable when its NBT has `pap.punchable` set. Guns from wall-buys, the Mystery Crate, and the starting loadout are punchable already, unless a crate pool entry sets `"punchable": false`.

| `pap` key | Meaning |
|---|---|
| `punchable` | `1b` lets the upgrader take the item. |
| `punch_id` | An upgrade definition id. When present, it replaces the default gun upgrade and the tier limit. |
| `tier` | How many default upgrades the gun has had. |
| `damage_multiplier`, `magazine_multiplier`, `rpm_multiplier` | The gun's stat multipliers. |

The upgrader writes `tier` and the multipliers itself. To make any item punchable, give it the NBT. To sell it, see [Wall-Buys](Wall-Buys#punchable-items).

```
/give @s minecraft:iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}
```

## The default gun upgrade

A TacZ gun with no `punch_id` gets one tier of the default upgrade:

| Change | Setting | Default |
|---|---|---|
| Damage | `pap.damage_multiplier` | ×2 |
| Magazine size and reserve | `pap.magazine_multiplier` | ×1.5 |
| Fire rate | `pap.rpm_multiplier` | ×1.2 |

The gun comes out full, named "Upgraded" plus its name. It can be upgraded `pap.max_tier` times, once by default, and each tier multiplies again. The multipliers stack with perks such as Hellfire. Refilling an upgraded gun at a wall-buy costs its upgraded ammo cost, 4500 by default.

## Upgrade definitions

To upgrade an item that isn't a TacZ gun, or turn a gun into something else, add an entry to an upgrade file in `data/<namespace>/hellstorm/punch/` and put its id in the item's `pap.punch_id`. The mod ships `hellstorm:iron_sword`, which turns an iron sword into a diamond sword with Sharpness III for 2500 points:

```json
{
  "iron_sword": {
    "item-id": "minecraft:diamond_sword",
    "nbt": { "Enchantments": [ { "id": "minecraft:sharpness", "lvl": 3 } ] },
    "name": "item.hellstorm.punch.iron_sword",
    "cost": 2500
  }
}
```

See [Datapacks](Datapacks#upgrades) for every field and for chaining upgrades. An upgrade file's `defaults` can also change every upgraded gun of one class, such as every pistol. See [Gun class defaults](Datapacks#gun-class-defaults).

At server start and after `/reload`, Hellstorm checks every punchable item the mod hands out for a missing definition or upgrade. It also checks every upgrade file for bad entries, results that aren't installed, and unknown gun classes. It logs problems, shows operators a summary when they join, and `/hs map validate` lists them as warnings. See [Validating Maps](Validating-Maps).

Other settings are in the [server config](Configuration). Putting an item in sends the `upgrader_used` script event. See [Game Events](Game-Events).
