# Game Events

A running game reports what happens in it as events. Scripts receive them through event defs and `events.on`. See [Scripting](Scripting) for how to bind them.

Each event arrives as a Lua table. Every table has an `event` field with the event's name. The other fields are listed below for each event.

## Field types

| Type | What it holds |
| --- | --- |
| string | Text. |
| integer | A whole number. |
| boolean | `true` or `false`. |
| UUID | A string such as `"11111111-1111-1111-1111-111111111111"`. Entity UUIDs work as command targets. |
| id | A namespaced id string, such as `"tacz:ak47"` or `"hellstorm:max_ammo"`. |
| list | A Lua list, indexed from 1. |

Positions are three integer fields, `x`, `y`, and `z`, with block coordinates. A field marked optional is missing from the table, so it reads as `nil`, when the event has no value for it.

## The events in order

A game reports events in this order:

1. `game_start` as the countdown ends, then `round_start` for round 1 on the same tick.
2. During a round: `zombie_spawned`, `zombie_killed`, purchases, power-ups, downs, and revives as they happen.
3. `round_end` when the round's last zombie dies.
4. Before each later round: `wave_event_started` if the round is a special round, then `round_start`.
5. `game_end` when no player is left fighting.

## All events

| Event | Fires when |
| --- | --- |
| [`game_start`](#game_start) | The countdown ends and play begins. |
| [`game_end`](#game_end) | The game is lost. |
| [`round_start`](#round_start) | A round begins. |
| [`round_end`](#round_end) | A round is survived. |
| [`zombie_spawned`](#zombie_spawned) | A game zombie appears. |
| [`zombie_killed`](#zombie_killed) | A game zombie dies. |
| [`player_downed`](#player_downed) | A player goes down. |
| [`player_revived`](#player_revived) | A downed player gets up. |
| [`player_bled_out`](#player_bled_out) | A downed player bleeds out. |
| [`wall_buy`](#wall_buy) | A player buys from a wall-buy. |
| [`mystery_box_opened`](#mystery_box_opened) | The Mystery Crate shows its item. |
| [`mystery_box_moved`](#mystery_box_moved) | The Mystery Crate moves. |
| [`perk_bought`](#perk_bought) | A player buys from a perk machine. |
| [`upgrader_used`](#upgrader_used) | A player puts an item in Dante's Toil. |
| [`door_opened`](#door_opened) | A door or debris is bought. |
| [`power_on`](#power_on) | The power comes on. |
| [`trap_activated`](#trap_activated) | A player starts a trap. |
| [`powerup_spawned`](#powerup_spawned) | A power-up drops. |
| [`powerup_collected`](#powerup_collected) | A player picks up a power-up. |
| [`wave_event_started`](#wave_event_started) | A special round begins. |

## Game and rounds

### `game_start`

Fires once, when the countdown ends and the players enter the game. `round_start` for round 1 follows on the same tick. The current round is still 0, so an event def with a `round_min` filter never matches it.

| Field | Type | What it is |
| --- | --- | --- |
| `players` | list of UUID | The players in the game. |

### `game_end`

Fires when no player is left fighting: every player is down, bled out, or spectating. A solo player who is down but reviving themselves with Saint's Brew still counts as fighting. A round filter checks `round`.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round the game reached. Between rounds, the round last survived. |

### `round_start`

Fires as each round begins, before its first zombie spawns. In a special round it comes right after `wave_event_started`. A round filter checks `round`.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round that is starting. |

### `round_end`

Fires when the round has no zombies left to spawn and its last zombie is dead. The break before the next round starts then. A round filter checks `round`.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round that was survived. |

### `wave_event_started`

Fires as a special round begins, just before that round's `round_start`. See the wave events section of [Datapacks](Datapacks). A round filter checks `round`.

| Field | Type | What it is |
| --- | --- | --- |
| `wave_event` | id | The wave event, such as `hellstorm:hounds`. |
| `round` | integer | The round that is starting. |

## Zombies

"Zombie" here means any mob the game spawns, whatever its mob profile. See [Mob Profiles](Mob-Profiles).

### `zombie_spawned`

Fires when a game zombie appears at a spawn marker.

| Field | Type | What it is |
| --- | --- | --- |
| `mob` | UUID | The zombie's entity UUID. |
| `x`, `y`, `z` | integer | The spawn marker's position. |

### `zombie_killed`

Fires when a game zombie dies, however it died: a player's gun or melee, a trap, a fall, or a Nuke.

| Field | Type | What it is |
| --- | --- | --- |
| `mob` | UUID | The zombie's entity UUID. |
| `killer` | UUID, optional | The player who killed it. Missing when no player in the game made the kill, as with traps, falls, and the Nuke. |
| `headshot` | boolean | `true` if the killing hit was a TacZ headshot. Always `false` without a `killer`. |
| `melee` | boolean | `true` if the killer hit it directly rather than with a bullet. |
| `x`, `y`, `z` | integer | Where it died. |

## Players

### `player_downed`

Fires when damage that would kill a player in the game downs them instead.

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The downed player. |
| `x`, `y`, `z` | integer | Where they went down. 0, 0, 0 if the position isn't known. |

### `player_revived`

Fires when a downed player gets back up.

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The revived player. |
| `by` | UUID, optional | The teammate who revived them. Missing when a solo player revived themselves with Saint's Brew. |

### `player_bled_out`

Fires when a downed player's bleed-out time runs out. They spectate until the next round.

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who bled out. |

## Purchases

The `item` field in purchase events describes the item:

- A TacZ gun gives its gun id, such as `tacz:ak47`.
- Any other item gives its item id, such as `minecraft:golden_apple`. If more than one is sold at once, the count comes first, as in `2x minecraft:golden_apple`.

### `wall_buy`

Fires when a player buys a gun or item from a wall-buy, or buys ammo for a gun they already have. See [Wall-Buys](Wall-Buys).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The buyer. |
| `item` | string | The item sold, as described above. |
| `cost` | integer | The points paid. |
| `refill` | boolean | `true` for an ammo refill of a gun the player already had. |

### `mystery_box_opened`

Fires when a Mystery Crate roll ends and the crate shows the item it offers the roller. It doesn't fire when the crate moves instead, or when nothing new was left for the roller and the roll is refunded. See [Mystery Crate](Mystery-Crate).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid for the roll. |
| `item` | string | The item offered, as described above. |
| `x`, `y`, `z` | integer | The position of the crate block that rolled. |

### `mystery_box_moved`

Fires when the Mystery Crate leaves one location for another.

| Field | Type | What it is |
| --- | --- | --- |
| `x`, `y`, `z` | integer | The location it left. |
| `to` | table | The location it moved to, with its own `x`, `y`, and `z` fields. |

```lua
events.on("mystery_box_moved", function(e)
  log.info("The crate moved to " .. e.to.x .. " " .. e.to.y .. " " .. e.to.z)
end)
```

### `perk_bought`

Fires when a player buys from a perk machine. See [Perk Machines](Perk-Machines).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The buyer. |
| `item` | string | For a perk, the potion id from the table below. For anything else a machine sells, the item as described above. |
| `cost` | integer | The points paid. |

| Perk | `item` |
| --- | --- |
| Vigoraid | `hellstorm:vigorade` |
| Load-Up | `hellstorm:reload` |
| Hellfire | `hellstorm:hellfire` |
| Saint's Brew | `hellstorm:saints_brew` |
| Off-Hand | `hellstorm:off_hand` |
| Wandering Spirit | `hellstorm:jockey_energy` |

### `upgrader_used`

Fires when a player pays Dante's Toil and it takes their item. The upgraded item comes out later and gets no event of its own. See [Upgrader](Upgrader).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid. |
| `item` | id | The item put in: the gun id for a TacZ gun, the item id for anything else. |

## Map

### `door_opened`

Fires when a player buys a door or debris and it opens. See [Doors and Debris](Doors-and-Debris).

| Field | Type | What it is |
| --- | --- | --- |
| `door` | string | The door's id. |
| `player` | UUID, optional | The player who bought it. |
| `unlocked` | list of string | The zones the door made reachable, by zone id. Empty if it opened no new zone. |

### `power_on`

Fires when a player throws the power switch. A map without a power switch starts with the power on and doesn't fire this event. See [Power and Traps](Power-and-Traps).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID, optional | The player who turned it on. |

### `trap_activated`

Fires when a player pays for a trap and it starts. See [Power and Traps](Power-and-Traps).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid. |
| `x`, `y`, `z` | integer | The position of the trap's controller block. |

## Power-ups

### `powerup_spawned`

Fires when a power-up drops into the world, one tick after the kill that dropped it. A special round's last-kill drop fires it too.

| Field | Type | What it is |
| --- | --- | --- |
| `powerup` | id | The power-up, such as `hellstorm:max_ammo`. |
| `x`, `y`, `z` | integer | Where the zombie died. |

### `powerup_collected`

Fires when a living player in the game picks up a power-up.

| Field | Type | What it is |
| --- | --- | --- |
| `powerup` | id | The power-up. |
| `player` | UUID | The player who picked it up. |

The mod's own power-ups are `hellstorm:max_ammo`, `hellstorm:insta_kill`, `hellstorm:double_points`, `hellstorm:nuke`, `hellstorm:carpenter`, and `hellstorm:fire_sale`. Datapacks can add more. See [Datapacks](Datapacks).
