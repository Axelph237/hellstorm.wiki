# Game events

A running game reports what happens in it as events. Scripts receive them through event defs and `events.on`. See [Scripting](Scripting).

Each event arrives as a Lua table with an `event` field holding its name, plus the fields listed below. UUIDs are strings that work as command targets. Lists are indexed from 1. A position is three integer fields, `x`, `y`, and `z`. An optional field is `nil` when the event has no value for it.

## Order

1. `game_start` as the countdown ends, then `round_start` for round 1 on the same tick.
2. During a round, `zombie_spawned`, `zombie_killed`, purchases, power-ups, downs, and revives as they happen.
3. `round_end` when the round's last zombie dies.
4. Before each later round, `wave_event_started` if it's a special round, then `round_start`.
5. `game_end` when no player is left fighting.

## All events

| Event | Fires when |
| --- | --- |
| [`game_start`](#game_start) | The countdown ends and play begins. |
| [`game_end`](#game_end) | No player is left fighting. |
| [`round_start`](#round_start) | A round begins. |
| [`round_end`](#round_end) | The players survive a round. |
| [`wave_event_started`](#wave_event_started) | A special round begins. |
| [`zombie_spawned`](#zombie_spawned) | A game zombie appears. |
| [`zombie_killed`](#zombie_killed) | A game zombie dies. |
| [`player_downed`](#player_downed) | A player goes down. |
| [`player_revived`](#player_revived) | A downed player gets up. |
| [`player_bled_out`](#player_bled_out) | A downed player bleeds out. |
| [`wall_buy`](#wall_buy) | A player buys from a wall-buy. |
| [`mystery_box_opened`](#mystery_box_opened) | The Mystery Crate shows its item. |
| [`mystery_box_moved`](#mystery_box_moved) | The Mystery Crate moves. |
| [`perk_bought`](#perk_bought) | A player buys from a vending machine. |
| [`upgrader_used`](#upgrader_used) | A player puts an item in Dante's Toil. |
| [`door_opened`](#door_opened) | A player buys a door or debris. |
| [`power_on`](#power_on) | The power comes on. |
| [`trap_activated`](#trap_activated) | A player starts a trap. |
| [`powerup_spawned`](#powerup_spawned) | A power-up drops. |
| [`powerup_collected`](#powerup_collected) | A player picks up a power-up. |

## Game and rounds

### `game_start`

It counts as round 1 for an event def's `round_min` and `round_max`, and its table has `round = 1`.

| Field | Type | What it is |
| --- | --- | --- |
| `players` | list of UUID | The players in the game. |

### `game_end`

Fires when every player is down, bled out, or spectating. A solo player reviving themselves with Saint's Brew still counts as fighting.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round the game reached. Between rounds, the round last survived. |

### `round_start`

Fires before the round's first zombie spawns.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round that is starting. |

### `round_end`

Fires when the round has no zombies left to spawn and its last zombie is dead, before the break.

| Field | Type | What it is |
| --- | --- | --- |
| `round` | integer | The round the players survived. |

### `wave_event_started`

Fires just before the special round's `round_start`. See [Datapacks](Datapacks#wave-events).

| Field | Type | What it is |
| --- | --- | --- |
| `wave_event` | id | The wave event, such as `hellstorm:hounds`. |
| `round` | integer | The round that is starting. |

[Scripting](Scripting#bind-an-event-with-an-event-def) explains which round an event def's filter checks.

## Zombies

"Zombie" means any mob the game spawns, whatever its [mob profile](Mob-Profiles).

### `zombie_spawned`

| Field | Type | What it is |
| --- | --- | --- |
| `mob` | UUID | The zombie's entity UUID. |
| `x`, `y`, `z` | integer | The spawn marker's position. |

### `zombie_killed`

Fires however the zombie died, including traps, falls, and the Nuke.

| Field | Type | What it is |
| --- | --- | --- |
| `mob` | UUID | The zombie's entity UUID. |
| `killer` | UUID, optional | The player who killed it. Missing when no player in the game made the kill. |
| `headshot` | boolean | `true` if the killing hit was a TacZ headshot. Always `false` without a `killer`. |
| `melee` | boolean | `true` if the killer hit it directly rather than with a bullet. |
| `x`, `y`, `z` | integer | Where it died. |

## Players

### `player_downed`

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The downed player. |
| `x`, `y`, `z` | integer | Where they went down, or 0, 0, 0 if that isn't known. |

### `player_revived`

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The revived player. |
| `by` | UUID, optional | The teammate who revived them. Missing for a Saint's Brew self-revive. |

### `player_bled_out`

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who bled out. |

## Purchases

The `item` field in purchase events is the gun id for a TacZ gun and the item id for anything else. When more than one item is sold at once, the count comes first, as in `2x minecraft:golden_apple`.

### `wall_buy`

Fires for a purchase from a wall-buy, including an ammo refill. See [Wall-Buys](Wall-Buys).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The buyer. |
| `item` | string | The item sold. |
| `cost` | integer | The points paid. |
| `refill` | boolean | `true` for an ammo refill. |

### `mystery_box_opened`

Fires when a roll ends and the crate shows the item it offers. It doesn't fire when the crate moves instead, or when the roll is refunded because nothing new was left. See [Mystery Crate](Mystery-Crate).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid for the roll. |
| `item` | string | The item offered. |
| `x`, `y`, `z` | integer | The crate block that rolled. |

### `mystery_box_moved`

| Field | Type | What it is |
| --- | --- | --- |
| `x`, `y`, `z` | integer | The location it left. |
| `to` | table | The location it moved to, with its own `x`, `y`, and `z`. |

```lua
events.on("mystery_box_moved", function(e)
  log.info("The crate moved to " .. e.to.x .. " " .. e.to.y .. " " .. e.to.z)
end)
```

### `perk_bought`

Fires when a vending machine hands over its drink. A vending machine purchase doesn't also fire `wall_buy`. See [Perk Machines](Perk-Machines).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The buyer. |
| `item` | string | For a perk, its [effect id](Perk-Machines#the-six-perks), such as `hellstorm:hellfire`. For anything else, the item. |
| `cost` | integer | The points paid. |

### `upgrader_used`

Fires when Dante's Toil takes a player's item. Taking the upgraded item out fires nothing. See [Upgrader](Upgrader).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid. |
| `item` | id | The gun id or item id of the item put in. |

## Map

### `door_opened`

See [Doors and Debris](Doors-and-Debris).

| Field | Type | What it is |
| --- | --- | --- |
| `door` | string | The door's id. |
| `player` | UUID, optional | The player who bought it. |
| `unlocked` | list of string | The rooms the door made reachable. Empty if it opened no new room. |

### `power_on`

A map without a power switch starts with the power on and never fires this. See [Power and Traps](Power-and-Traps).

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID, optional | The player who turned it on. |

### `trap_activated`

| Field | Type | What it is |
| --- | --- | --- |
| `player` | UUID | The player who paid. |
| `x`, `y`, `z` | integer | The trap controller's position. |

## Power-ups

### `powerup_spawned`

Fires one tick after the kill that dropped it. A wave event's last-kill drop fires it too.

| Field | Type | What it is |
| --- | --- | --- |
| `powerup` | id | The power-up, such as `hellstorm:max_ammo`. |
| `x`, `y`, `z` | integer | Where the zombie died. |

### `powerup_collected`

| Field | Type | What it is |
| --- | --- | --- |
| `powerup` | id | The power-up. |
| `player` | UUID | The player who picked it up. |

The mod's power-up ids are listed in [Datapacks](Datapacks#power-ups).
