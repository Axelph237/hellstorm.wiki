# Mob profiles

A mob profile is one kind of zombie. It names the entity to spawn, how often it appears, and how the game drives it. Any mob from Minecraft or another mod works. At spawn, Hellstorm gives the mob the game's AI and scales its health and speed to the round.

Profiles live at `data/<namespace>/hellstorm/mob_profiles/<name>.json`, so `data/mymap/hellstorm/mob_profiles/skeleton.json` is `mymap:skeleton`. [Datapacks](Datapacks) covers ids, overriding, and `/reload`.

```json
{
  "entity": "minecraft:skeleton",
  "weight": 3,
  "min_round": 4,
  "ai": "replace",
  "health_multiplier": 0.8,
  "damage": 3
}
```

## Fields

| Field | Type | Default | Limits | What it does |
| --- | --- | --- | --- | --- |
| `entity` | id | required | | The entity type to spawn. |
| `weight` | integer | `10` | 0 to 1,000,000 | How often the profile is picked, against the others. 0 means only wave events spawn it. |
| `min_round` | integer | `1` | 1 to 1,000,000 | The first round it can spawn in. |
| `max_round` | integer | none | 1 to 1,000,000 | The last round it can spawn in. |
| `ai` | `"replace"` or `"augment"` | `"replace"` | | Whether the mob's own AI is cleared first. |
| `nbt` | SNBT string | none | | NBT the mob spawns with. |
| `health_multiplier` | number | `1.0` | 0.001 to 1,000 | Multiplies the round's zombie health. |
| `speed_multiplier` | number | `1.0` | 0.001 to 100 | How many times as fast the mob moves as the round's zombies. |
| `damage` | number | `4.0` | 0 to 10,000 | The damage of each melee hit. 2 is one heart. |
| `breaks_barricades` | boolean | `true` | | Whether the mob tears boards off its window. |
| `navigation` | `"flow"` or `"vanilla"` | `"flow"` | | How the mob finds its way to players. |
| `scale` | number | `1.0` | 0.1 to 10 | The mob's size: its hitbox, eye height, and how it's drawn. |

### How profiles are picked

Each spawn picks by weight among the profiles whose `weight` is above 0, whose round range includes this round, and that fit through the spawn's window. With the mod's zombie at weight 10 and the skeleton above at weight 3, about 3 spawns in 13 are skeletons from round 4.

A wave event's `mob_override` replaces this choice. See [Datapacks](Datapacks#wave-events).

If no profile can spawn at a marker, nothing spawns there and the round waits. Keep at least one profile with a weight above 0, no `max_round`, and a hitbox that fits every window.

### `ai`: replace or augment

Both modes give the mob the game's goals. It targets the living players in the game, walks to them, hits them for `damage`, and opens wooden doors on the way.

- `replace` removes every goal the mob had, then adds one that keeps it afloat in water. A skeleton on `replace` walks up and hits you instead of shooting.
- `augment` keeps the mob's own goals, such as a skeleton's bow. Its own targeting still runs, so it may go after things the game didn't send it after.

Mobs driven by a brain, such as piglins, hoglins, wardens, and villagers, always use `augment`, because clearing their goals wouldn't stop the brain.

### `health_multiplier` and `speed_multiplier`

`health_multiplier` multiplies the round's zombie health, and `speed_multiplier` is how many times as fast the mob moves as that round's zombies, both of which [Gameplay](Gameplay#rounds) lists. Minecraft caps max health at 1024, which zombies reach in round 30 at the default settings.

### `nbt`

`nbt` is an SNBT string in the format `/summon` uses, with its quotes escaped for JSON. This profile, `mymap:brute`, is an armored zombie:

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

Leave out `id`. The game sets max health, health, and movement speed after it reads the NBT, so it overwrites NBT values for those. A zombie-type mob always spawns as an adult.

Hellstorm reads `nbt` at spawn time, so bad SNBT doesn't show at `/reload`. Each spawn of the profile fails and logs `Mob profile <id> has bad nbt`. Test new profiles with [`/hs mobtest`](#test-a-profile-with-hs-mobtest).

### `breaks_barricades`

With `false`, a mob that spawns at a window climbs in without tearing the boards off first. Only mobs that walk paths can tear boards. See [Windows and Spawns](Windows-and-Spawns).

### `navigation`

- `flow` walks the mob on Minecraft's pathfinding, with Hellstorm's checks for trapdoors, door frames, and unbought doors. When the player is far away, the mob is guided along the shortest walk.
- `vanilla` keeps the mob's own pathfinding, which finds a new path every 10 ticks.

Mobs that don't walk, such as fliers and swimmers, always use their own navigation. Every game mob gets a follow range of 128 blocks and targets players at any distance, through walls.

### `scale`

Multiplies the mob's hitbox and eye height, and draws it that much bigger or smaller. It works on any mob, including GeckoLib mobs. The shadow, step height, and speed stay the same. A bigger hitbox needs a bigger window: a zombie at 1.5 is 0.9 by 2.9 blocks, so it needs a 1 by 3 window. Hellstorm uses the scaled size when it picks windows and when it validates the map.

## What every game zombie gets

Whatever its profile, a mob the game spawns:

- Targets the living players in its game.
- Never despawns and doesn't pick up items.
- Drops no items and no experience, including anything another mod adds to its drops. A mob it leaves behind when it dies, such as a slime's young or a mod's head, belongs to the game too. That mob drops nothing and is removed when the game ends.
- Doesn't burn in daylight and takes no fire damage.
- Has the entity tag `hellstorm_game`.

Games aren't saved. Hellstorm removes a game mob that loads from disk without its game, such as after a restart. While a level has a game, Hellstorm blocks natural spawns, patrols, and event spawns there.

## Modded mobs

Hellstorm checks a live copy of a mob to decide how well it can drive it:

| Tier | Which mobs | What works |
| --- | --- | --- |
| `FULL` | Mobs driven by goals that walk paths, which is most hostile mobs. | Everything. |
| `PARTIAL_BRAIN` | Mobs driven by a brain, such as piglins and wardens. | Always `augment`. The brain can fight the game's goals over movement. |
| `NO_NAVIGATION` | Mobs that can't walk paths, such as ghasts and phantoms. | It targets players, but the game doesn't steer it. |
| `UNSUPPORTED` | Entities that aren't mobs, such as armor stands. | The profile never spawns, and the log says the entity is not a mob. |

A game logs a warning the first time it spawns a profile below `FULL`.

A mob also has to fit through windows. Hellstorm rounds the entity type's hitbox up to whole blocks, so an iron golem, 1.4 by 2.7, needs a 2 by 3 window. The spawner never sends a mob to a window it can't fit through, and `/hs map validate` warns about each profile too big for a window. See [Validating Maps](Validating-Maps).

## The mod's profiles

The mod ships three profiles in `data/hellstorm/hellstorm/mob_profiles/`. To stop the plain zombie from spawning, override it with `"weight": 0` and make sure another profile can spawn every round.

### `hellstorm:zombie`

A plain Minecraft zombie, and the only profile with a weight above 0. Games use a built-in copy if no datapack defines any profile.

```json
{
  "entity": "minecraft:zombie",
  "weight": 10,
  "ai": "replace"
}
```

### `hellstorm:hellhound`

A wolf half again its normal size, at twice zombie speed, with 3 damage. Only the hounds round spawns it. See [Datapacks](Datapacks#the-hounds-round).

```json
{
  "entity": "minecraft:wolf",
  "weight": 0,
  "ai": "replace",
  "health_multiplier": 0.0242424,
  "speed_multiplier": 2.0,
  "damage": 3.0,
  "scale": 1.5
}
```

The health multiplier lets one shot kill it in the first hounds round:

| Round | Hellhound health |
| --- | --- |
| 5 | 2.0 |
| 10 | 3.8 |
| 15 | 6.1 |
| 20 | 9.9 |
| 30 | 25.6 |

### `hellstorm:crawler`

A zombie that crawls at 0.75 times zombie speed from the moment it spawns. Only a wave event's `mob_override` spawns it.

```json
{
  "entity": "minecraft:zombie",
  "weight": 0,
  "ai": "replace",
  "nbt": "{ForgeData:{hellstorm_crawler:{speed_multiplier:0.75f}}}"
}
```

## Crawlers and lost limbs

A TacZ bullet that hits a game zombie's arm or leg and doesn't kill it damages that limb. Once a limb has taken 55% of the zombie's max health, it comes off. A zombie that loses a leg crawls 0.8 times as fast. Heads and bodies stay on, and a crawler loses nothing more. Only mobs of type `minecraft:zombie` lose limbs.

Server owners can turn this off with the `dismemberment` setting. See [Configuration](Configuration#zombies) and [Compatibility](Compatibility#the-zombie-renderer).

### The NBT tags

Both states are tags in the zombie's `ForgeData` compound. They save with the zombie, and a profile's `nbt` can set them, so a zombie can spawn already crawling or missing limbs.

| Tag | Type | What it does |
| --- | --- | --- |
| `hellstorm_crawler` | compound | Makes the zombie a crawler. |
| `hellstorm_crawler.speed_multiplier` | float | How many times as fast the crawler moves. Left out, or not above 0, it's 0.75. |
| `hellstorm_limbs` | byte | The lost limbs, as a sum of left arm 1, right arm 2, left leg 4, right leg 8. |
| `hellstorm_runner` | boolean | Makes the mob a runner, moving at least 0.6 of the way from a player's walk to their sprint. Works on any mob. |
| `hellstorm_scale` | float | The mob's size, as the profile's `scale` sets it. Works on any mob. |

A crawler's hitbox is 0.6 by 0.6 blocks, and it's drawn face down. `13b` is the left arm and both legs. A lost leg in `hellstorm_limbs` only changes the look. Only `hellstorm_crawler` makes a zombie crawl.

The crawler and limb tags work only on `minecraft:zombie`. All of them work outside games too:

```
/summon minecraft:zombie ~ ~ ~ {ForgeData:{hellstorm_crawler:{speed_multiplier:0.8f},hellstorm_limbs:4b}}
```

With dismemberment off, a crawler keeps its flat hitbox and slow speed but is drawn standing, and lost limbs still show.

### Example: a torso round

This profile, `mymap:torso`, is a zombie with one arm and no legs, dragging itself at 0.35 times the round's speed:

```json
{
  "entity": "minecraft:zombie",
  "weight": 0,
  "nbt": "{ForgeData:{hellstorm_crawler:{speed_multiplier:0.35f},hellstorm_limbs:13b}}"
}
```

This [wave event](Datapacks#wave-events) sends crawlers and torsos in rounds 7, 14, and 21:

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

## Test a profile with `/hs mobtest`

`/hs mobtest <profile>` spawns one mob from the profile where you look, up to 8 blocks away, or 3 blocks in front of you. It has the game's AI and targets only you. Run it as a player with permission level 2.

It reports three lines:

1. The profile, its entity, and its tier, such as `mymap:skeleton (minecraft:skeleton): FULL`, in green for `FULL` and gold for the rest.
2. The AI mode, with `(profile asked for replace)` if a brain forced `augment`, then the hitbox and the size it moves as, such as `hitbox 0.6x1.99 -> moves as 1x2`.
3. `Fits through every window on this map`, or the windows it is too big for.

The test mob differs from a game spawn. It has 20 health times `health_multiplier` and 0.23 speed, scaled so it moves `speed_multiplier` times as fast, it uses its own navigation, and it doesn't tear boards. Like a game zombie, it drops nothing and doesn't burn. Hellstorm removes it the next time it loads from disk. A profile with an unknown entity, bad `nbt`, or an entity that isn't a mob fails with `Couldn't create <entity> (see the log)`.
