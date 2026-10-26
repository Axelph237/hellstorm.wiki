# Configuration

Hellstorm has four config files. Debug rules are saved with the world, and each machine stores its own settings.

## Config files

| File | Forge type | Where it is | Who edits it | When a change applies |
| --- | --- | --- | --- | --- |
| `hellstorm-server.toml` | server | `<world>/serverconfig/` | The server owner | When you save the file. Game rules reach the next game. |
| `hellstorm-defaults.toml` | server | `<world>/serverconfig/` | The server owner | When you save the file. Applies to the next item a machine is set to sell. See [Defaults config](#defaults-config). |
| `hellstorm-client.toml` | client | `config/` in the game folder | Each player | When you save the file. |
| `hellstorm-common.toml` | common | `config/` in the game or server folder | Both sides, each its own copy | After a restart. |

Times are in ticks unless the key says otherwise. There are 20 ticks in a second.

## Server config

The file is `world/serverconfig/hellstorm-server.toml` on a dedicated server and `saves/<world>/serverconfig/hellstorm-server.toml` in single player. Forge creates it when the world first loads. To give every new world the same values, put a copy in `defaultconfigs/` in the game or server folder. The server sends the config to players as they join.

Forge reloads the file when you save it. A game reads the sections from `[rounds]` to `[wave_events]` once, when it opens, so changes reach the next game. `[tools]`, `[map]`, and `[export]` apply the next time you use them. `[scripting]` applies when a game loads its scripts or on `/hs scripts reload`.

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
| `detect_max_volume` | `32768` | 64 to 1000000 | The most blocks `/hs zones detect` fills before it reports the room isn't closed. |
| `reach` | `32.0` | 4.0 to 128.0 | How far the map tools reach, in blocks. |

### `[map]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `max_passage_gap` | `2` | 0 to 8 | Two rooms connect when a mob can walk between them in at most this many steps outside any room, such as a doorway. Validation and `/hs map paths` use it. |

### `[export]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `margin` | `6` | 0 to 64 | Blocks around the map that `/hs map export` saves when nothing is selected. See [Map Packs](Map-Packs). |

### `[rounds]`

The formulas follow Black Ops. [Gameplay](Gameplay#rounds) shows the numbers they give.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `base_count` | `24` | 1 to 1000 | Black Ops' `zombie_max_ai`. A round's count is this plus the extra for players. Rounds 1 to 5 take 25, 30, 50, 70, and 90% of it. |
| `ai_per_player` | `6` | 0 to 100 | Black Ops' `zombie_ai_per_player`. Each player past the first adds this many zombies, and a solo player adds half. The extra is multiplied by the round divided by 5 (at least 1), and from round 10 also by the round times 0.15. |
| `health_scale` | `0.15` | 0.001 to 100.0 | Multiplies Black Ops' health curve (150, plus 100 a round to round 9) to get Minecraft health. |
| `health_growth` | `0.1` | 0.0 to 10.0 | After round 9, health grows by this fraction each round, compounding. |
| `run_from_round` | `5` | 1 to 1000 | The first round zombies run. |
| `sprint_from_round` | `9` | 1 to 1000 | The first round zombies sprint. |
| `walk_speed` | `0.23` | 0.01 to 2.0 | Walking speed, the same as a vanilla zombie. |
| `run_speed` | `0.28` | 0.01 to 2.0 | Running speed. |
| `sprint_speed` | `0.32` | 0.01 to 2.0 | Sprinting speed. |
| `max_alive` | `24` | 1 to 500 | The most zombies alive at once. |
| `spawn_delay_ticks` | `40` | 1 to 1200 | Ticks between spawns in round 1. |
| `spawn_delay_factor` | `0.95` | 0.01 to 1.0 | Each round multiplies the spawn delay by this, down to 2 ticks. |
| `intermission_ms` | `5000` | 0 to 600000 | The break between rounds, in milliseconds. |
| `countdown_ticks` | `100` | 0 to 12000 | The countdown after `/hs game start`. |
| `game_over_ticks` | `200` | 0 to 12000 | How long the game-over screen lasts before the map resets. |
| `runner_chance` | `0.1` | 0.0 to 1.0 | The chance each zombie is a runner, moving at least as fast as a walking player. The last zombie of a round always runs. See [Gameplay](Gameplay#runners). |

### `[spawning]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `falloff_blocks` | `24.0` | 1.0 to 512.0 | A marker this far from the nearest player is half as likely to be picked. |
| `min_distance` | `6.0` | 0.0 to 64.0 | Markers closer than this to a player don't spawn, unless every marker is that close. |

### `[economy]`

Points for each action.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `starting_points` | `500` | 0 to 1000000 | What each player starts with. |
| `hit` | `10` | 0 to 100000 | A hit that doesn't kill. |
| `kill` | `60` | 0 to 100000 | A kill. |
| `headshot_kill` | `100` | 0 to 100000 | A headshot kill. |
| `melee_kill` | `130` | 0 to 100000 | A melee kill. |
| `repair` | `10` | 0 to 100000 | Per window board. |
| `repair_cap_per_round` | `500` | 0 to 1000000 | The most repair points one player earns in a round. |
| `repair_cap_per_window` | `100` | 0 to 1000000 | The most repair points one player earns at any one window in a round. Past it, boards still go on there but pay nothing. |

### `[windows]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `max_width` | `5` | 1 to 16 | The widest window opening, in blocks. |
| `max_height` | `4` | 1 to 16 | The tallest window opening, in blocks. |
| `tear_ticks` | `30` | 1 to 1200 | Ticks to tear off one board. |
| `repair_ticks` | `15` | 1 to 1200 | Ticks to put one board back. |
| `link_range` | `6.0` | 1.0 to 64.0 | How far, in blocks, a spawn marker outside the rooms links to a window. See [Windows and Spawns](Windows-and-Spawns). |

### `[players]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `starting_guns` | `["tacz:m1911"]` | TacZ gun ids, each with optional NBT | Guns every player starts with. NBT after an id, as in `tacz:glock_17{GunFireMode:"SEMI"}`, is merged onto the gun. |
| `starting_items` | `["minecraft:iron_sword"]` | Items as `/give` takes them | Items every player starts with: an item id, with NBT after it if needed, as in `lrtactical:melee{MeleeWeaponId:"lrtactical:dagger"}`. Inside the toml string, escape the quotes: `"lrtactical:melee{MeleeWeaponId:\"lrtactical:dagger\"}"`. |
| `reserve_magazines` | `4` | 0 to 100 | Reserve ammo, in magazines, for every gun Hellstorm hands out. |
| `starting_guns_unlimited_ammo` | `true` | | Gives the starting guns an endless reserve, shown as ∞ on the ammo HUD. |
| `weapon_slots` | `2` | 1 to 9 | TacZ guns a player can carry. Off-Hand adds one. |
| `perk_limit` | `5` | 0 to 64 | The most perks a player can hold. |
| `max_players` | `4` | 1 to 64 | The most players in one game. |
| `reconnect_grace_ticks` | `1200` | 0 to 72000 | How long a disconnected player keeps their place, points, and perks. |
| `knockback_reduction` | `0.85` | 0.0 to 1.0 | The share of knockback removed. 1 removes it all. |
| `friendly_fire` | `false` | `true` or `false` | Whether players in a game can hurt each other, by gun, melee, or blast. Your own blast hurts you either way. |

### `[doors]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `750` | 0 to 1000000 | The cost a new door gets when `/hs zones add door` names none. Changing it later doesn't change existing doors. |

### `[box]`

Settings for the [Mystery Crate](Mystery-Crate).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `cost` | `950` | 0 to 1000000 | A roll, at locations that don't set their own cost. |
| `fire_sale_cost` | `10` | 0 to 1000000 | A roll during a Fire Sale. |
| `roll_ticks` | `80` | 1 to 1200 | How long a roll lasts. |
| `collect_ticks` | `240` | 1 to 12000 | How long the roller has to take the result. |
| `min_uses_before_move` | `4` | 0 to 1000 | Results a location gives before the crate can move. |
| `move_chance` | `0.15` | 0.0 to 1.0 | The chance per roll, after that, that the crate moves instead. |

### `[pap]`

Settings for Dante's Toil, the [upgrader](Upgrader). The multipliers apply per tier of the default gun upgrade.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `5000` | 0 to 1000000 | An upgrade, unless the machine or the upgrade definition sets a cost. |
| `process_ticks` | `60` | 1 to 1200 | How long the item burns. |
| `collect_ticks` | `240` | 1 to 12000 | How long the owner has to take the result. |
| `max_tier` | `1` | 1 to 10 | How many times a gun can take the default upgrade. |
| `damage_multiplier` | `2.0` | 0.1 to 100.0 | Damage. |
| `magazine_multiplier` | `1.5` | 0.1 to 100.0 | Magazine and reserve. |
| `rpm_multiplier` | `1.2` | 0.1 to 100.0 | Fire rate. |

### `[downs]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `bleed_out_ticks` | `600` | 20 to 12000 | How long a downed player has before bleeding out. |
| `revive_ticks` | `60` | 1 to 1200 | How long a revive takes. |
| `revive_range` | `2.5` | 0.5 to 16.0 | How close, in blocks, the reviver must stay. |
| `solo_self_revives` | `3` | 0 to 100 | Self-revives per game for a solo player with Saint's Brew. |
| `regen_delay_ticks` | `80` | 0 to 1200 | Time without damage before healing starts. |
| `regen_per_second` | `4.0` | 0.0 to 100.0 | Health healed per second. |

### `[powerups]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `drop_chance` | `0.02` | 0.0 to 1.0 | The chance a kill drops a power-up. |
| `max_per_round` | `4` | 0 to 100 | The most drops in a round, counting both kinds. |
| `lifetime_ticks` | `600` | 20 to 12000 | How long a drop lasts. |
| `blink_ticks` | `100` | 0 to 12000 | How long it blinks before it disappears. |
| `nuke_bonus` | `400` | 0 to 1000000 | Points per player from a Nuke. |
| `carpenter_bonus` | `200` | 0 to 1000000 | Points per player from a Carpenter. |
| `drop_increment` | `2000` | 1 to 2147483647 | Team points since the last points-triggered drop that make the next kill drop one. |
| `drop_increment_growth` | `1.14` | 1.0 to 10.0 | How much each points-triggered drop multiplies the next threshold. |
| `repeat_cooldown_kills` | `25` | 0 to 10000 | Kills before the same power-up can drop again. |

### `[traps]`

These are the defaults for [traps](Power-and-Traps) that don't set their own values.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `default_cost` | `1000` | 0 to 1000000 | The price. |
| `default_active_ticks` | `200` | 1 to 72000 | How long the signal stays on. |
| `default_cooldown_ticks` | `600` | 0 to 72000 | How long the trap waits after the signal turns off. |

### `[wave_events]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | | Turns special rounds on. |
| `disabled` | `[]` | Wave event ids | Wave events to leave out. See [Datapacks](Datapacks#wave-events). |

### `[scripting]`

Settings for [Lua scripts](Scripting). Only the server owner can change these, never a map.

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | | Runs scripts and event defs. |
| `command_permission_level` | `2` | 0 to 4 | The level script commands run at. 2 matches datapack functions. |
| `instruction_budget` | `1000000` | 1000 to 1000000000 | Lua instructions one listener call or script load may run before it's stopped. |
| `max_consecutive_errors` | `5` | 1 to 1000 | Failures in a row that turn a listener off for the rest of the game. |
| `max_string_length` | `1000000` | 1000 to 100000000 | The longest string, in bytes, a script may build with `string.rep`, `..`, `string.format`, `string.gsub` or `table.concat`. |

## Defaults config

`hellstorm-defaults.toml` sits beside `hellstorm-server.toml` in `serverconfig/`. It says what a wall-buy or vending machine starts with when it's set to sell an item: when you press **Sell held** on its settings screen, and when you place a new wall-buy (it sells the AK-47 at its listed price). Change the machine's settings afterwards as you like; the defaults only fill them in. Whether a machine needs the power isn't listed: vending machines do by default and wall-buys don't. A wall-buy placed from a copied item that carries its settings keeps them.

Each entry is one line in a list:

```toml
[wall_buys]
guns = ["tacz:ak47 = 1200, refill_ammo, 600, 4500", ...]
items = ["hellstorm:vigoraid = 2500, deny, 0, 0", ...]
```

The parts are `<id> = <cost>, <buying again>, <ammo cost>, <upgraded ammo cost>`. Buying again is one of the [repurchase modes](Wall-Buys#repurchase-modes); `refill_ammo` is for guns only. The ammo costs can be left off (`"tacz:ak47 = 1200, refill_ammo"`), for half the cost and 4500.

- `guns` lists TacZ guns by gun id, the id `/hs give` takes, from any gun pack.
- `items` lists anything else by item id.

An item that isn't listed keeps the machine's current cost when you sell it. An entry that can't be read is left out, with a warning in the server log that names it. Forge reloads the file when you save it.

### Default guns

Every gun in TacZ's default gun pack refills ammo when bought again.

| Gun | Type | Cost | Ammo | Upgraded ammo |
|---|---|---|---|---|
| `tacz:taurus943` | Pistols | 400 | 200 | 4500 |
| `tacz:glock_17` | Pistols | 500 | 250 | 4500 |
| `tacz:m9a4` | Pistols | 500 | 250 | 4500 |
| `tacz:m1911` | Pistols | 500 | 250 | 4500 |
| `tacz:cz75` | Pistols | 500 | 250 | 4500 |
| `tacz:p320` | Pistols | 600 | 300 | 4500 |
| `tacz:hk_mk23` | Pistols | 600 | 300 | 4500 |
| `tacz:b93r` | Pistols | 750 | 400 | 4500 |
| `tacz:rhino357` | Pistols | 750 | 400 | 4500 |
| `tacz:deagle` | Pistols | 1000 | 500 | 4500 |
| `tacz:timeless50` | Pistols | 1000 | 500 | 4500 |
| `tacz:lonetrail` | Pistols | 1000 | 500 | 4500 |
| `tacz:taurus500` | Pistols | 1200 | 600 | 4500 |
| `tacz:deagle_golden` | Pistols | 1500 | 750 | 4500 |
| `tacz:uzi` | SMGs | 1000 | 500 | 4500 |
| `tacz:hk_mp5a5` | SMGs | 1000 | 500 | 4500 |
| `tacz:ump45` | SMGs | 1200 | 600 | 4500 |
| `tacz:vector45` | SMGs | 1200 | 600 | 4500 |
| `tacz:p90` | SMGs | 1300 | 650 | 4500 |
| `tacz:sks_tactical` | Rifles | 1000 | 500 | 4500 |
| `tacz:m16a1` | Rifles | 1200 | 600 | 4500 |
| `tacz:m16a4` | Rifles | 1200 | 600 | 4500 |
| `tacz:ak47` | Rifles | 1200 | 600 | 4500 |
| `tacz:type_81` | Rifles | 1200 | 600 | 4500 |
| `tacz:qbz_95` | Rifles | 1300 | 650 | 4500 |
| `tacz:qbz_191` | Rifles | 1400 | 700 | 4500 |
| `tacz:m4a1` | Rifles | 1400 | 700 | 4500 |
| `tacz:g36k` | Rifles | 1400 | 700 | 4500 |
| `tacz:spr15hb` | Rifles | 1400 | 700 | 4500 |
| `tacz:aug` | Rifles | 1500 | 750 | 4500 |
| `tacz:scar_l` | Rifles | 1500 | 750 | 4500 |
| `tacz:fn_fal` | Rifles | 1500 | 750 | 4500 |
| `tacz:hk_g3` | Rifles | 1500 | 750 | 4500 |
| `tacz:mk14` | Rifles | 1500 | 750 | 4500 |
| `tacz:hk416d` | Rifles | 1600 | 800 | 4500 |
| `tacz:scar_h` | Rifles | 1600 | 800 | 4500 |
| `tacz:db_short` | Shotguns | 1000 | 500 | 4500 |
| `tacz:db_long` | Shotguns | 1000 | 500 | 4500 |
| `tacz:m870` | Shotguns | 1500 | 750 | 4500 |
| `tacz:m1014` | Shotguns | 1500 | 750 | 4500 |
| `tacz:spas_12` | Shotguns | 2000 | 1000 | 4500 |
| `tacz:aa12` | Shotguns | 2500 | 1250 | 4500 |
| `tacz:springfield1873` | Snipers | 1000 | 500 | 4500 |
| `tacz:kar98` | Snipers | 1000 | 500 | 4500 |
| `tacz:m700` | Snipers | 1500 | 750 | 4500 |
| `tacz:ai_awp` | Snipers | 2000 | 1000 | 4500 |
| `tacz:m107` | Snipers | 2500 | 1250 | 4500 |
| `tacz:m95` | Snipers | 3000 | 1500 | 4500 |
| `tacz:rpk` | Machine guns | 2000 | 1000 | 4500 |
| `tacz:m249` | Machine guns | 2500 | 1250 | 4500 |
| `tacz:fn_evolys` | Machine guns | 3000 | 1500 | 4500 |
| `tacz:minigun` | Machine guns | 5000 | 2500 | 4500 |
| `tacz:m320` | Launchers | 2500 | 1250 | 4500 |
| `tacz:rpg7` | Launchers | 3000 | 1500 | 4500 |

### Default items

The perk cans. With `deny`, a player carrying a can can't buy another. A can whose perk they already have is refused anyway, whatever the list says.

| Item | Cost | Buying again |
|---|---|---|
| `hellstorm:vigoraid` (Vigoraid) | 2500 | `deny` |
| `hellstorm:load_up` (Load-Up) | 3000 | `deny` |
| `hellstorm:saints_brew` (Saint's Brew) | 1500 | `deny` |

## Client config

Each player has their own `config/hellstorm-client.toml`. Forge reloads it when you save it.

### `[tools]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `outline_range` | `64` | 8 to 256 | How far, in blocks, map tools draw outlines. |

### `[hud]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `scale` | `1.0` | 0.5 to 2.0 | The size of the round, points, and perks HUD, on top of the GUI scale. Prompts keep their size. |
| `show_popups` | `true` | | Shows +N and -N next to your points when they change. |
| `prompt_style` | `WORLD` | `WORLD` or `HUD` | Shows prompts at the thing you look at, or under the crosshair. |

## Common config

The file is `config/hellstorm-common.toml`. The server and every client read their own copy, so keep them the same. Changes take a restart.

### `[zombies]`

| Key | Default | What it does |
| --- | --- | --- |
| `dismemberment` | `true` | Shot zombies lose limbs. Turn it off for mods that replace the zombie renderer. See [Compatibility](Compatibility#the-zombie-renderer). |

## Debug rules

Debug rules are saved with the world, like gamerules, and set with [`/hs debug`](Commands#hs-debug).

| Rule | Default | What it does |
| --- | --- | --- |
| `show_errors` | `true` | Sends script errors to ops' chat as well as the log. |
| `show_paths` | `false` | While you hold the Zone Wand, shows each zombie's path and where rooms connect. |
| `no_zombies` | `false` | Games spawn no zombies, so rounds don't end. |

The map's edit or play mode is also saved with the world. See [Getting Started](Getting-Started#edit-mode-and-play-mode).

## Machine settings

Each machine stores its own settings, and map packs keep them. Set them with the machine's settings screen; machines have no commands.

To open the screen, use the machine as an op in creative mode, outside a game. Click **Done** to save. If the server refuses the settings, the screen stays open and says why. For anyone else, using a machine outside a game does nothing.

| Machine | What the screen sets |
| --- | --- |
| Wall-Buy and Vending Machine | The item it sells (the item in your hand), cost, whether it needs power, what buying again does, and the ammo costs |
| Mystery Crate | The pool and the cost. A blank cost uses `box.cost`. |
| Dante's Toil | The cost. A blank cost uses `pap.default_cost`. |
| Trap Controller | Name, cost, whether it needs power, active time, cooldown, and signal strength. A blank value uses the `[traps]` default. |
| Power Switch | The cost. 0 is free. |

## Per-map game settings

A map can't carry its own game settings yet. Games use the world's server config, and map packs don't include it. If your map needs different values, tell server owners which keys to set.
