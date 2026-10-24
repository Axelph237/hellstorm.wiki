# Wall-buys

A wall-buy is a plate on a wall that sells one item for points, usually a TacZ gun. The plate shows the item the way an item frame does.

Place a **Wall-Buy** (`hellstorm:wall_buy`) on the face of a wall. On a floor or ceiling, it faces you. A new wall-buy sells `tacz:ak47` for 1200 points.

## Set what it sells

Look at the wall-buy and run one of these commands, or use its settings screen (see [Configuration](Configuration#machine-settings)). Costs are whole numbers, 0 or more.

| Command | What it does |
|---|---|
| `/hs wallbuy set <cost> gun <gunId>` | Sells a TacZ gun. Tab completion lists the installed guns. |
| `/hs wallbuy set <cost> held` | Sells copies of the item in your main hand, with its count and NBT. A gun keeps unlimited ammo if it has it. |
| `/hs wallbuy ammo <cost> [upgradedCost]` | Sets the refill price, and the refill price for an upgraded gun. |
| `/hs wallbuy repurchase <mode>` | Sets what buying again does. See [Repurchase modes](#repurchase-modes). |
| `/hs wallbuy power <true\|false>` | Sets whether it sells only while the power is on. Default `false`. |
| `/hs wallbuy describe` | Shows its settings. |

`set` keeps the power setting but resets the repurchase mode and both ammo costs to their defaults, so run it before `ammo` or `repurchase`:

```
/hs wallbuy set 1200 gun tacz:ak47
/hs wallbuy ammo 600 4500
```

| Setting | Default after `set` |
|---|---|
| Ammo cost | Half the cost |
| Upgraded ammo cost | 4500 |
| Repurchase | `refill_ammo` for a TacZ gun, `top_up` for an item that stacks, `deny` for anything else |

Vending machines use the same commands. See [Perk Machines](Perk-Machines).

## Repurchase modes

A player buys again when they already carry a matching item. A gun matches any gun with the same id, upgraded or not. Another item matches the same id with at least the NBT the wall-buy sells.

| Mode | Buying again |
|---|---|
| `refill_ammo` | Charges the ammo cost (or the upgraded ammo cost), fills the magazine and reserve, and chambers a round. A full gun, or one with unlimited ammo, is refused and costs nothing, and a full gun shows no prompt until it has fired. A gun that loads from ammo items gets only its magazine filled. TacZ guns only. |
| `top_up` | Charges the full cost and brings the stack back to the sold count. Refused with "You already have a full stack" if nothing is missing. |
| `duplicate` | Charges the full cost and gives another copy. |
| `deny` | Refused with "You already have this". |

## Buying

Look at the wall-buy and press the use key or right-click. The prompt shows the price of what you'd get, either the full price or the refill price, in red if you can't afford it. There's no prompt when the wall-buy would refuse you anyway, such as a `deny` item you already have.

A refused purchase charges nothing:

| Message | Why |
|---|---|
| Not enough points | You can't afford it. |
| The power must be on | It needs power and the power is off. |
| Hold the gun you want to swap | You're at the gun limit and not holding a gun. |
| Your inventory is full | The item doesn't fit. |
| You already have this | The mode is `deny`. |
| You already have a full stack | The mode is `top_up` and nothing is missing. |
| Join the game to buy this | You aren't in this game. |
| Wait for the game to start | The game is in its lobby or countdown. |

## Weapon slots

A player can carry `players.weapon_slots` TacZ guns, 2 by default, including the starting pistol. Off-Hand adds 1.

- Below the limit, a new gun goes into the inventory.
- At the limit, a new gun replaces the gun in your hand. With no gun in hand, the purchase is refused.

Other items go into the inventory, or the purchase is refused if they don't fit. The [Mystery Crate](Mystery-Crate) follows the same rule.

## Punchable items

Every gun a wall-buy sells can go in the [Upgrader](Upgrader). Another item can only if its NBT has `pap.punchable` and a `pap.punch_id` naming an upgrade definition. To sell one, hold it and sell it as the held item:

```
/give @s minecraft:iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}
/hs wallbuy set 1000 held
```

A purchase sends the `wall_buy` script event. See [Game Events](Game-Events).
