# Wall-Buys

A wall-buy is a plate on a wall that sells one item for points. It usually sells a TacZ gun and refills its ammo when a player buys it again, but it can sell any item. The item is drawn on the plate, the way an item frame shows it.

## Place a wall-buy

1. Take a **Wall-Buy** (`hellstorm:wall_buy`) from the Hellstorm Map Tools creative tab.
2. Click the face of a wall. The plate lies flat against that face. On a floor or ceiling, it faces you.
3. Look at the plate and set what it sells, with a command or the settings screen.

A new wall-buy sells `tacz:ak47` for 1200 points. Like every machine, a wall-buy can't be broken outside creative mode and drops nothing.

## Set what it sells with commands

Each command acts on the wall-buy you're looking at, within 8 blocks. The commands need operator permission (level 2). Costs are whole numbers, 0 or more.

| Command | What it does |
|---|---|
| `/hs wallbuy set <cost> gun <gunId>` | Sells the TacZ gun `<gunId>` for `<cost>`. Tab completion lists the installed guns. |
| `/hs wallbuy set <cost> held` | Sells copies of the item in your main hand. A TacZ gun is sold as that gun, and keeps unlimited ammo if it has it. Any other item is sold with its count and NBT. |
| `/hs wallbuy ammo <cost> [upgradedCost]` | Sets what a refill costs, and optionally what a refill costs on an upgraded copy of the gun. |
| `/hs wallbuy repurchase <mode>` | Sets what buying again does: `refill_ammo`, `top_up`, `duplicate`, or `deny`. |
| `/hs wallbuy power <true\|false>` | Sets whether it sells only while the power is on. |
| `/hs wallbuy describe` | Shows its settings in chat. |

`set` resets the repurchase mode to the default for the new item, and resets both ammo costs to their defaults. It keeps the power setting. Run `set` first, then `ammo` or `repurchase`.

```
/hs wallbuy set 1200 gun tacz:ak47
/hs wallbuy ammo 600 4500
```

The defaults that `set` applies:

| Setting | Default |
|---|---|
| Ammo cost | Half the cost |
| Upgraded ammo cost | 4500 |
| Repurchase | `refill_ammo` for a TacZ gun, `top_up` for an item that stacks, `deny` for anything else |
| Needs power | No |

The same commands work on a vending machine. See [Perk Machines](Perk-Machines).

## Set what it sells with the settings screen

Outside a game, in creative mode, with operator permission, use the wall-buy. Its settings screen opens. Hold the item you want to sell before you open it.

| Row | What it sets |
|---|---|
| Sells | The current item. |
| Sell held | Switches to the item in your hand. Shown only while you hold something. |
| Cost | The price. |
| Needs power | Yes or No. |
| Buying again | Refill ammo, Top up the stack, Sell another, or Refuse. Refill ammo is offered only for TacZ guns. |
| Ammo cost, Upgraded ammo | Refill prices. Shown only when buying again refills ammo. |

Saving goes through the same checks as the commands. Anyone else who uses a wall-buy outside a game sees its settings in chat.

## Repurchase modes

A player "buys again" when they already carry a matching item anywhere in their inventory or offhand. A gun matches any gun with the same id, upgraded or not. Another item matches the same item id carrying at least the NBT the wall-buy was set with.

| Mode | Screen name | Buying again |
|---|---|---|
| `refill_ammo` | Refill ammo | Charges the ammo cost, or the upgraded ammo cost if the gun is upgraded, and fills the magazine and the reserve. TacZ guns only. |
| `top_up` | Top up the stack | Charges the full cost and adds what's missing to bring the player back to the sold count. Refused with "You already have a full stack" if nothing is missing. |
| `duplicate` | Sell another | Charges the full cost and gives another copy. |
| `deny` | Refuse | Refused with "You already have this". |

A refill charges the ammo cost even when the gun is already full.

## Power

A wall-buy doesn't need power unless you set it with `/hs wallbuy power true`. While the power is off, its prompt says "No power" and a purchase is refused. See [Power and Traps](Power-and-Traps).

## How players buy

1. Look at the wall-buy. The prompt shows the item's name and the price of what a use would do: the full price to buy it, or the ammo price to refill it. The price is red when you can't afford it.
2. Right-click the wall-buy, or press the Hellstorm use key (O by default).

There is no prompt when the wall-buy would refuse you anyway, for example a `deny` item you already have.

A refused purchase charges nothing. The reason shows in red:

| Message | Why |
|---|---|
| Not enough points | The price is more than you have. |
| The power must be on | The wall-buy needs power and the power is off. |
| Hold the gun you want to swap | You're at the gun limit and not holding a gun. See below. |
| Your inventory is full | The item doesn't fit. |
| You already have this | The mode is `deny` and you have one. |
| You already have a full stack | The mode is `top_up` and nothing is missing. |
| Join the game to buy this | You aren't playing in this game. |
| Wait for the game to start | The game is still in its lobby or countdown. |

## Weapon slots

A player can carry `players.weapon_slots` TacZ guns, 2 by default. The Off-Hand perk adds 1. The starting pistol counts.

- Below the limit, a bought gun goes into the inventory.
- At the limit, a bought gun replaces the gun in your hand.
- At the limit with no gun in your hand, the purchase is refused with "Hold the gun you want to swap".

Items that aren't guns go into the inventory. If they don't all fit, the purchase is refused. The [Mystery Crate](Mystery-Crate) gives guns through the same rule.

## Punchable items

Every TacZ gun a wall-buy sells can go in the [Upgrader](Upgrader). Other items can't, unless their NBT has `pap.punchable` set and a `pap.punch_id` that names an upgrade definition. To sell such an item, give yourself one with that NBT, then sell it as the held item:

```
/give @s minecraft:iron_sword{pap:{punchable:1b,punch_id:"hellstorm:iron_sword"}}
/hs wallbuy set 1000 held
```

The default Mystery Crate pool leaves out every gun the map's wall-buys sell. See [Mystery Crate](Mystery-Crate).

## Scripts

A purchase from a wall-buy sends the `wall_buy` event, with the player, the item id, the cost, and whether it was a refill. See [Game Events](Game-Events).
