# Configuration

Hellstorm has three config files. The server config holds the game's rules and the map tools' limits, one copy per world. The client config holds each player's HUD and outline preferences. The common config holds one switch, dismemberment, that both sides read at startup.

Some settings live outside these files. Debug rules and the map mode are saved with the world and set by command. Each machine stores its own settings, set from its settings screen or by command.

## Config files

| File | Forge type | Where it is | Who edits it | When a change applies |
| --- | --- | --- | --- | --- |
| `hellstorm-server.toml` | server | `<world>/serverconfig/` | The server owner | When you save the file. Game rules reach the next game. |
| `hellstorm-client.toml` | client | `config/` in the game folder | Each player | When you save the file. |
| `hellstorm-common.toml` | common | `config/` in the game or server folder | Both sides, each its own copy | After a restart. |

Times are in ticks unless the key says otherwise. 20 ticks are one second.

## Server config

Forge writes `serverconfig/hellstorm-server.toml` inside the world's folder the first time the world loads. On a dedicated server that is `world/serverconfig/hellstorm-server.toml`. In single player it is `saves/<world>/serverconfig/hellstorm-server.toml`. To give every new world the same values, put a copy of the file in `defaultconfigs/` in the game or server folder. Forge copies it into each new world.

The server sends this config to each player who joins. Players don't need their own copy.

Forge reloads the file when you save it, so you don't need to restart. A game reads the game rules (every section from `[rounds]` to `[wave_events]`) once, when it opens with the first `/hs game join` in a level. A change reaches the next game, not the one that is running. The `[tools]`, `[map]`, and `[export]` values apply the next time you use them. The `[scripting]` values apply when a game loads its scripts, or when you run `/hs scripts reload`.

A short example:

```toml
[rounds]
	max_alive = 32
	intermission_ms = 8000

[economy]
	starting_points = 1000

[players]
	starting_guns = ["tacz:glock_17"]
	max_players = 6
```

### `[tools]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `detect_max_volume` | `32768` | 64 to 1000000 | The largest room, in blocks, that `/hs zones detect` fills before it reports that the room isn't closed. |
| `reach` | `32.0` | 4.0 to 128.0 | How far, in blocks, the map tools select and highlight. |

### `[map]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `max_passage_gap` | `2` | 0 to 8 | Two rooms count as connected when a mob can walk between them through at most this many cells that belong to no room, such as a doorway, an arch, or an open door. Validation, `/hs map paths`, and zombie pathfinding all use it. |

### `[export]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `margin` | `6` | 0 to 64 | When you run `/hs map export` with no Zone Wand selection, the pack holds the map's rooms, machines, windows, and doors plus this many blocks around them, for walls, floors, and spawn areas. See [Map Packs](Map-Packs). |

### `[rounds]`

The round formulas follow Black Ops. See [Gameplay](Gameplay) for how they play out.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `base_count` | `24` | 1 to 1000 | The base of each round's zombie count, Black Ops' `zombie_max_ai`. The count is this plus the extra for players. Rounds 1 to 5 take 25, 30, 50, 70, and 90% of it. Solo, the defaults give 6, 8, 13, 18, and 24 zombies in rounds 1 to 5. |
| `ai_per_player` | `6` | 0 to 100 | Black Ops' `zombie_ai_per_player`. Each player past the first adds this many zombies, and a solo player adds half of it. This extra is multiplied by the round number divided by 5 (at least 1), and from round 10 also by the round number times 0.15. |
| `health_scale` | `0.15` | 0.001 to 100.0 | Zombie health follows Black Ops' curve (150, plus 100 per round up to round 9) times this, in Minecraft health points. At the default a round 1 zombie has 22.5. |
| `health_growth` | `0.1` | 0.0 to 10.0 | After round 9, health grows by this fraction each round, compounding. Black Ops uses 0.1. |
| `run_from_round` | `5` | 1 to 1000 | The first round that zombies run instead of walk. |
| `sprint_from_round` | `9` | 1 to 1000 | The first round that zombies sprint. |
| `walk_speed` | `0.23` | 0.01 to 2.0 | The movement speed of walking zombies. A vanilla zombie's is 0.23. |
| `run_speed` | `0.28` | 0.01 to 2.0 | The movement speed of running zombies. |
| `sprint_speed` | `0.32` | 0.01 to 2.0 | The movement speed of sprinting zombies. |
| `max_alive` | `24` | 1 to 500 | The most zombies alive at once. |
| `spawn_delay_ticks` | `40` | 1 to 1200 | Ticks between spawns in round 1. Black Ops uses 2 seconds. |
| `spawn_delay_factor` | `0.95` | 0.01 to 1.0 | Each round multiplies the spawn delay by this, down to 2 ticks. |
| `intermission_ms` | `5000` | 0 to 600000 | The break between rounds, in milliseconds. It is rounded up to whole ticks. |
| `countdown_ticks` | `100` | 0 to 12000 | The countdown after `/hs game start`, before round 1. |
| `game_over_ticks` | `200` | 0 to 12000 | How long the game-over screen lasts before the game closes and the map resets. |

### `[spawning]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `adjacent_hops` | `1` | 0 to 10 | Spawn markers are active in each player's room and in rooms this many connections away. |
| `falloff_blocks` | `24.0` | 1.0 to 512.0 | A marker this far from the nearest player is half as likely to be picked. |
| `min_distance` | `6.0` | 0.0 to 64.0 | Markers closer than this to any player are skipped. |

### `[economy]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `starting_points` | `500` | 0 to 1000000 | Points each player starts with. |
| `hit` | `10` | 0 to 100000 | Points for a gun or melee hit that doesn't kill. |
| `kill` | `60` | 0 to 100000 | Points for a kill. |
| `headshot_kill` | `100` | 0 to 100000 | Points for a headshot kill. |
| `melee_kill` | `130` | 0 to 100000 | Points for a melee kill. |
| `repair` | `10` | 0 to 100000 | Points per window board repaired. |
| `repair_cap_per_round` | `500` | 0 to 1000000 | The most repair points one player can earn in a round. |

### `[windows]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `max_width` | `5` | 1 to 16 | The widest window opening allowed, in blocks. `/hs zones add window` and validation check it. |
| `max_height` | `4` | 1 to 16 | The tallest window opening allowed, in blocks. |
| `tear_ticks` | `30` | 1 to 1200 | Ticks a zombie needs to tear off one board. |
| `repair_ticks` | `15` | 1 to 1200 | Ticks between boards while a player holds use to repair. |
| `link_range` | `6.0` | 1.0 to 64.0 | A spawn marker outside every room links to the nearest window facing it within this many blocks. See [Windows and Spawns](Windows-and-Spawns). |

### `[players]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `starting_guns` | `["tacz:m1911"]` | A list of TacZ gun ids | Guns every player starts with. |
| `starting_items` | `["minecraft:iron_sword"]` | A list of item ids | Items every player starts with. |
| `reserve_magazines` | `4` | 0 to 100 | Reserve ammo for the starting guns, in magazines. |
| `starting_guns_unlimited_ammo` | `true` | `true` or `false` | Gives the starting guns an endless reserve. The magazine still needs reloading. |
| `weapon_slots` | `2` | 1 to 9 | TacZ guns a player can carry. Buying another gun replaces the one in hand. Off-Hand adds one slot. |
| `perk_limit` | `4` | 0 to 64 | The most perks a player can hold at once. |
| `max_players` | `4` | 1 to 64 | The most players in one game. |
| `reconnect_grace_ticks` | `1200` | 0 to 72000 | A player who disconnects mid-game keeps their place, points, and perks this long. |
| `knockback_reduction` | `0.85` | 0.0 to 1.0 | How much knockback a player in a game is spared. 0 keeps all of it and 1 removes it. At 0.85 a player is pushed 15% as far. |

### `[doors]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `750` | 0 to 1000000 | The cost a new door gets when `/hs zones add door` names no cost. The door keeps that cost if you change this later. See [Doors and Debris](Doors-and-Debris). |

### `[box]`

These settings are for the Mystery Crate. See [Mystery Crate](Mystery-Crate).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `cost` | `950` | 0 to 1000000 | The cost of a roll, at every crate location that doesn't set its own cost. |
| `fire_sale_cost` | `10` | 0 to 1000000 | The cost of a roll during a Fire Sale. |
| `roll_ticks` | `80` | 1 to 1200 | How long the crate cycles items before it shows the result. |
| `collect_ticks` | `240` | 1 to 12000 | How long the roller has to take the result. |
| `min_uses_before_move` | `4` | 0 to 1000 | Rolls at one location before the crate can move. |
| `move_chance` | `0.15` | 0.0 to 1.0 | The chance per roll, after that minimum, that the crate moves instead. |

### `[pap]`

These settings are for Dante's Toil, the upgrader. See [Upgrader](Upgrader).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `5000` | 0 to 1000000 | The cost of an upgrade at every Dante's Toil that doesn't set its own cost. An upgrade definition that names its own cost uses that instead. |
| `process_ticks` | `60` | 1 to 1200 | How long the machine works on an item. |
| `collect_ticks` | `240` | 1 to 12000 | How long the owner has to take the upgraded item. |
| `max_tier` | `1` | 1 to 10 | How many times a TacZ gun with no `punch_id` can be upgraded. |
| `damage_multiplier` | `2.0` | 0.1 to 100.0 | The damage multiplier per upgrade tier for a TacZ gun with no `punch_id`. |
| `magazine_multiplier` | `1.5` | 0.1 to 100.0 | The magazine and reserve multiplier per upgrade tier. |
| `rpm_multiplier` | `1.2` | 0.1 to 100.0 | The fire rate multiplier per upgrade tier. |

### `[downs]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `bleed_out_ticks` | `600` | 20 to 12000 | How long a downed player has before they bleed out and spectate until the next round. |
| `revive_ticks` | `60` | 1 to 1200 | How long a teammate holds use to revive. |
| `revive_range` | `2.5` | 0.5 to 16.0 | How close, in blocks, the reviver must stay. |
| `solo_self_revives` | `3` | 0 to 100 | Self-revives that Saint's Brew gives a player who plays alone. |
| `regen_delay_ticks` | `80` | 0 to 1200 | Ticks without damage before health starts to come back. Vanilla regeneration is off in a game. |
| `regen_per_second` | `4.0` | 0.0 to 100.0 | Health regained per second once regeneration starts. |

### `[powerups]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `drop_chance` | `0.02` | 0.0 to 1.0 | The chance that any zombie kill drops a power-up, on top of the drops that points trigger. |
| `max_per_round` | `4` | 0 to 100 | The most power-ups that drop in one round, of both kinds. |
| `lifetime_ticks` | `600` | 20 to 12000 | How long a dropped power-up waits to be picked up. |
| `blink_ticks` | `100` | 0 to 12000 | The power-up blinks for this long before it disappears. |
| `nuke_bonus` | `400` | 0 to 1000000 | Points each player gets from a Nuke. |
| `carpenter_bonus` | `200` | 0 to 1000000 | Points each player gets from a Carpenter. |
| `drop_increment` | `2000` | 1 to 2147483647 | Once the team has earned this many points since the last points-triggered drop, the next kill drops a power-up. |
| `drop_increment_growth` | `1.14` | 1.0 to 10.0 | Each points-triggered drop makes the next threshold this many times bigger. |
| `repeat_cooldown_kills` | `25` | 0 to 10000 | After a power-up drops, it can't drop again until this many more zombies have died. |

### `[traps]`

Each trap controller can set its own cost, active time, and cooldown. These values apply to every trap that doesn't. See [Power and Traps](Power-and-Traps).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `1000` | 0 to 1000000 | The cost to start a trap. |
| `default_active_ticks` | `200` | 1 to 12000 | How long a trap's redstone signal stays on. |
| `default_cooldown_ticks` | `600` | 0 to 72000 | How long a trap waits, after its signal turns off, before it can be bought again. |

### `[wave_events]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Turns on special rounds from datapack wave events. |
| `disabled` | `[]` | A list of wave event ids | Wave events to leave out. See [Datapacks](Datapacks). |

### `[scripting]`

These settings control Lua scripts and event definitions from datapacks. A map can never change them. See [Scripting](Scripting).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Runs datapack Lua scripts and event definitions in games. |
| `command_permission_level` | `2` | 0 to 4 | The permission level that commands from scripts run at. 2 matches datapack functions. |
| `instruction_budget` | `1000000` | 1000 to 1000000000 | Lua instructions that one listener call, or one script load, may run before it is stopped. |
| `max_consecutive_errors` | `5` | 1 to 1000 | A listener that fails this many times in a row is turned off for the rest of the game. |
| `max_string_length` | `1000000` | 1000 to 100000000 | The longest string that `string.rep` may build. |

## Client config

Each player has their own `config/hellstorm-client.toml`. It changes only what that player sees. Forge reloads it when you save it.

### `[tools]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `outline_range` | `64` | 8 to 256 | Rooms, doors, and windows within this many blocks are outlined while you hold a map tool. |

### `[hud]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `scale` | `1.0` | 0.5 to 2.0 | The size of the in-game HUD (round, points, and perks), on top of Minecraft's GUI scale. Prompts and notices keep their size. |
| `show_popups` | `true` | `true` or `false` | Shows the +N and -N popups next to your points when they change. |
| `prompt_style` | `WORLD` | `WORLD` or `HUD` | Where the name and price of what you look at shows. `WORLD` floats it at the thing itself. `HUD` puts it under the crosshair. |

## Common config

`config/hellstorm-common.toml` has one setting. Restart the game or server after you change it.

### `[zombies]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `dismemberment` | `true` | `true` or `false` | Shot zombies lose arms and legs, and crawl when they lose a leg. When it is `false`, zombies keep their limbs and the client keeps Minecraft's own zombie renderer. A zombie tagged as a crawler still has a crawler's hitbox and speed, but is drawn standing. |

The server and each client read their own copy. The server's copy decides whether shots take limbs off. A player's copy decides how their client draws zombies. Keep the two the same. If the server has it on and a player has it off, that player sees whole, standing zombies, and a crawler's hitbox is still low to the ground. Turn it off for mods or resource packs that replace the zombie renderer. See [Compatibility](Compatibility).

## Debug rules

Debug rules are saved with the world, the way gamerules are. Ops set them with `/hs debug`. See [Commands](Commands).

| Rule | Default | What it does |
| --- | --- | --- |
| `show_errors` | `true` | Sends script errors to ops' chat. They always go to the log. |
| `show_paths` | `false` | While you hold the Zone Wand, shows each game zombie's path and the doorways the pathfinder uses. |
| `no_zombies` | `false` | Games spawn no zombies. Rounds don't end while it is on. |

`/hs debug` also has two cheats for testing, `infinite_money` and `god`. They are set per player, kept in memory, and cleared when the server restarts.

## Map mode

Each map is in edit mode or play mode, saved with the world. Games can't start in edit mode. Spawn markers show between games and hide while a game runs in play mode. Run `/hs map mode edit` or `/hs map mode play` to switch. Importing a map pack puts the map in play mode.

## Machine settings

Each machine stores its own settings: wall-buys, vending machines, the Mystery Crate, Dante's Toil, trap controllers, and the power switch. A map pack carries them with the machines.

To open a machine's settings screen, be an op (permission level 2) in creative mode, and use the machine while you aren't in a game in that level. Click **Done** to save. The server checks the new settings the same way the `/hs` commands do. If it refuses them, the screen stays open and shows why.

| Machine | What the screen sets | Command |
| --- | --- | --- |
| Wall-Buy and Vending Machine | The item it sells (the item in your hand), cost, whether it needs power, what buying again does, and the ammo costs | `/hs wallbuy` |
| Mystery Crate | The pool and the cost. A blank cost uses `box.cost`. | `/hs box` |
| Dante's Toil | The cost. A blank cost uses `pap.default_cost`. | `/hs upgrader` |
| Trap Controller | Name, cost, whether it needs power, active time, cooldown, and signal strength. A blank value uses the `[traps]` default. | `/hs trap` |
| Power Switch | The cost. 0 is free. | `/hs power` |

See [Wall-Buys](Wall-Buys), [Perk Machines](Perk-Machines), [Mystery Crate](Mystery-Crate), [Upgrader](Upgrader), and [Power and Traps](Power-and-Traps) for what each setting does.

## Per-map game settings

A map can't carry its own game settings yet. Every game uses the server config of the world it runs in, and a map pack doesn't include it. If your map needs different values, such as more starting points or a different starting gun, tell the server owner which keys to set in `hellstorm-server.toml`.
