# Power and traps

A map can have a power switch that players pay to turn on, and traps that players pay to set off. Some machines work only once the power is on. A trap gives a redstone signal for a while, and you build what the signal does.

## The power switch

Place a **Power Switch** (`hellstorm:power_switch`) like a lever. It's free by default. To charge for it, look at it and run `/hs power cost <points>`, or use its settings screen (see [Configuration](Configuration#machine-settings)). A map can have more than one switch.

In a game, a player buys the switch like any machine. The power then stays on for the rest of the game. Every switch in the map flips on, a generator starts up at the switch, and everyone sees "The power is on". After that the switch refuses with "The power is already on".

A switch that is on powers redstone like a lever, so you can wire lights or doors to it. When the game ends, every switch flips off again.

A map with no power switch has the power on from the start.

### What needs power

| Machine | Needs power |
|---|---|
| [Upgrader](Upgrader) | Always. |
| [Vending machine](Perk-Machines) | By default. Change it with `/hs wallbuy power`. |
| Trap | By default. Change it with `/hs trap power`. |
| [Wall-buy](Wall-Buys) | Only if you set it with `/hs wallbuy power`. |
| [Door or debris](Doors-and-Debris) | Only if you set it with `/hs zones set door <door> power true`. |
| [Mystery Crate](Mystery-Crate) | Never. |

While the power is off, these show "No power" instead of a price and refuse with "The power must be on", charging nothing.

## Traps

A trap is a **Trap Controller** (`hellstorm:trap_controller`). When a player buys it, it gives a redstone signal for a set time, then cools down. You build the part that hurts zombies, such as dispensers, pistons, TNT, or fire, and wire it to the controller.

| Phase | What happens |
|---|---|
| Ready | The prompt shows the trap's name and price. |
| Active | The signal is on. The lamp face lights up, with light level 9. Using it says "Trap is already running". |
| Cooling down | The signal is off. Using it says "Trap is cooling down (12s)". A cooldown of 0 skips this phase. |

Zombies killed by a trap pay no points and drop no power-ups. When the game ends, every trap goes back to ready.

### Trap settings

Look at the controller and run these, or use its settings screen. `default` makes the trap follow the [server config](Configuration) value, even if it changes later. Times are in ticks, 20 to a second.

| Command | Default | Limits |
|---|---|---|
| `/hs trap name <text\|default>` | "Trap" | 1 to 32 characters, spaces allowed |
| `/hs trap cost <points\|default>` | `traps.default_cost`, 1000 | 0 or more |
| `/hs trap active <ticks\|default>` | `traps.default_active_ticks`, 200 | 1 to 72000 |
| `/hs trap cooldown <ticks\|default>` | `traps.default_cooldown_ticks`, 600 | 0 to 72000 |

Larger values are refused.
| `/hs trap power <true\|false>` | `true` | |
| `/hs trap signal <strength>` | 15 | 1 to 15 |
| `/hs trap describe` | | Shows the settings and current phase. |

To open the settings screen, use the trap with an empty hand or an item that isn't a block. Using it with a block changes its look instead (see [Disguise a trap](#disguise-a-trap)).

### Redstone output

While active, the controller sends its signal strength out of every side and strongly powers the blocks it touches, so dust, lamps, and parts beside those blocks get the signal too. The signal stays on for the whole active time, like a held button. A dispenser fires only once when its signal turns on, so to fire it repeatedly, have the trap switch on a redstone clock. Lower `/hs trap signal` to limit how far dust carries the signal.

### Example

```
/hs trap name Fire Pit
/hs trap cost 1000
/hs trap active 200
/hs trap cooldown 600
```

While you hold a map tool such as the Zone Wand, nearby traps get an outline. It's green when ready, red while active, and orange while cooling down.

### Disguise a trap

Outside a game in creative mode, use the trap while holding a full, solid block. The trap then looks like that block on every side, lamp face included, and blends into the wall. Players find it by its prompt. To undo, sneak and use it with an empty hand. Glass, slabs, and other machines don't work. Map exports keep the look.

Turning the power on sends the `power_on` script event, and buying a trap sends `trap_activated`. See [Game Events](Game-Events).
