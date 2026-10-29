# Datapacks

Zombies, power-ups, special rounds, crate pools, upgrades, gun balance, purchase defaults, and scripts all come from datapack files. A datapack can add its own or replace the mod's.

## Folders

Every Hellstorm file lives under `data/<namespace>/hellstorm/`:

| Folder | Each file is | Details |
| --- | --- | --- |
| `mob_profiles/` | A kind of zombie. | [Mob Profiles](Mob-Profiles) |
| `powerups/` | A power-up that zombies can drop. | [Power-ups](#power-ups) |
| `wave_events/` | A special round, such as the hounds. | [Wave events](#wave-events) |
| `box_pools/` | What a Mystery Crate can give. | [Mystery Crate pools](#mystery-crate-pools) |
| `punch/` | What an item becomes in Dante's Toil. | [Upgrades](#upgrades) |
| `gun_balance/` | Damage and reserve ammo for one TacZ gun. | [Gun balance](#gun-balance) |
| `gun_purchases/` | What a machine starts with when it's set to sell one TacZ gun. | [Purchase defaults](#purchase-defaults) |
| `item_purchases/` | The same for one item that isn't a TacZ gun. | [Purchase defaults](#purchase-defaults) |
| `scripts/` | A Lua script (`.lua`). | [Scripting](Scripting) |
| `events/` | An event def that binds a game event to a script function. | [Scripting](Scripting) |

For Minecraft 1.20.1, `pack.mcmeta` uses `pack_format` 15:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "My map's Hellstorm content"
  }
}
```

To ship a datapack with a map, name its folder `datapacks/<map name>`. `/hs map export` then puts it in the map pack. See [Map Packs](Map-Packs).

## Ids and overriding

A file's id is its namespace and its path under the kind's folder, without `.json`. `data/mymap/hellstorm/mob_profiles/bosses/ogre.json` is `mymap:bosses/ogre`. Gun balance and purchase default files are the exception, because their id must be the gun's or the item's id. Upgrade files are the other exception: one file holds many upgrades, each with its own id (see [Upgrades](#upgrades)).

To replace one of the mod's files, use the same namespace and path. `data/hellstorm/hellstorm/powerups/nuke.json` replaces the mod's Nuke. When two packs have the same file, the one with the higher priority wins, and `/datapack enable <pack> last` gives a pack the highest. The winning file replaces the other completely. Fields don't merge, so copy every field you want to keep.

A datapack can't delete a file. To turn off a default:

- For a mob profile or a power-up, override it with `"weight": 0`.
- For a wave event, add its id to `wave_events.disabled` in the [server config](Configuration).
- For the Mystery Crate's default pool, override `hellstorm:default`.

## Reload and when changes apply

Run `/reload` after a change. The server log shows a line per kind, such as `Loaded 4 Hellstorm mob profiles`.

| Kind | A change applies |
| --- | --- |
| Mob profiles, power-ups, wave events | From the next game. |
| Mystery Crate pools | From each game's first roll of that pool. |
| Upgrades | At once. |
| Gun balance | Damage at once. Guns already handed out keep their old reserve. |
| Purchase defaults | The next time a machine is set to sell the item, or a wall-buy is placed. |
| Scripts and event defs | From the next game, or after `/hs scripts reload`. |

## Mistakes in a file

Hellstorm logs each problem to the server log with the file's id, such as `Bad mob profile mymap:brute: weight: Value -1 outside of range [0:1000000]`.

| Mistake | Result |
| --- | --- |
| A missing required field, a wrong type, or an unknown name (such as `"ai": "agument"`) | The file is skipped. |
| One bad entry in a list, such as one wave effect or one crate entry | Only that entry is skipped. |
| A number out of range | The file is skipped. |
| A misspelled field name, such as `min_rounds` | The field keeps its default. Nothing is logged. |

In an upgrade file, only the bad entry is skipped and the rest of the file loads. Read the log after every `/reload`, or run `/hs map validate`, which lists every file the last reload skipped.

`/hs map validate` also warns about mob profiles too big for a window and items Dante's Toil would refuse. See [Validating Maps](Validating-Maps).

## Item specs

Crate pools, upgrades, and wall-buys name items with an item spec, in one of three forms.

A TacZ gun, built with full ammo:

```json
{ "tacz_gun": "tacz:ak47", "unlimited_ammo": false, "punchable": true, "nbt": { "GunFireMode": "SEMI" } }
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `tacz_gun` | id | required | The TacZ gun id. |
| `unlimited_ammo` | boolean | `false` | Gives the gun unlimited ammo. |
| `punchable` | boolean | `true` | Lets Dante's Toil upgrade the gun. |
| `nbt` | object | none | NBT merged onto the built gun, as a JSON object. |

Any other item:

```json
{ "item": "minecraft:golden_apple", "count": 2, "nbt": { "display": { "Name": "{\"text\":\"Lunch\"}" } } }
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `item` | id | required | The item id. |
| `count` | integer, 1 to 64 | `1` | How many. |
| `nbt` | object | none | The item's NBT as a JSON object, not an SNBT string. |

JSON numbers become the smallest NBT number type that holds them, so `5` becomes `5b`. `true` and `false` become `1b` and `0b`.

Or one item written as `/give` takes it, as a string: the item id, with SNBT after it if needed. Escape the quotes inside it.

```json
"lrtactical:melee{MeleeWeaponId:\"lrtactical:dagger\"}"
```

An object with `tacz_gun` is a gun spec, even if it also has `item`. If the gun or item isn't installed, the Mystery Crate refunds the roll and Dante's Toil refuses the upgrade.

## Mob profiles

A mob profile names the entity a zombie is and how the game drives it. [Mob Profiles](Mob-Profiles) lists every field and the three profiles the mod ships.

## Power-ups

A power-up drops from a zombie a player kills, and picking it up applies its effect to the whole team.

```json
{
  "name": "Long Double Points",
  "weight": 3,
  "duration_ticks": 1200,
  "item": "minecraft:gold_block",
  "effect": { "type": "double_points" }
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | required | A lang key or plain text. Every player sees it on pickup, and next to the timer of a timed effect. |
| `weight` | integer, 0 to 1,000,000 | `10` | Its share of random drops. 0 never drops at random, but a wave event's `last_kill_drop` can still drop it. |
| `duration_ticks` | integer, 1 to 72,000 | `600` | How long a timed effect lasts. 20 ticks are one second. |
| `item` | item, as `/give` takes it | `minecraft:nether_star` | The item the floating pickup shows, and its timer on the HUD for a timed one, with SNBT after the id if needed, as in `minecraft:paper{CustomModelData:7}`. An unknown item skips the file. |
| `effect` | object | required | `{ "type": "<effect>" }`, with a type from the table below. |

| Effect `type` | Timed | What it does |
| --- | --- | --- |
| `max_ammo` | no | Refills every gun of every player in the game. |
| `insta_kill` | yes | Any hit from a player kills a game zombie. |
| `double_points` | yes | Doubles points for hits, kills, and repairs, but not bonuses. |
| `nuke` | no | Kills every game zombie with no points or drops, then pays everyone `powerups.nuke_bonus`. |
| `carpenter` | no | Puts every board back on every window, then pays everyone `powerups.carpenter_bonus`. |
| `fire_sale` | yes | Opens every Mystery Crate location at the Fire Sale price. |

Power-ups with the same timed effect share one timer. Picking up the example above while the default Double Points runs restarts that timer for 1,200 ticks.

Drop rates and the per-round cap are in the `[powerups]` section of the [server config](Configuration).

The mod's six power-ups, in `data/hellstorm/hellstorm/powerups/`:

| Id | Shown as | `weight` | `duration_ticks` | `item` |
| --- | --- | --- | --- | --- |
| `hellstorm:max_ammo` | Max Ammo | 10 | | `tacz:ammo_box{Level:2,AmmoId:"tacz:9mm",AmmoCount:1}` (TacZ's diamond ammo box, closed) |
| `hellstorm:insta_kill` | Insta-Kill | 10 | 600 | `minecraft:skeleton_skull` |
| `hellstorm:double_points` | Double Points | 10 | 600 | `minecraft:gold_ingot` |
| `hellstorm:nuke` | Nuke | 6 | | `minecraft:tnt` |
| `hellstorm:carpenter` | Carpenter | 6 | | `minecraft:netherite_axe` |
| `hellstorm:fire_sale` | Fire Sale | 4 | 600 | `minecraft:emerald` |

Each one's `effect` type matches its id.

## Wave events

A wave event makes a round special, with different zombies, more or fewer of them, faster spawns, fog, or a guaranteed drop.

```json
{
  "trigger": { "type": "chance", "chance": 0.1, "from_round": 12 },
  "effects": [
    { "type": "mob_override", "profiles": ["mymap:brute"] },
    { "type": "count", "multiplier": 0.5 },
    { "type": "last_kill_drop", "powerup": "hellstorm:nuke" }
  ]
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `trigger` | object | required | When the event happens. |
| `effects` | list | required | What changes in the round. It can be empty. |
| `announce` | string | none | A lang key or plain text, shown in bold red chat to every player as the round starts. |

### Triggers

| `type` | Fields | When it happens |
| --- | --- | --- |
| `round` | `rounds`, a list of integers from 1 to 1,000,000. Required. | In each listed round. |
| `interval` | `every`, 1 to 1,000,000, required. `start`, 1 to 1,000,000, default 1. `jitter`, 0 to 1,000, default 0. | In round `start`, then every `every` rounds. Each time can move up to `jitter` rounds earlier or later. |
| `chance` | `chance`, 0 to 1, required. `from_round`, 1 to 1,000,000, default 1. | Each round from `from_round`, with this chance. |

At most one wave event happens in a round. A `round` trigger beats an `interval` trigger, which beats a `chance` trigger. Chances are rolled only when nothing else matched, and ties go to the lowest id. An interval occurrence that loses to another event is used up, so the interval keeps its rhythm. With `jitter`, each occurrence still comes after the one before it. The game's random seed decides the jitter and the chance rolls.

### Effects

| `type` | Fields | What it does |
| --- | --- | --- |
| `mob_override` | `profiles`, a list of mob profile ids. Required. | Only these profiles spawn, and their `weight`, `min_round`, and `max_round` don't apply, so a weight 0 profile works here. Each spawn picks evenly among the listed profiles that fit the spawn's window. If none fits, that spawn uses the usual profiles. List a profile twice to make it twice as likely. |
| `count` | `multiplier`, 0.01 to 100. Required. | Multiplies the round's zombie count, to at least 1. |
| `spawn_rate` | `multiplier`, 0.01 to 100. Required. | Multiplies how often zombies spawn. |
| `fog` | `density`, 0 to 1. Required. | Fog for every player until the round ends. 0 is none, and 1 leaves a few blocks of sight. |
| `last_kill_drop` | `powerup`, a power-up id. Required. | The round's last zombie drops this power-up, whoever killed it. It comes on top of random drops and ignores the per-round cap. |

Effects of the same type combine. Multipliers multiply, `mob_override` lists join, and the last `fog` or `last_kill_drop` wins.

`wave_events.enabled` in the [server config](Configuration) turns every wave event off, and `wave_events.disabled` lists ids to leave out. A wave event that starts fires the `wave_event_started` [script event](Game-Events#wave_event_started). [Mob Profiles](Mob-Profiles#example-a-torso-round) has a wave event that sends crawlers.

### The hounds round

The mod's one wave event, `hellstorm:hounds`, shows "Something is coming. The hounds are loose."

```json
{
  "trigger": { "type": "interval", "every": 5, "start": 5 },
  "effects": [
    { "type": "mob_override", "profiles": ["hellstorm:hellhound"] },
    { "type": "count", "multiplier": 0.75 },
    { "type": "spawn_rate", "multiplier": 1.5 },
    { "type": "fog", "density": 0.6 },
    { "type": "last_kill_drop", "powerup": "hellstorm:max_ammo" }
  ],
  "announce": "wave.hellstorm.hounds"
}
```

## Mystery Crate pools

A pool lists what a Mystery Crate location can give, by weight. Set a location's pool on its settings screen. New locations use `hellstorm:default`. See [Mystery Crate](Mystery-Crate).

```json
{
  "entries": [
    { "item": { "tacz_gun": "tacz:m870" }, "weight": 3 },
    { "item": { "tacz_gun": "tacz:ak47", "punchable": false }, "weight": 2 },
    { "item": { "tacz_gun": "tacz:rpg7", "unlimited_ammo": true } },
    { "item": { "item": "minecraft:golden_apple", "count": 2 }, "weight": 2 },
    {
      "item": {
        "item": "minecraft:iron_axe",
        "nbt": { "pap": { "punchable": true, "punch_id": "mymap:axe" } }
      },
      "weight": 2
    }
  ]
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `include_all_tacz_guns` | boolean | `false` | Adds every installed TacZ gun at weight 1. |
| `exclude_wall_buys` | boolean | `false` | Removes the map's wall-buy items from the guns `include_all_tacz_guns` added. |
| `entries` | list | empty | Items to add, each `{ "item": <item spec>, "weight": <integer> }`. `weight` is 0 or more, default 1. |
| `overrides` | object | empty | Weights keyed by gun id or item id, such as `{ "tacz:m249": { "weight": 3 } }`. `weight` is required, 0 or more. |

A game builds the pool the first time a player rolls from it, in this order:

1. Every TacZ gun at weight 1, if `include_all_tacz_guns` is `true`.
2. Minus the wall-buy items, if `exclude_wall_buys` is `true`. Guns match by gun id. Other items must match exactly, NBT included. The game reads the wall-buys as they are when play begins.
3. Plus each entry. An entry for an item already in the pool replaces it.
4. Each override sets the weight of every pool item with that id.
5. Items with weight 0 drop out.

A roll never gives the roller an item they already carry. Guns match by gun id, and other items by item id and the spec's NBT. If nothing in the pool is left for them, the roll is refunded.

The mod's pool, `hellstorm:default`, is every TacZ gun except the map's wall-buys. It's also built in, for when no datapack defines it.

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true
}
```

This override makes the M249 three times as likely, takes out the RPG-7, and adds a Totem of Undying. It sets both booleans again, because an override starts from nothing.

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true,
  "entries": [
    { "item": { "item": "minecraft:totem_of_undying" } }
  ],
  "overrides": {
    "tacz:m249": { "weight": 3 },
    "tacz:rpg7": { "weight": 0 }
  }
}
```

## Upgrades

An upgrade definition says what one item becomes in Dante's Toil. See [Upgrader](Upgrader).

An item opts in through the `pap` compound in its NBT:

| `pap` key | Type | What it does |
| --- | --- | --- |
| `punchable` | byte, `1b` | Dante's Toil accepts the item. |
| `punch_id` | string | The upgrade definition to use, such as `mymap:axe`. |

Dante's Toil decides in this order:

1. An item without `pap.punchable` is refused.
2. An item with `pap.punch_id` becomes that upgrade's `item-id`. If no definition has that id, it is refused.
3. A TacZ gun without `punch_id` gets the default upgrade, up to `pap.max_tier` times.
4. Anything else is refused.

An upgrade file sits anywhere in `punch/`, under any name, and holds any number of upgrades. Every file is loaded. Each key is an upgrade id, except `defaults`:

```json
{
  "axe_mk2": {
    "item-id": "minecraft:netherite_axe",
    "nbt": { "Enchantments": [ { "id": "minecraft:sharpness", "lvl": 5 } ] },
    "name": "Upgraded Axe",
    "cost": 3000
  },
  "ak_tier2": {
    "item-id": "tacz:ak47",
    "nbt": "{pap:{punch_id:\"mymap:ak_tier3\",damage_multiplier:2.0d}}",
    "carry-over": { "attachments": true }
  },
  "ak_tier3": {
    "item-id": "tacz:ak47",
    "nbt": { "pap": { "damage_multiplier": 4.0 }, "display": { "Lore": ["{\"text\":\"Hellfire-forged\"}"] } },
    "carry-over": { "ammo": true, "attachments": true }
  },
  "defaults": {
    "pistol": { "nbt": { "display": { "Lore": ["{\"text\":\"Upgraded in hellfire\"}"] } }, "method": "merge" },
    "rifle": { "nbt": { "pap": { "rpm_multiplier": 1.5 } }, "method": "modify" },
    "smg": { "nbt": { "display": {} }, "method": "remove" }
  }
}
```

A key without a colon is in the file's namespace: in `data/mymap/hellstorm/punch/guns.json`, `axe_mk2` is `mymap:axe_mk2`. A key with a colon is the id as written, so a file can override `"hellstorm:iron_sword"` from any namespace. To name an upgrade `defaults`, write it with its namespace.

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `item-id` | id | required | What the item becomes: an item id, or a TacZ gun id. |
| `nbt` | object or SNBT string | none | The result's NBT. A gun gets it merged on. |
| `name` | string | the result's own name | A lang key or plain text for the result's name. |
| `cost` | integer, 0 or more | the machine's cost | The price. Without it, the machine's own cost (set on its settings screen) applies, then `pap.default_cost`. The prompt always shows the machine's cost. |
| `carry-over.ammo` | boolean | `false` | Copies the old gun's ammo. Only when both items are TacZ guns. |
| `carry-over.attachments` | boolean | `false` | Copies the old gun's attachments. Only when both items are TacZ guns. |

A JSON number in `nbt` becomes the smallest NBT number type that holds it, so `5` becomes `5b`. `true` and `false` become `1b` and `0b`. For an exact type, write `nbt` as an SNBT string, such as `"{Damage:5s}"`.

A TacZ gun id comes out as a full gun with ammo. It's punchable unless its `nbt` sets `pap.punchable` to `0b`. Any other item has exactly the given `nbt`.

An item needs the `pap` NBT before anyone can upgrade it. A crate entry can give it, as the iron axe in the pool example above does. A `tacz_gun` spec can carry one in its `nbt`, as in `"nbt": { "pap": { "punch_id": "mymap:ak_tier2" } }`. Without one, a gun gets the default upgrade.

For a second upgrade, put the next `punch_id` in the result's `nbt`, as `ak_tier2` does above. A gun result without a `punch_id` can still get the default upgrade.

### Gun class defaults

`defaults` changes every TacZ gun of a class that gets the default upgrade (a gun with no `punch_id`). It runs after the default upgrade's own changes. The class is the gun's type in TacZ: `pistol`, `smg`, `rifle`, `shotgun`, `sniper`, `mg` or `rpg`, or one a gun pack adds.

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `nbt` | object or SNBT string | `{}` | The NBT to apply to the gun. |
| `method` | `merge`, `modify` or `remove` | `modify` | How to apply it. |

- `merge` adds every given key, and overwrites keys the gun already has. It goes into objects on both sides, so `{ "pap": { "glow": 1 } }` adds one key to the gun's `pap`.
- `modify` overwrites only keys the gun already has, and adds nothing.
- `remove` removes the given keys, and ignores their values. A non-empty object removes keys inside it. Any other value, including `{}`, removes the key itself. `{ "display": {} }` takes off the gun's name.

The default upgrade writes `pap.damage_multiplier`, `pap.magazine_multiplier` and `pap.rpm_multiplier` before a class default runs. A default that sets one replaces the value the default upgrade left there.

When two files name the same upgrade id or gun class, the one from the datapack loaded later wins. Within one datapack, the file whose name sorts later wins. Replacing a file by its path still replaces everything in it.

A bad entry is skipped, and the rest of its file still loads. The upgrade check reports it (see [Validating Maps](Validating-Maps)).

The mod ships one upgrade, `hellstorm:iron_sword`, in `data/hellstorm/hellstorm/punch/iron_sword.json`. It turns an iron sword into a diamond sword with Sharpness III, named "Upgraded Sword", for 2,500 points:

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

The starting iron sword has no `pap` NBT. To try the upgrade, run `/give @s iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}`.

## Gun balance

A gun balance file changes one TacZ gun's damage and reserve ammo. Its id must be the gun's id. The file for `tacz:ak47` is `data/tacz/hellstorm/gun_balance/ak47.json`, and the file for `othermod:rifle` is `data/othermod/hellstorm/gun_balance/rifle.json`.

```json
{
  "damage_multiplier": 1.1,
  "reserve_multiplier": 1.5
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `damage_multiplier` | number, 0.01 to 100 | `1.0` | Multiplies every hit from the gun. |
| `reserve_multiplier` | number, 0 to 100 | `1.0` | Multiplies the reserve ammo. 0 gives no reserve. |

A gun's reserve is its magazine size times `players.reserve_magazines` (4 by default) times `reserve_multiplier`. The damage multiplier applies to every gun with that id, and stacks with upgrades and perks.

A gun with no file plays as TacZ made it. The mod ships files for 50 of TacZ's default guns in `data/tacz/hellstorm/gun_balance/`. To return one of them to TacZ's numbers, override its file with `{}`.

## Purchase defaults

A purchase default says what a wall-buy or vending machine starts with when it's set to sell an item. It applies when you press **Sell held** on the machine's settings screen, and when you place a new wall-buy, which sells the AK-47. Change the machine's settings afterwards as you like. The file only fills them in.

A gun's file is in `gun_purchases/`, and its id must be the gun's id, the one `/hs give` takes. The file for `tacz:ak47` is `data/tacz/hellstorm/gun_purchases/ak47.json`. Any other item's file is in `item_purchases/`, under the item's id. The file for `hellstorm:vigoraid` is `data/hellstorm/hellstorm/item_purchases/vigoraid.json`.

```json
{
  "cost": 1200,
  "repurchase": "refill_ammo",
  "ammo_cost": 600,
  "pap_ammo_cost": 4500
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `cost` | whole number, 0 or more | required | The price. |
| `repurchase` | `refill_ammo`, `top_up`, `duplicate` or `deny` | required | What buying again does. See [Repurchase modes](Wall-Buys#repurchase-modes). `refill_ammo` is for gun files only. |
| `ammo_cost` | whole number, 0 or more | half of `cost` | The refill price. |
| `pap_ammo_cost` | whole number, 0 or more | `4500` | The refill price for an upgraded gun. |

Whether the machine needs the power isn't in the file. Vending machines need it by default and wall-buys don't. A wall-buy placed from a copied item that carries its settings keeps them. An item with no file keeps the machine's current cost when you sell it. Potions have no files, because every potion has the id `minecraft:potion`.

The mod ships files for all 54 guns in TacZ's default gun pack and for the three perk cans. [Wall-Buys](Wall-Buys#default-prices) lists their prices.

## A complete content pack

The examples on this page and on [Mob Profiles](Mob-Profiles) make one datapack. Each file was parsed with Hellstorm's own loaders before it went on these pages.

```
mymap_content/
  pack.mcmeta
  data/
    mymap/hellstorm/
      mob_profiles/skeleton.json
      mob_profiles/brute.json
      mob_profiles/torso.json
      powerups/long_double_points.json
      wave_events/crawlers.json
      wave_events/brutes.json
      box_pools/basement.json
      punch/axe.json
    hellstorm/hellstorm/
      box_pools/default.json
    tacz/hellstorm/
      gun_balance/ak47.json
```
