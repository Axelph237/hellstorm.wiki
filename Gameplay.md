# Gameplay

This page describes what players experience in a Hellstorm game, with the default numbers. Server owners and map makers can change most of them. The setting behind each number is named in code font, and [Configuration](Configuration) explains how to change it.

There are 20 ticks in a second. Health is in Minecraft health points, where 2 points make one heart. A player has 20.

## Join a game

| Command | Who can run it | What it does |
|---|---|---|
| `/hs game join` | Anyone | Joins the game on this map. |
| `/hs game start` | Players in the game, and operators | Starts the countdown. |
| `/hs game leave` | Anyone in the game | Leaves the game and gives back your inventory. |
| `/hs game status` | Anyone | Shows the phase and each player's points. |
| `/hs game stop` | Operators | Ends the game. |

A game holds up to `players.max_players` players, 4 by default.

Until the countdown ends, you're only on the roster. You keep your own inventory, game mode, and effects. You can't buy anything, earn points, or be hurt, and zombies ignore you. The countdown is `rounds.countdown_ticks`, 100 ticks (5 seconds).

When the countdown ends, the game saves your inventory, effects, position, and game mode. It then clears your inventory and puts you in a start room in adventure mode with the starting loadout:

| Starting with | Default | Setting |
|---|---|---|
| Points | 500 | `economy.starting_points` |
| Guns | `tacz:m1911`, with an endless reserve (the magazine still needs reloading) | `players.starting_guns`, `players.starting_guns_unlimited_ammo` |
| Items | An iron sword | `players.starting_items` |

When you leave, or the game ends, you get back exactly what was saved.

The HUD shows the round number at the bottom left, with the zombies left under it. Every player's name and points are at the bottom right. Your own row is gold, and players who are down or spectating are grey.

## Rounds

Each round sends a set number of zombies. When the last one dies, the round ends, and the next round starts after a break of `rounds.intermission_ms`, 5000 milliseconds (5 seconds). A sound plays at each round's end and start, and "Round N" is announced.

Zombies get more numerous, tougher, and faster each round. These are the numbers for one player. Each extra player adds more zombies.

| Round | Zombies (solo) | Zombie health | Speed |
|---|---|---|---|
| 1 | 6 | 22.5 | Walk |
| 2 | 8 | 37.5 | Walk |
| 3 | 13 | 52.5 | Walk |
| 4 | 18 | 67.5 | Walk |
| 5 | 24 | 82.5 | Run |
| 9 | 29 | 142.5 | Sprint |
| 10 | 33 | 156.8 | Sprint |
| 20 | 60 | 406.6 | Sprint |

- Health grows by 15 each round to round 9, then by 10% a round after that.
- Zombies run from round 5 (`rounds.run_from_round`) and sprint from round 9 (`rounds.sprint_from_round`).
- At most `rounds.max_alive` zombies are alive at once, 24 by default.
- In round 1 a zombie spawns every 2 seconds. The wait shrinks by 5% each round, down to 0.1 seconds.
- A zombie's hit does 4 damage by default.

Zombies come in through the map's windows, tearing off one board every `windows.tear_ticks`, 30 ticks. To rebuild a window, look at it and hold the use key (O by default). The prompt reads "Rebuild barricade", and one board goes back every 15 ticks. See [Windows and Spawns](Windows-and-Spawns).

## Points

| You earn | Points | Setting |
|---|---|---|
| A hit that doesn't kill | 10 | `economy.hit` |
| A kill | 60 | `economy.kill` |
| A headshot kill | 100 | `economy.headshot_kill` |
| A melee kill | 130 | `economy.melee_kill` |
| A board rebuilt | 10, up to 500 a round | `economy.repair`, `economy.repair_cap_per_round` |

A kill pays only the kill amount, not a hit as well. Double Points doubles all of these. Zombies killed by a trap, a fall, or a Nuke pay nothing. Points you gain or spend rise off your row on the HUD.

You spend points at doors, wall-buys, the Mystery Crate, vending machines, the upgrader, traps, and the power switch. A machine's prompt shows its price, in red when you can't afford it. A refused purchase never charges you.

## Health

Vanilla health regeneration is off in a game, and your food stays at 17, so you can always sprint. Once you've gone `downs.regen_delay_ticks`, 80 ticks (4 seconds), without damage, you heal `downs.regen_per_second`, 4 health a second. Knockback is reduced by `players.knockback_reduction`, so you take 15% of the usual push.

## Downs and revives

Damage that would kill you knocks you down instead. While you're down:

- You crawl, 60% slower, and hold a pistol. If you have no pistol, you're lent the first starting pistol until you get up.
- Your screen turns black and white, and you hear a heartbeat.
- You glow red through walls for everyone, and everyone in the game sees "<name> is downed".
- You lose every perk and every other beneficial effect.
- Zombies ignore you, and nothing can hurt you.
- You still earn points for hits and kills, but you can't buy anything.

You have `downs.bleed_out_ticks`, 600 ticks (30 seconds), to be revived.

To revive a teammate, look at them and hold the use key (O by default) or right-click. The prompt reads "Revive <name>". A bar fills over `downs.revive_ticks`, 60 ticks (3 seconds), or half that with Saint's Brew. Stay within `downs.revive_range`, 2.5 blocks. Letting go, moving out of range, or taking damage starts the bar over. Their bleed-out timer pauses while you revive them. They get up at half health.

You can revive a teammate lying in grass, flowers, or anything else you can walk through. A carpet or a slab is in the way.

**Playing alone.** With Saint's Brew, you start reviving yourself as soon as you go down, which takes the same 3 seconds. Going down takes the perk, so each self-revive needs a new Saint's Brew. You get `downs.solo_self_revives`, 3 by default, in a game.

## Bleeding out and spectating

If nobody revives you in time, you bleed out. A bell tolls for everyone, and you spectate until the next round starts. Then you come back in a start room with your points, but your inventory is replaced with the starting loadout. A death that skips going down, such as falling into the void, also spectates until the next round.

When nobody is left standing, the game is over. After `rounds.game_over_ticks`, 200 ticks (10 seconds), the map resets and everyone gets their inventory back.

## Joining late and reconnecting

If you join while rounds are running, you spectate until the next round starts. Then you come in with the starting loadout and 500 points.

If your connection drops mid-game, you keep your place, points, and perks for `players.reconnect_grace_ticks`, 1200 ticks (1 minute). Reconnect in time and you carry on. If you were down when you dropped, you spectate until the next round instead of bleeding out.

## Power-ups

Zombies a player kills sometimes drop a power-up. It floats at eye height where the zombie died for `powerups.lifetime_ticks`, 600 ticks (30 seconds), and blinks for its last 5 seconds. Walk into it to collect it. Every power-up works for the whole team.

| Power-up | Shown as | What it does |
|---|---|---|
| Max Ammo | Spectral arrow | Refills every gun of every player, in hand or in the inventory. |
| Insta-Kill | Skeleton skull | For 30 seconds, any hit by a player kills a zombie. Kills pay as usual. |
| Double Points | Gold ingot | For 30 seconds, hits, kills, and board repairs pay double. |
| Nuke | TNT | Kills every zombie, for no points, then gives each player 400 points (`powerups.nuke_bonus`). |
| Carpenter | Oak planks | Rebuilds every window in the map, then gives each player 200 points (`powerups.carpenter_bonus`). |
| Fire Sale | Emerald | For 30 seconds, every Mystery Crate location opens and a roll costs 10 points. See [Mystery Crate](Mystery-Crate#fire-sale). |

Timed power-ups show a countdown on the HUD. Picking up one that is already running starts its timer over.

When drops happen:

- Each kill by a player has a 2% chance (`powerups.drop_chance`).
- The team's earned points also trigger drops. Once the team has earned 2000 points (`powerups.drop_increment`), the next kill drops one. The next threshold is 2280 points further on, then about 2599, growing by 14% each time (`powerups.drop_increment_growth`).
- At most 4 drop in a round (`powerups.max_per_round`).
- Once a power-up drops, that same power-up can't drop again until 25 more zombies have died (`powerups.repeat_cooldown_kills`).
- Zombies killed by traps, falls, or a Nuke drop nothing.

## Hound rounds

Every 5 rounds, starting at round 5, is a hound round. Everyone sees "Something is coming. The hounds are loose." and fog closes in.

- Only hellhounds come, no zombies. They're wolves that move 1.5 times as fast as that round's zombies and bite for 3 damage.
- There are three quarters as many as zombies would be, and they spawn 1.5 times as fast.
- They're weak: 2 health in round 5, about 3.8 in round 10, 6.1 in round 15, and 9.9 in round 20.
- The last hound killed drops a Max Ammo, even past the round's drop limit.

The fog lifts when the round ends. Map makers and datapacks can add other special rounds, or turn this one off with `wave_events.disabled`. See [Datapacks](Datapacks).

## Zombies lose limbs

Shooting a zombie's arm or leg can take it off. A limb comes off once the shots that hit it add up to 55% of the zombie's maximum health. It goes with a burst of dark red dust and a squelch.

- An arm coming off changes only how the zombie looks.
- A leg coming off makes the zombie a crawler. It lies low, with a hitbox 0.6 blocks tall, and moves at half its speed.
- A crawler loses no more limbs.

Only gunshots take limbs off, and only from standard Minecraft zombies. Map makers can also send crawlers from the start with the `hellstorm:crawler` mob profile. See [Mob Profiles](Mob-Profiles).

Server owners can turn limb loss off with `dismemberment = false` in `hellstorm-common.toml`, under `[zombies]`. Zombies then keep their limbs, and the client uses Minecraft's own zombie renderer, for mods or resource packs that replace it. The change takes a restart. See [Configuration](Configuration).

## Music and sounds

- A funeral chant plays when the game starts. A sound plays at the end and the start of each round.
- About 90 seconds into a game, give or take 45, a quiet ambient track starts. After it ends, another follows after a similar gap. There are four tracks, and the same one never plays twice in a row. They use the Ambient/Environment volume slider, and stop when you leave or the game ends.
- A power-up dropping makes a sound where it lands. Collecting one plays a growl and a roar to everyone.
- When the Mystery Crate moves, a laugh and wailing play at the spot it left.
- Turning the power on plays a metal door and a generator at the switch.
- Rebuilding a board plays a cha-ching that only you hear.
- A refused purchase plays a sound that only you hear.
- While you're down you hear a heartbeat. Being revived plays two heartbeats to you. Bleeding out tolls a bell for everyone.
- Vending machines hum while they're lit. Putting an item in the upgrader plays an anvil and a whoosh of fire.
