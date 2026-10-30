# Wall-buys

A wall-buy is a plate on a wall that sells one item for points, usually a TacZ gun. The plate shows the item the way an item frame does, and grows to fit it: a rifle gets a long plate, and nothing gets one smaller than three quarters of a block square. The plate looks like the block it's on, so a wall-buy blends into its wall, and the gun glows gold when you're within 5 blocks, never through a wall.

Place a **Wall-Buy** (`hellstorm:wall_buy`) on the face of a wall. On a floor or ceiling, it faces you. A new wall-buy sells `tacz:ak47` at its default price, 1200 points unless a datapack says otherwise (see [Default prices](#default-prices)).

## Set what it sells

Hold the item to sell, then use the wall-buy as an op in creative mode, outside a game, to open its settings screen (see [Configuration](Configuration#machine-settings)). To sell a TacZ gun, hold one: `/hs give <gun>` gives you any installed gun. The screen sets:

| Setting | What it does |
|---|---|
| Sells | The held item, copied with its count and NBT. A gun keeps unlimited ammo if it has it. **Sell held** also fills in the item's cost, buying again and ammo costs from its [default prices](#default-prices), if it has them. Every gun in TacZ's default gun pack and every perk can does. |
| Cost | The price, a whole number, 0 or more. |
| Ammo cost, Upgraded ammo | The refill price, and the refill price for an upgraded gun. Defaults: half the cost, and 4500. |
| Buying again | What buying again does. See [Repurchase modes](#repurchase-modes). Default `refill_ammo` for a TacZ gun, `top_up` for an item that stacks, `deny` for anything else. |
| Needs power | Whether it sells only while the power is on. Default off. |

Vending machines use the same screen. See [Perk Machines](Perk-Machines).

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
```

Then open the wall-buy's settings screen holding it.

A purchase sends the `wall_buy` script event. See [Game Events](Game-Events).

## Default prices

These are the prices the mod's [purchase default](Datapacks#purchase-defaults) files give a wall-buy or vending machine when it's set to sell the item. A datapack can change one by overriding its file, or price a gun from another gun pack by adding a file for it.

### Guns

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

### Perk cans

With `deny`, a player carrying a can can't buy another. A can whose perk they already have is refused anyway, whatever its file says.

| Item | Cost | Buying again |
|---|---|---|
| `hellstorm:vigoraid` (Vigoraid) | 2500 | `deny` |
| `hellstorm:load_up` (Load-Up) | 3000 | `deny` |
| `hellstorm:saints_brew` (Saint's Brew) | 1500 | `deny` |
