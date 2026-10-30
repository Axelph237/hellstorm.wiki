# Gameplay

Numbers on this page are defaults. The setting behind each one is in code font, and [Configuration](Configuration) lists them all. Health is in health points, 2 to a heart, and a player has 20.

The use key is O by default, and you can rebind it in **Controls** under **Hellstorm**. Wherever this wiki says "use", right-click works too.

## Join a game

The `/hs game` commands are in [Getting Started](Getting-Started#start-a-game). A game holds up to 4 players (`players.max_players`).

Until the countdown ends, you're only on the roster. You keep your inventory, game mode, and effects, and you can't buy, earn points, or be hurt. The countdown lasts 5 seconds (`rounds.countdown_ticks`).

When it ends, the game saves your inventory, effects, position, and game mode, and puts you in a start room in adventure mode with the starting loadout:

| Starting with | Default | Setting |
|---|---|---|
| Points | 500 | `economy.starting_points` |
| Guns | `tacz:m1911`, with an endless reserve shown as ∞ (you still reload) | `players.starting_guns`, `players.starting_guns_unlimited_ammo` |
| Items | An iron sword | `players.starting_items` |

When you leave or the game ends, you get back exactly what was saved.

In a game you can only use Hellstorm's blocks: wall-buys, machines, and the rest. Doors, trapdoors, levers, buttons, and chests don't open or move. A map's datapack can allow some blocks by adding them to the block tag `hellstorm:usable_in_game`, in `data/hellstorm/tags/blocks/usable_in_game.json`.

The HUD shows the round in Roman numerals and the zombies left at the top left. A row for each player sits in the middle of the right side: their points (as $1500), the first 6 letters of their name, and their face. A player's face turns red while they're down and becomes a skeleton's once they're dead. Your points are gold. Every part of the HUD can be moved or hidden in the [client config](Configuration), and the player board can read the other way.

## Rounds

A round ends when its last zombie dies. The next starts 5 seconds later (`rounds.intermission_ms`).

These are the numbers for one player. Each extra player adds zombies.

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

- Health grows by 15 a round to round 9, then by 10% a round.
- Zombies run from round 5 (`rounds.run_from_round`) and sprint from round 9 (`rounds.sprint_from_round`).
- At most 24 are alive at once (`rounds.max_alive`).
- In round 1 a zombie spawns every 2 seconds. The wait shrinks 5% a round, down to 0.1 seconds.
- A zombie hits for 4 damage.

Zombies break in through windows, tearing off a board every 1.5 seconds (`windows.tear_ticks`). To rebuild one, look at it and hold use. A board goes back every 0.75 seconds. See [Windows and Spawns](Windows-and-Spawns).

## Points

| You earn | Points | Setting |
|---|---|---|
| A hit that doesn't kill | 10 | `economy.hit` |
| A kill | 60 | `economy.kill` |
| A headshot kill | 100 | `economy.headshot_kill` |
| A melee kill | 130 | `economy.melee_kill` |
| A board rebuilt | 10, up to 100 a window and 500 a round | `economy.repair`, `economy.repair_cap_per_window`, `economy.repair_cap_per_round` |

The killing hit pays only the kill amount. Double Points doubles everything here. Kills by a trap, a fall, or a Nuke pay nothing.

A machine's prompt shows its price, in red when you can't afford it. A refused purchase never charges you.

## Health

Vanilla regeneration is off, and your food stays at 17 so you can always sprint. After 4 seconds without damage (`downs.regen_delay_ticks`), you heal 4 health a second (`downs.regen_per_second`). You take 15% of the usual knockback (`players.knockback_reduction`). Teammates can't hurt you unless the server turns on friendly fire (`players.friendly_fire`).

## Downs and revives

Damage that would kill you knocks you down instead. While you're down:

- You crawl, 60% slower, holding a pistol. If you have none, you borrow the first starting pistol until you get up.
- Your screen turns black and white. Everyone sees "<name> is downed", and you glow red through walls.
- You lose every perk and every other beneficial effect.
- Zombies ignore you, and nothing can hurt you.
- You still earn points, but you can't buy anything.

You have 30 seconds to be revived (`downs.bleed_out_ticks`).

To revive a teammate, look at them and hold use. The bar takes 3 seconds (`downs.revive_ticks`), or half that with Saint's Brew. Stay within 2.5 blocks (`downs.revive_range`). Letting go, moving away, or taking damage restarts the bar. Their bleed-out timer pauses while you revive them, and they get up at half health. Grass and flowers don't block a revive, but a carpet or slab does.

**Playing alone.** With Saint's Brew, you start reviving yourself as soon as you go down. Going down takes the perk, so each self-revive needs a new one. You get 3 per game (`downs.solo_self_revives`).

## Bleeding out and spectating

If nobody revives you in time, you bleed out and spectate until the next round. You then come back in a start room with your points and a fresh starting loadout. A death that skips going down, such as falling into the void, works the same way.

When nobody is left standing, the game is over. After 10 seconds (`rounds.game_over_ticks`), the map resets and everyone gets their inventory back.

## Joining late and reconnecting

If you join mid-game, you spectate until the next round, then come in with the starting loadout and 500 points.

If you disconnect, you keep your place, points, and perks for 1 minute (`players.reconnect_grace_ticks`). If you were down, you spectate until the next round instead of bleeding out.

## Power-ups

Zombies that players kill sometimes drop a power-up. It floats where the zombie died for 30 seconds (`powerups.lifetime_ticks`), blinking for the last 5. Walk into it to collect it. Every power-up works for the whole team.

| Power-up | Shown as | What it does |
|---|---|---|
| Max Ammo | Spectral arrow | Refills every gun of every player. |
| Insta-Kill | Skeleton skull | For 30 seconds, any hit kills a zombie. Kills pay as usual. |
| Double Points | Gold ingot | For 30 seconds, hits, kills, and repairs pay double. |
| Nuke | TNT | Kills every zombie for no points, then gives each player 400 (`powerups.nuke_bonus`). |
| Carpenter | Oak planks | Rebuilds every window, then gives each player 200 (`powerups.carpenter_bonus`). |
| Fire Sale | Emerald | For 30 seconds, every Mystery Crate location opens and a roll costs 10. See [Mystery Crate](Mystery-Crate#fire-sale). |

Timed power-ups show a countdown on the HUD. Picking up one that's already running restarts its timer.

When drops happen:

- Each kill has a 2% chance (`powerups.drop_chance`).
- Points also trigger drops. Once the team earns 2000 points (`powerups.drop_increment`), the next kill drops one. Each threshold after that is 14% bigger (`powerups.drop_increment_growth`).
- At most 4 drop per round (`powerups.max_per_round`).
- The same power-up can't drop again until 25 more zombies die (`powerups.repeat_cooldown_kills`).
- Kills by traps, falls, or a Nuke drop nothing.

## Hound rounds

Every 5th round, from round 5, is a hound round. Fog closes in and everyone sees "Something is coming. The hounds are loose."

- Only hellhounds come. They're half again the size of a wolf, move twice as fast as that round's zombies, and bite for 3.
- There are three quarters as many as zombies would be, spawning 1.5 times as fast.
- They're weak: 2 health in round 5, 3.8 in round 10, 6.1 in round 15, and 9.9 in round 20.
- The last hound drops a Max Ammo, even past the drop limit.

Datapacks can add other special rounds or turn this one off. See [Datapacks](Datapacks#wave-events).

## Runners

One zombie in ten is a runner (`rounds.runner_chance`). A runner moves 0.6 of the way from a player's walking speed to their sprint, about 5.1 blocks a second, unless its round already makes it faster. A sprinting player still outruns it. When a round's last zombie is the only one left, it becomes a runner too. A crawler can be a runner: it moves at 0.75 of a runner's speed.

## Zombies lose limbs

A limb comes off once the gunshots that hit it add up to 55% of the zombie's max health.

- A lost arm only changes how the zombie looks.
- A lost leg makes it a crawler, 0.6 blocks tall and moving at 0.75 of its speed. Crawlers lose no more limbs.

Only gunshots take limbs, and only from plain `minecraft:zombie` mobs. Server owners can turn this off with `dismemberment` (see [Compatibility](Compatibility#the-zombie-renderer)).

## Music and sounds

- A funeral chant plays quietly when the game starts, and a sound plays at the start and end of each round.
- About 90 seconds in, give or take 45, a quiet ambient track starts, and another follows after a similar gap. There are four, and none plays twice in a row. They use the Music slider. Minecraft's own music stops while one plays, and doesn't start over it.
- A dropped power-up makes a sound where it lands. Collecting one plays a growl and a roar to everyone.
- When the Mystery Crate moves, a laugh and wailing play where it was.
- Turning the power on plays a metal door and a generator at the switch.
- A zombie tearing a board off makes a bang and a wooden clatter at the window, heard by everyone nearby.
- Rebuilding a board and a refused purchase each play a sound only you hear.
- While you're down you hear a heartbeat. Bleeding out tolls a bell for everyone.
- Vending machines hum while lit. The upgrader plays an anvil and a whoosh of fire.
