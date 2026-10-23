# Mob Profiles

A mob profile is one kind of zombie. It names the entity to spawn, how often it appears, and how the game drives it. Any mob works, from Minecraft or from another mod. At spawn, Hellstorm gives the mob the game's AI and scales its health and speed to the round.

Profiles are datapack files at `data/<namespace>/hellstorm/mob_profiles/<name>.json`. The file's path gives the profile's id, so `data/mymap/hellstorm/mob_profiles/skeleton.json` is `mymap:skeleton`. [Datapacks](Datapacks) covers ids, overriding the mod's files, and `/reload`.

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

Only `entity` is required.

| Field | Type | Default | Limits | What it does |
| --- | --- | --- | --- | --- |
| `entity` | id | | required | The entity type to spawn, such as `minecraft:skeleton`. |
| `weight` | integer | `10` | 0 to 1,000,000 | How often the profile is picked, against the other profiles. 0 means only wave events spawn it. |
| `min_round` | integer | `1` | 1 to 1,000,000 | The first round it can spawn in. |
| `max_round` | integer | none | 1 to 1,000,000 | The last round it can spawn in. Without it, there is no last round. |
| `ai` | `"replace"` or `"augment"` | `"replace"` | | Whether the mob's own AI is cleared first. |
| `nbt` | SNBT string | none | | NBT the mob spawns with. |
| `health_multiplier` | number | `1.0` | 0.001 to 1,000 | Multiplies the round's zombie health. |
| `speed_multiplier` | number | `1.0` | 0.001 to 100 | Multiplies the round's zombie speed. |
| `damage` | number | `4.0` | 0 to 10,000 | The damage of each melee hit. |
| `breaks_barricades` | boolean | `true` | | Whether the mob tears boards off the window it spawns at. |
| `navigation` | `"flow"` or `"vanilla"` | `"flow"` | | How the mob finds its way to players. |

### How profiles are picked

For each spawn, the game picks among the profiles that can spawn this round, by weight. A profile can spawn this round if its `weight` is above 0 and the round is from `min_round` to `max_round`. It must also fit through the spawn's window. With the mod's zombie at weight 10 and the skeleton above at weight 3, from round 4 about 3 spawns in 13 are skeletons.

In a special round with a `mob_override` effect, only the listed profiles spawn, and weight and rounds don't apply. See the wave events section of [Datapacks](Datapacks).

If no profile can spawn at a marker, nothing spawns there, and the round waits for a spawn that works. Keep at least one profile with a weight above 0, no `max_round`, and a hitbox that fits every window.

### `ai`: replace or augment

Both modes give the mob the game's goals: target the living players in the game, walk to them, hit them for `damage`, and open wooden doors on the way.

- `replace` first removes every goal and targeting goal the mob has, then adds one that keeps it afloat in water. The mob does only what the game tells it. A skeleton on `replace` walks up and hits you instead of shooting.
- `augment` keeps the mob's own goals and adds the game's on top. The mob keeps its own attacks, such as a skeleton's bow. Its own targeting goals still run too, so it may also go after things the game doesn't send it after.

Mobs driven by a brain, such as piglins, hoglins, wardens, and villagers, always use `augment`, whatever the profile says. Clearing their goals wouldn't stop the brain.

### `health_multiplier` and `speed_multiplier`

A game zombie's max health is the round's zombie health times `health_multiplier`. The round's health follows Call of Duty's curve: 150, plus 100 per round up to round 9, then 10% more each round. That value is multiplied by `rounds.health_scale` (0.15 by default) to make Minecraft health. At the default settings:

| Round | Zombie health | Hellhound health |
| --- | --- | --- |
| 1 | 22.5 | 0.5 |
| 5 | 82.5 | 2.0 |
| 9 | 142.5 | 3.5 |
| 10 | 156.8 | 3.8 |
| 15 | 252.4 | 6.1 |
| 20 | 406.6 | 9.9 |
| 30 | 1024 | 25.6 |

Minecraft caps max health at 1024, which zombies reach in round 30 at the default settings.

A game zombie's speed is the round's speed times `speed_multiplier`. Zombies walk at 0.23 until round 5, run at 0.28 from round 5, and sprint at 0.32 from round 9. 0.23 is a Minecraft zombie's own speed. The `[rounds]` server settings change all of these. See [Configuration](Configuration).

### `damage`

The game's melee goal deals `damage` directly on each hit. The mob doesn't need an attack damage attribute of its own, so passive and modded mobs can fight too. 2 damage is one heart.

### `nbt`

`nbt` is an SNBT string, in the format `/summon` uses. Escape the quotes inside it for JSON:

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

Hellstorm sets the entity id itself, so leave `id` out. The game sets max health, health, and movement speed after it reads the NBT, so NBT values for those are replaced. A zombie-type mob always spawns as an adult.

Hellstorm reads `nbt` when the mob spawns, not when the file loads. Bad SNBT doesn't show at `/reload`. Each spawn of the profile then fails and logs `Mob profile <id> has bad nbt`. Test a new profile with `/hs mobtest`.

### `breaks_barricades`

With `true`, a mob that spawns at a window tears its boards off before it climbs in, as zombies do. With `false`, the mob doesn't get that goal. Only mobs that walk paths can tear boards. See [Windows and Spawns](Windows-and-Spawns).

### `navigation`

- `flow` steers the mob on the game's shared paths through the map. Crowds spread out and don't get stuck on each other.
- `vanilla` keeps the mob's own pathfinding, which finds a new path to its target every 10 ticks.

Mobs that don't walk, such as fliers and swimmers, always use their own navigation, whatever the profile says. Every game mob gets a follow range of 128 blocks, and targets players at any distance, through walls.

## What every game zombie gets

Whatever its profile, a mob the game spawns:

- Targets the living players in its game.
- Never despawns, and doesn't pick up items.
- Drops no items and no experience.
- Doesn't burn in daylight and takes no fire damage.
- Has the entity tag `hellstorm_game`.

Games aren't saved. A game mob that loads from disk without its game, such as after a restart, is removed. While a level has a game, natural spawns, patrols, and event spawns are blocked there.

## Modded mobs

Hellstorm decides how far it can drive a mob from a live copy of it. There are four support tiers:

| Tier | Which mobs | What works |
| --- | --- | --- |
| `FULL` | Mobs driven by goals that walk paths. That is most hostile mobs, from Minecraft or other mods. | Everything: navigation, targeting, melee, and barricades. |
| `PARTIAL_BRAIN` | Mobs driven by a brain, such as piglins, hoglins, wardens, and villagers. | Always `augment`. The brain can fight the game's goals for control of the mob's movement. |
| `NO_NAVIGATION` | Mobs that can't walk paths, such as ghasts and phantoms. | It counts as a zombie and targets players, but the game doesn't steer it. |
| `UNSUPPORTED` | Entities that aren't mobs, such as armor stands. | It can't be a zombie. The profile never spawns, and the log says the entity is not a mob. |

A game logs a warning the first time it spawns a profile below `FULL`. To see a profile's tier before a game, use `/hs mobtest`.

A mob also has to fit through windows. Hellstorm rounds the entity type's hitbox up to whole blocks and compares it with each window's opening. An iron golem, 1.4 by 2.7, needs a 2 by 3 window. The spawner never sends a mob to a window it can't fit through, and `/hs map validate` warns about every profile that is too big for a window on the map. See [Validating Maps](Validating-Maps).

## The mod's profiles

The mod ships three profiles in `data/hellstorm/hellstorm/mob_profiles/`. To change one, put a file with the same path in your datapack. To stop the plain zombie from spawning, override it with `"weight": 0`, and make sure another profile can spawn every round.

### `hellstorm:zombie`

A plain Minecraft zombie. It is the only profile with a weight above 0, so it is every zombie unless you add more.

```json
{
  "entity": "minecraft:zombie",
  "weight": 10,
  "ai": "replace"
}
```

If no datapack defines any profile at all, games use a built-in copy of this profile.

### `hellstorm:hellhound`

A wolf, at 1.5 times the zombie speed, with 3 damage. Its health multiplier, 0.0242424, gives it 2 health in round 5, so one shot kills it in the first hounds round. Its health grows with the zombies' after that, as the table above shows. Its weight is 0, so only the hounds round spawns it. See the wave events section of [Datapacks](Datapacks).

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

### `hellstorm:crawler`

A Minecraft zombie that crawls from the moment it spawns, at half speed. Its weight is 0, so only a wave event's `mob_override` spawns it.

```json
{
  "entity": "minecraft:zombie",
  "weight": 0,
  "ai": "replace",
  "nbt": "{ForgeData:{hellstorm_crawler:{speed_multiplier:0.5f}}}"
}
```

## Crawlers and lost limbs

A bullet that hits a game zombie's arm or leg and doesn't kill it damages that limb. Once a limb has taken 55% of the zombie's max health, it comes off in a spray of blood. A zombie that loses a leg crawls at half its speed. Heads and bodies don't come off, and a crawler loses nothing more. This applies only to mobs of type `minecraft:zombie`, and only to shots from TacZ guns.

To turn this off, set `dismemberment = false` in the `[zombies]` section of `config/hellstorm-common.toml`. It takes a restart. Off, nothing comes off, and the client draws zombies with Minecraft's own renderer, for mods and resource packs that replace it. See [Configuration](Configuration) and [Compatibility](Compatibility).

### The NBT tags

Both states are tags in the zombie's `ForgeData` compound. They save with the zombie, and a profile's `nbt` can set them, so a zombie can spawn already crawling or missing limbs.

| Tag | Type | What it does |
| --- | --- | --- |
| `hellstorm_crawler` | compound | Makes the zombie a crawler. |
| `hellstorm_crawler.speed_multiplier` | float | Multiplies the crawler's movement speed. The crawler profile uses `0.5f`. |
| `hellstorm_limbs` | byte | The limbs the zombie has lost, as a sum of the values below. |

A crawler's hitbox lies flat, 0.6 by 0.6 blocks, and it is drawn face down, pulling itself along by its arms. Always set `speed_multiplier`. A crawler tag without it reads as 0, and the zombie can't move.

`hellstorm_limbs` adds these values:

| Limb | Value |
| --- | --- |
| Left arm | 1 |
| Right arm | 2 |
| Left leg | 4 |
| Right leg | 8 |

`13b` is the left arm and both legs (1 + 4 + 8). A zombie is drawn without the limbs it has lost. A lost leg in `hellstorm_limbs` doesn't make a zombie crawl. Only `hellstorm_crawler` does.

These tags work only on `minecraft:zombie`, not on husks, drowned, or other zombie types. They work outside games too, so you can try them with `/summon`:

```
/summon minecraft:zombie ~ ~ ~ {ForgeData:{hellstorm_crawler:{speed_multiplier:0.5f},hellstorm_limbs:4b}}
```

With dismemberment off, a crawler keeps its flat hitbox and slower speed but is drawn standing, and lost limbs still show.

### Example: a torso round

This profile is a zombie with one arm and no legs, dragging itself at 0.35 times the round's speed:

```json
{
  "entity": "minecraft:zombie",
  "weight": 0,
  "nbt": "{ForgeData:{hellstorm_crawler:{speed_multiplier:0.35f},hellstorm_limbs:13b}}"
}
```

This wave event sends crawlers and torsos in rounds 7, 14, and 21:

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

`/hs mobtest <profile>` spawns one mob from a profile where you are looking, up to 8 blocks away, or 3 blocks in front of you. It has the game's AI, with you as its only target. You need permission level 2 and must run it as a player. Use it to try a mob from another mod before you put it in a game.

The command reports three lines:

1. The profile, its entity, and its support tier, such as `mymap:skeleton (minecraft:skeleton): FULL`. The line is green for `FULL` and gold for the rest.
2. The AI mode used, with `(profile asked for replace)` if a brain forced `augment`. Then the hitbox and the size it moves as, such as `hitbox 0.6x1.99 -> moves as 1x2`.
3. `Fits through every window on this map`, or the windows it is too big for.

The test mob isn't part of a game, so it differs from a game spawn:

- It has 20 health times `health_multiplier`, and 0.23 speed times `speed_multiplier`, not the round's values.
- It uses its own navigation, not the game's shared paths.
- It doesn't tear boards off windows.

Like a game zombie, it drops nothing and doesn't burn. It is removed when it next loads from disk, as when its chunk unloads and loads again. A profile that names an unknown entity, has bad `nbt`, or names an entity that isn't a mob fails with `Couldn't create <entity> (see the log)`.
