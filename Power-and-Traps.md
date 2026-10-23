# Power and Traps

A map can have a power switch that players pay to pull, and traps that players pay to set off. Some machines work only once the power is on. A trap gives a redstone signal for a while, and you build what the signal does.

## The power switch

### Place a power switch

1. Take a **Power Switch** (`hellstorm:power_switch`) from the Hellstorm Map Tools creative tab.
2. Place it like a lever, on a wall, floor, or ceiling.
3. To charge for it, look at it and run `/hs power cost <points>`.

| Command | What it does |
|---|---|
| `/hs power cost <points>` | Sets the price, 0 or more. 0 makes it free, which is the default. |

The command acts on the switch you're looking at, within 8 blocks, and needs operator permission. Outside a game, in creative mode, with operator permission, you can use the switch to open its settings screen instead. Anyone else who uses it outside a game sees its price in chat. A map can have more than one switch.

### Turn the power on

In a game, a player looks at the switch, sees "Power" and its price, and uses it. Then:

- The power is on for the rest of the game.
- Every power switch in the map flips on.
- The switch plays a metal door and a generator starting up, heard near the switch.
- Everyone sees "The power is on".

Once the power is on, the switch refuses with "The power is already on". Like a lever, a switch that is on powers redstone, so you can wire lights or doors to it. When the game ends, every switch flips back off and the power goes off.

A map with no power switch has the power on from the start.

### What needs power

| Machine | Needs power |
|---|---|
| [Upgrader](Upgrader) | Always. |
| [Vending machine](Perk-Machines) | By default. Change it with `/hs wallbuy power <true\|false>`. |
| Trap | By default. Change it with `/hs trap power <true\|false>`. |
| [Wall-buy](Wall-Buys) | Not by default. Change it with `/hs wallbuy power <true\|false>`. |
| [Door or debris](Doors-and-Debris) | Only if you mark it. |
| [Mystery Crate](Mystery-Crate) | Never. |

While the power is off, anything that needs it shows "No power" in red instead of its price, and refuses with "The power must be on". Nothing is charged.

## Traps

A trap is a **Trap Controller** block. When a player buys it, it gives a redstone signal for a set time, then cools down before it can be bought again. You build the part that hurts zombies, such as dispensers, pistons, TNT, or fire, and wire it to the controller.

### The trap's cycle

1. **Ready.** The prompt shows the trap's name and price. A player can buy it.
2. **Active.** The signal is on for the active time. The lamp face lights up and the block gives off light level 9.
3. **Cooling down.** The signal is off. After the cooldown, it's ready again. A cooldown of 0 makes it ready at once.

While it's active or cooling down, there's no prompt. Using it then says "Trap is already running" or "Trap is cooling down (12s)", with the trap's name.

Zombies killed by a trap pay no points and drop no power-ups. When the game ends, every trap goes back to ready with its signal off.

### Trap settings

Each command acts on the trap controller you're looking at, within 8 blocks, and needs operator permission.

| Command | Default | Limits | What it sets |
|---|---|---|---|
| `/hs trap name <text>` | "Trap" | 1 to 32 characters | The name players see. The rest of the line is the name, so it can have spaces. |
| `/hs trap name default` | | | Clears the name back to "Trap". |
| `/hs trap cost <points\|default>` | `traps.default_cost`, 1000 | 0 or more | The price. |
| `/hs trap active <ticks\|default>` | `traps.default_active_ticks`, 200 (10 seconds) | 1 to 72000 | How long the signal stays on. |
| `/hs trap cooldown <ticks\|default>` | `traps.default_cooldown_ticks`, 600 (30 seconds) | 0 to 72000 | How long it waits before it can be bought again. |
| `/hs trap power <true\|false>` | `true` | | Whether it needs power. |
| `/hs trap signal <strength>` | 15 | 1 to 15 | The redstone signal strength. |
| `/hs trap describe` | | | Shows the trap's settings and its current phase in chat. |

`default` puts a cost or a time back to the game's setting, so the trap follows it if the setting changes. There are 20 ticks in a second.

The same settings are on the trap's settings screen. Outside a game, in creative mode, with operator permission, use the trap with an empty hand or an item that isn't a block. Using it with a block in hand changes its look instead (see below).

### Redstone output

While active, the controller gives its signal strength on every side, and strongly powers every block it touches. Redstone dust next to it carries the signal. A solid block next to it is strongly powered, so that block powers dust, lamps, and other parts beside it.

The signal stays on for the whole active time, like a held button. A dispenser fires once when its signal turns on. To fire it more than once, let the trap's signal switch on a redstone clock.

### Wire a trap

1. Build the part that hurts zombies where they walk, for example dispensers or pistons.
2. Place a Trap Controller (`hellstorm:trap_controller`) where players can reach it, often set into a wall. Its lamp face points at you when you place it.
3. Run redstone from the controller to the trap. To limit how far dust carries the signal, lower it with `/hs trap signal`.
4. Name it, and set its cost and timing:

   ```
   /hs trap name Fire Pit
   /hs trap cost 1000
   /hs trap active 200
   /hs trap cooldown 600
   ```

5. To hide the controller in the wall, give it the wall's look (below).
6. Start a game, turn the power on if the trap needs it, and buy the trap to test it.

While you hold a map tool such as the Zone Wand, each trap nearby gets an outline: green when ready, red while active, and orange while cooling down.

### Change a trap's look

A trap controller can look like another block, so it blends into the wall around it.

- Outside a game, in creative mode, use the trap while holding a full, solid block. The trap now looks like that block on every side, lamp face included. Logs and other blocks keep the way they would face if placed from that click.
- To undo, sneak and use the trap with an empty hand.

Glass, slabs, other machines, and anything that isn't a full solid block are refused. Players find a disguised trap by its prompt. The look is saved with the trap and travels with map exports.

## Settings

These are game settings. See [Configuration](Configuration).

| Setting | Default | Meaning |
|---|---|---|
| `traps.default_cost` | 1000 | Price of a trap that doesn't set its own. |
| `traps.default_active_ticks` | 200 | How long the signal stays on. |
| `traps.default_cooldown_ticks` | 600 | How long a trap cools down. |

## Scripts

Turning the power on sends `power_on`. Buying a trap sends `trap_activated` with the player and the trap's position. See [Game Events](Game-Events).
