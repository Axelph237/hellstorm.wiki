# Datapacks

Most of what Hellstorm spawns, drops, and hands out comes from datapack JSON. A datapack can add its own content or replace the mod's. This page lists every kind of file, its folder, and every field.

## Folders

Every Hellstorm file lives under `data/<namespace>/hellstorm/`, in one folder per kind:

| Folder | What each file is | Details |
| --- | --- | --- |
| `mob_profiles/` | A kind of zombie: which mob to spawn and how the game drives it. | [Mob profiles](#mob-profiles), [Mob Profiles](Mob-Profiles) |
| `powerups/` | A power-up that zombies can drop. | [Power-ups](#power-ups) |
| `wave_events/` | A special round, such as the hounds. | [Wave events](#wave-events) |
| `box_pools/` | What a Mystery Crate can give. | [Mystery Crate pools](#mystery-crate-pools) |
| `punch/` | What an item becomes in Dante's Toil. | [Upgrades](#upgrades) |
| `gun_balance/` | Damage and reserve ammo for one TacZ gun. | [Gun balance](#gun-balance) |
| `scripts/` | A Lua script (`.lua`). | [Scripting](Scripting) |
| `events/` | An event def that binds a game event to a script function. | [Scripting](Scripting) |

A datapack is a folder in the world's `datapacks` folder with a `pack.mcmeta` file. For Minecraft 1.20.1, use `pack_format` 15:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "My map's Hellstorm content"
  }
}
```

To ship a datapack with a map, use the folder `datapacks/<map name>`. `/hs map export` puts it in the map pack. See [Map Packs](Map-Packs).

## Ids and overriding

A file's id is its namespace and its path under the kind's folder, without `.json`. `data/mymap/hellstorm/mob_profiles/brute.json` is the mob profile `mymap:brute`. Subfolders become part of the path: `mob_profiles/bosses/ogre.json` is `mymap:bosses/ogre`. Use lowercase names, as Minecraft requires.

Gun balance files are the one exception to choosing your own id. Their id must be the gun's id. See [Gun balance](#gun-balance).

To change one of the mod's files, put a file with the same namespace and path in your datapack. `data/hellstorm/hellstorm/powerups/nuke.json` replaces the mod's Nuke. When two datapacks have the same file, the one with the higher priority wins, and `/datapack enable <pack> last` gives a pack the highest priority. The winning file replaces the other completely. Fields aren't merged, so copy every field you want to keep.

A datapack can't delete one of the mod's files. To turn off a default:

- For a mob profile or a power-up, override it with `"weight": 0`.
- For a wave event, add its id to `wave_events.disabled` in the server config. See [Configuration](Configuration).
- For the Mystery Crate's default pool, override `hellstorm:default`.

## Reload and when changes apply

Run `/reload` after you change a file. The server log then shows a line per kind, such as `Loaded 4 Hellstorm mob profiles`.

| Kind | A change applies |
| --- | --- |
| Mob profiles, power-ups, wave events | From the next game. A game takes its copy when it opens. |
| Mystery Crate pools | From each game's first roll of that pool. |
| Upgrades | At once. |
| Gun balance | Damage changes at once. The reserve is set when a gun is made, so guns already in hand keep their old reserve. |
| Scripts and event defs | From the next game, or after `/hs scripts reload`. |

## When a file has a mistake

Hellstorm logs each problem as an error in the server log, naming the file: `Bad mob profile mymap:brute: weight: Value -1 outside of range [0:1000000]`. How much of the file still loads depends on the mistake:

| Mistake | What happens |
| --- | --- |
| A required field is missing, a field has the wrong type, or a value isn't one of the allowed names (such as `"ai": "agument"`) | The file is skipped. |
| One entry in a list is bad, such as one wave effect or one crate entry | That entry is skipped. The rest of the file loads. |
| A number is out of range | The error is logged, but the file can still load with that value. |
| A field name is misspelled, such as `min_rounds` | The field is ignored and keeps its default. Nothing is logged. |

Upgrade definitions are the exception. Any error skips the whole file. Read the log after every `/reload` and fix each error it reports.

[Validating Maps](Validating-Maps) covers two more checks that `/hs map validate` makes against these files: mob profiles too big for a window, and items that Dante's Toil would refuse.

## Item specs

Mystery Crate pools and upgrades name items with an item spec. An item spec has one of two forms.

A **TacZ gun**, built with full ammo:

```json
{ "tacz_gun": "tacz:ak47", "unlimited_ammo": false, "punchable": true }
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `tacz_gun` | id | yes | | The TacZ gun id. |
| `unlimited_ammo` | boolean | no | `false` | Gives the gun unlimited ammo. |
| `punchable` | boolean | no | `true` | Lets Dante's Toil upgrade the gun. |

**Any other item**:

```json
{ "item": "minecraft:golden_apple", "count": 2, "nbt": { "display": { "Name": "{\"text\":\"Lunch\"}" } } }
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `item` | id | yes | | The item id. |
| `count` | integer, 1 to 64 | no | `1` | How many. |
| `nbt` | object | no | none | The item's NBT, written as a JSON object. |

`nbt` must be a JSON object, not an SNBT string. Hellstorm turns JSON numbers into NBT numbers of the smallest type that holds them, so `5` becomes `5b`. `true` and `false` become `1b` and `0b`.

If an object has `tacz_gun`, it is a gun spec, even if it also has `item`. A gun or item that isn't installed can't be handed out. The Mystery Crate then refunds the roll, and Dante's Toil refuses the upgrade.

## Mob profiles

A mob profile names the entity a zombie is and how the game drives it. [Mob Profiles](Mob-Profiles) explains each field in depth, with the crawler and limb tags and `/hs mobtest`.

```json
{
  "entity": "minecraft:zombie",
  "weight": 2,
  "min_round": 8,
  "health_multiplier": 2.5,
  "speed_multiplier": 0.8,
  "damage": 7,
  "nbt": "{ArmorItems:[{},{},{id:\"minecraft:iron_chestplate\",Count:1b},{id:\"minecraft:iron_helmet\",Count:1b}]}"
}
```

| Field | Type | Required | Default | Limits |
| --- | --- | --- | --- | --- |
| `entity` | id | yes | | Any entity type that is a mob. |
| `weight` | integer | no | `10` | 0 to 1,000,000. 0 spawns only in wave events. |
| `min_round` | integer | no | `1` | 1 to 1,000,000. |
| `max_round` | integer | no | none | 1 to 1,000,000. |
| `ai` | `"replace"` or `"augment"` | no | `"replace"` | |
| `nbt` | SNBT string | no | none | |
| `health_multiplier` | number | no | `1.0` | 0.001 to 1,000. |
| `speed_multiplier` | number | no | `1.0` | 0.001 to 100. |
| `damage` | number | no | `4.0` | 0 to 10,000. |
| `breaks_barricades` | boolean | no | `true` | |
| `navigation` | `"flow"` or `"vanilla"` | no | `"flow"` | |

The mod ships three profiles:

`hellstorm:zombie`, the plain zombie:

```json
{
  "entity": "minecraft:zombie",
  "weight": 10,
  "ai": "replace"
}
```

`hellstorm:hellhound`, spawned only by the hounds round:

```json
{
  "entity": "minecraft:wolf",
  "weight": 0,
  "ai": "replace",
  "health_multiplier": 0.0242424,
  "speed_multiplier": 1.5,
  "damage": 3.0
}
```

`hellstorm:crawler`, a zombie that crawls from the start, for wave events:

```json
{
  "entity": "minecraft:zombie",
  "weight": 0,
  "ai": "replace",
  "nbt": "{ForgeData:{hellstorm_crawler:{speed_multiplier:0.5f}}}"
}
```

If no datapack defines any mob profile, games spawn a built-in plain zombie.

## Power-ups

A power-up is something a zombie can drop when a player kills it. Picking it up applies its effect to the whole team.

```json
{
  "name": "Long Double Points",
  "weight": 3,
  "duration_ticks": 1200,
  "item": "minecraft:gold_block",
  "effect": { "type": "double_points" }
}
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `name` | string | yes | | A lang key, shown to every player on pickup and next to the timer of a timed effect. Text that isn't a lang key shows as it is. |
| `weight` | integer, 0 to 1,000,000 | no | `10` | Its share of random drops. 0 never drops at random, but a wave event's `last_kill_drop` can still drop it. |
| `duration_ticks` | integer, 1 to 72,000 | no | `600` | How long a timed effect lasts, in ticks. 20 ticks are one second. Other effects ignore it. |
| `item` | id | no | `minecraft:nether_star` | The item the floating pickup shows. An unknown item skips the file. |
| `effect` | object | yes | | `{ "type": "<effect>" }`, with one of the types below. |

| Effect `type` | Timed | What it does |
| --- | --- | --- |
| `max_ammo` | no | Refills every gun of every player in the game. |
| `insta_kill` | yes | Any hit from a player kills a game zombie. |
| `double_points` | yes | Points for hits, kills, and repairs are doubled. Bonuses aren't. |
| `nuke` | no | Kills every game zombie, with no points or drops for the kills, then pays everyone `powerups.nuke_bonus`. |
| `carpenter` | no | Puts every board back on every window, then pays everyone `powerups.carpenter_bonus`. |
| `fire_sale` | yes | Opens every Mystery Crate location at the Fire Sale price. |

Two power-ups with the same timed effect share one timer. Picking up the example above while the default Double Points runs restarts that timer for 1,200 ticks.

How often power-ups drop, and how many per round, are server settings in `[powerups]`. See [Configuration](Configuration) and [Gameplay](Gameplay).

The mod's six power-ups are in `data/hellstorm/hellstorm/powerups/`:

| Id | `name` shows as | `weight` | `duration_ticks` | `item` | `effect` |
| --- | --- | --- | --- | --- | --- |
| `hellstorm:max_ammo` | Max Ammo | 10 | | `minecraft:spectral_arrow` | `max_ammo` |
| `hellstorm:insta_kill` | Insta-Kill | 10 | 600 | `minecraft:skeleton_skull` | `insta_kill` |
| `hellstorm:double_points` | Double Points | 10 | 600 | `minecraft:gold_ingot` | `double_points` |
| `hellstorm:nuke` | Nuke | 6 | | `minecraft:tnt` | `nuke` |
| `hellstorm:carpenter` | Carpenter | 6 | | `minecraft:oak_planks` | `carpenter` |
| `hellstorm:fire_sale` | Fire Sale | 4 | 600 | `minecraft:emerald` | `fire_sale` |

For example, `insta_kill.json`:

```json
{
  "name": "powerup.hellstorm.insta_kill",
  "weight": 10,
  "duration_ticks": 600,
  "item": "minecraft:skeleton_skull",
  "effect": { "type": "insta_kill" }
}
```

## Wave events

A wave event makes a round special: different zombies, more or fewer of them, faster spawns, fog, or a guaranteed drop.

```json
{
  "trigger": { "type": "round", "rounds": [7, 14, 21] },
  "effects": [
    { "type": "mob_override", "profiles": ["hellstorm:crawler", "mymap:torso"] },
    { "type": "count", "multiplier": 1.5 },
    { "type": "spawn_rate", "multiplier": 2.0 },
    { "type": "fog", "density": 0.3 }
  ],
  "announce": "Something drags itself through the dark."
}
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `trigger` | object | yes | | When the event happens. See the trigger types below. |
| `effects` | list | yes | | What changes in the round. See the effect types below. The list can be empty. |
| `announce` | string | no | none | A lang key, shown in bold red chat to every player as the round starts. Text that isn't a lang key shows as it is. |

### Triggers

| `type` | Fields | When it happens |
| --- | --- | --- |
| `round` | `rounds`: list of integers, each 1 to 1,000,000. Required. | In each listed round. |
| `interval` | `every`: integer, 1 to 1,000,000. Required. `start`: integer, 1 to 1,000,000, default 1. `jitter`: integer, 0 to 1,000, default 0. | In round `start`, then every `every` rounds. Each time can move up to `jitter` rounds earlier or later. |
| `chance` | `chance`: number, 0 to 1. Required. `from_round`: integer, 1 to 1,000,000, default 1. | Each round from `from_round`, with this chance. |

At most one wave event happens in a round. When several could, Hellstorm picks in this order:

1. A `round` trigger.
2. An `interval` trigger.
3. A `chance` trigger. Chances are rolled only when nothing above matched.

Ties go to the lowest id. An interval occurrence that loses to another event is used up, so the interval keeps its rhythm. With `jitter`, each occurrence still comes after the one before it. The game's random seed decides the jitter and the chance rolls.

### Effects

| `type` | Fields | What it does |
| --- | --- | --- |
| `mob_override` | `profiles`: list of mob profile ids. Required. | Only these profiles spawn in the round. Their `weight`, `min_round`, and `max_round` don't apply, so a weight 0 profile works here. Each spawn picks evenly among the listed profiles that fit the spawn's window. If none fits, that spawn uses the usual profiles. |
| `count` | `multiplier`: number, 0.01 to 100. Required. | The round has this many times its usual zombies, at least 1. |
| `spawn_rate` | `multiplier`: number, 0.01 to 100. Required. | Zombies spawn this many times as often. |
| `fog` | `density`: number, 0 to 1. Required. | Fog closes in on every player for the round. 0 is none. 1 leaves a few blocks of sight. It clears when the round ends. |
| `last_kill_drop` | `powerup`: power-up id. Required. | The round's last zombie drops this power-up, whoever killed it. It comes on top of random drops and ignores the per-round drop cap. |

Effects of the same type combine. Multipliers multiply, `mob_override` lists join, and the last `fog` or `last_kill_drop` wins.

To list a profile more often than another in `mob_override`, list it twice.

Wave events are on by default. `wave_events.enabled` in the server config turns them all off, and `wave_events.disabled` lists ids to leave out. See [Configuration](Configuration).

A wave event that starts fires the `wave_event_started` script event. See [Game Events](Game-Events).

### The hounds round

The mod's one wave event, `hellstorm:hounds`, comes every 5 rounds from round 5. Only hellhounds spawn, 0.75 times as many as usual, 1.5 times as often, in fog. The last one drops a Max Ammo. Its `announce` key shows as "Something is coming. The hounds are loose."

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

A second example, a chance event from round 12 that sends half the usual zombies as brutes and ends with a Nuke:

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

## Mystery Crate pools

A pool lists what a Mystery Crate can give, by weight. Each crate location uses one pool, set with `/hs box pool <id>` while you look at it. A new location uses `hellstorm:default`. See [Mystery Crate](Mystery-Crate).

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

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `include_all_tacz_guns` | boolean | no | `false` | Adds every installed TacZ gun at weight 1. |
| `exclude_wall_buys` | boolean | no | `false` | Removes the items the map's wall-buys sell from the guns `include_all_tacz_guns` added. |
| `entries` | list | no | empty | Items to add, each `{ "item": <item spec>, "weight": <integer> }`. `weight` is 0 or more, default 1. |
| `overrides` | object | no | empty | Weight changes, keyed by gun id or item id: `{ "tacz:m249": { "weight": 3 } }`. `weight` is required, 0 or more. |

A game builds the pool in this order:

1. Every TacZ gun at weight 1, if `include_all_tacz_guns` is `true`.
2. Minus the wall-buy items, if `exclude_wall_buys` is `true`. Guns match by gun id. Other items must match exactly, NBT included.
3. Plus each entry. An entry for an item already in the pool replaces it instead of adding a second copy.
4. Then each override sets the weight of every pool item with that id.
5. Items with weight 0 are removed.

A roll never gives the roller an item they already carry. Guns match by gun id. Other items match by item id and the spec's NBT. If nothing in the pool is left for them, the roll is refunded.

The mod's pool, `hellstorm:default`, is every TacZ gun except the map's wall-buys:

```json
{
  "include_all_tacz_guns": true,
  "exclude_wall_buys": true
}
```

If no datapack defines `hellstorm:default`, the same pool is built in. This override keeps every gun, makes the M249 three times as likely, takes out the RPG-7, and adds a Totem of Undying:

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

Your file starts from nothing, not from the mod's file, so it sets both booleans again.

## Upgrades

An upgrade definition tells Dante's Toil what one item becomes. Without one, Dante's Toil gives a TacZ gun its default upgrade, and refuses anything else. See [Upgrader](Upgrader).

An item uses an upgrade definition through the `pap` compound in its NBT:

| `pap` key | Type | What it does |
| --- | --- | --- |
| `punchable` | byte, `1b` | Dante's Toil accepts the item. Without it, the item is refused. |
| `punch_id` | string | The id of the upgrade definition to use, such as `mymap:axe`. |

Dante's Toil decides in this order:

1. An item without `pap.punchable` is refused.
2. An item with `pap.punch_id` becomes that definition's `result`. If no definition has that id, it is refused.
3. A TacZ gun without `punch_id` gets the default upgrade, up to `pap.max_tier` times.
4. Anything else is refused.

```json
{
  "result": {
    "item": "minecraft:netherite_axe",
    "nbt": { "Enchantments": [ { "id": "minecraft:sharpness", "lvl": 5 } ] }
  },
  "name": "Upgraded Axe",
  "cost": 3000
}
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `result` | item spec | yes | | What the item becomes. |
| `name` | string | no | none | A lang key for the result's name. Text that isn't a lang key shows as it is. Without it, the result keeps its own name. |
| `cost` | integer, 0 or more | no | the machine's cost | The points it costs. Without it, the machine's `/hs upgrader cost`, then `pap.default_cost`, applies. |
| `carry_over` | object | no | both `false` | When the old and the new item are both TacZ guns, what to copy from the old gun. |
| `carry_over.ammo` | boolean | no | `false` | Copies the TacZ ammo. |
| `carry_over.attachments` | boolean | no | `false` | Copies the TacZ attachments. |

The prompt on Dante's Toil shows the machine's cost, not a file's own `cost`.

An item has to carry the `pap` NBT before anyone can upgrade it. A Mystery Crate entry can give it one. This entry from the `mymap:basement` pool above hands out an iron axe that becomes the axe upgrade:

```json
{
  "item": {
    "item": "minecraft:iron_axe",
    "nbt": { "pap": { "punchable": true, "punch_id": "mymap:axe" } }
  },
  "weight": 2
}
```

A `tacz_gun` spec has no `nbt` field, so a gun from a wall-buy or a crate can't carry a `punch_id`. Those guns always get the default upgrade.

A result can be upgraded again only if it has `pap.punchable` itself. A `tacz_gun` result is punchable unless it sets `"punchable": false`. An `item` result needs the `pap` compound in its `nbt`, with a `punch_id` for the next step.

The mod's one upgrade, `hellstorm:iron_sword`, turns an iron sword with the right NBT into a diamond sword with Sharpness III, named "Upgraded Sword", for 2,500 points:

```json
{
  "result": {
    "item": "minecraft:diamond_sword",
    "nbt": {
      "Enchantments": [
        {
          "id": "minecraft:sharpness",
          "lvl": 3
        }
      ]
    }
  },
  "name": "item.hellstorm.punch.iron_sword",
  "cost": 2500
}
```

To try it, run `/give @s iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}`. The iron sword players start with has no `pap` NBT, so Dante's Toil refuses it.

## Gun balance

A gun balance file changes one TacZ gun's damage and reserve ammo. Its id must be the gun's id. The file for `tacz:ak47` is `data/tacz/hellstorm/gun_balance/ak47.json`, and the file for a gun `othermod:rifle` from another gun pack is `data/othermod/hellstorm/gun_balance/rifle.json`.

```json
{
  "damage_multiplier": 1.1,
  "reserve_multiplier": 1.5
}
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `damage_multiplier` | number, 0.01 to 100 | no | `1.0` | Multiplies every hit from the gun. |
| `reserve_multiplier` | number, 0 to 100 | no | `1.0` | Multiplies the reserve ammo. 0 gives no reserve. |

A gun's reserve is its magazine size, times `players.reserve_magazines` (4 by default), times `reserve_multiplier`. Every gun Hellstorm hands out gets its reserve this way. The damage multiplier applies to every gun with that id, however it was made, and stacks with Dante's Toil's upgrades and with perks.

A gun with no file plays as TacZ made it. The mod ships a file for 50 of TacZ's default guns, in `data/tacz/hellstorm/gun_balance/`. For example, `glock_17.json`:

```json
{
  "damage_multiplier": 1.35,
  "reserve_multiplier": 2.5
}
```

To change one of these, put a file at the same path in your datapack. To return a gun to TacZ's own numbers, override its file with `{}`.

## A complete content pack

The examples on this page make one datapack. Each file was parsed with Hellstorm's own loaders before it went on this page.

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

[Mob Profiles](Mob-Profiles) shows `skeleton.json` and `torso.json`.
