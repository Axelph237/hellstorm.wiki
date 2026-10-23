# Perk Machines

A vending machine sells a perk. A perk is an effect with no time limit that lasts until you go down. The machine sells a drink, a potion or a perk can, and the player drinks it to get the perk.

## Place a vending machine

1. Take a **Vending Machine** (`hellstorm:perk_machine`) from the Hellstorm Map Tools creative tab.
2. Place it. The machine is two blocks wide and two blocks tall. It faces you, with its long side across your view. The second half goes toward the side of the clicked block you aimed at, or the other way if there's no room. It needs room above both halves.

Using any of its four blocks buys. Breaking any of them removes all four. It can't be broken outside creative mode and drops nothing.

A new machine sells a Vigoraid potion for 2500 points, refuses a second purchase, and needs power.

## The six perks

| Perk | Effect id | What it does |
|---|---|---|
| Vigoraid | `hellstorm:vigorade` | +20 max health (10 hearts). Drinking it heals the added health. |
| Load-Up | `hellstorm:reload` | Reloads TacZ guns twice as fast. |
| Hellfire | `hellstorm:hellfire` | TacZ guns fire 33% faster. This stacks with the upgrader's fire rate. |
| Saint's Brew | `hellstorm:saints_brew` | Revives teammates twice as fast. Playing alone, you revive yourself when you go down. |
| Wandering Spirit | `hellstorm:jockey_energy` | Moves 7% faster. |
| Off-Hand | `hellstorm:off_hand` | One more weapon slot, so 3 guns by default. |

Three effect ids keep older names (`vigorade`, `reload`, `jockey_energy`) so saved maps keep working. Use the ids in commands and datapacks.

Solo self-revive needs Saint's Brew when you go down, and you must be the only player in the game. Going down takes the perk away, so each self-revive needs a new Saint's Brew. You get `downs.solo_self_revives` of them, 3 by default. See [Gameplay](Gameplay#downs-and-revives).

## Drinks a machine can sell

**Potions.** Each perk has a potion, `minecraft:potion` with `Potion` set to the perk's effect id. Each also has splash and lingering potions and tipped arrows, as vanilla potions do.

```
/give @s minecraft:potion{Potion:"hellstorm:hellfire"}
```

**Perk cans.** Two perks come as cans:

| Item | Perk |
|---|---|
| `hellstorm:vigoraid` | Vigoraid |
| `hellstorm:load_up` | Load-Up |

A can is drunk like a potion, in 32 ticks (1.6 seconds), and gives its perk with no time limit. Unlike a potion, it leaves nothing behind. Cans don't stack. Both are in the creative tab.

A machine can sell anything a wall-buy can, not only drinks.

## Set what a machine sells

A vending machine is a kind of wall-buy, so it uses the `/hs wallbuy` commands. Look at any of its blocks, within 8 blocks.

1. Hold the drink in your main hand.
2. Run `/hs wallbuy set <cost> held`.

```
/give @s hellstorm:load_up
/hs wallbuy set 3000 held
```

`set` keeps the machine's power setting. A drink doesn't stack, so buying again defaults to `deny`.

| Command | What it does |
|---|---|
| `/hs wallbuy set <cost> held` | Sells the item in your main hand. |
| `/hs wallbuy repurchase <mode>` | What buying again does. See [Wall-Buys](Wall-Buys#repurchase-modes). |
| `/hs wallbuy power <true\|false>` | Whether it needs power. |
| `/hs wallbuy describe` | Shows its settings in chat. |

You can also use the machine outside a game, in creative mode, with operator permission, to open the same settings screen a wall-buy has. Hold the drink first and click **Sell held**.

## How players buy

1. Look at the machine. The prompt shows the drink's name and price, such as "Vigoraid [2500]". While it needs power and the power is off, it shows "No power".
2. Use it. The price is charged at once. The machine presses its keys and shakes for 32 ticks (1.6 seconds), then the drink goes into your inventory.
3. Drink it.

While a machine vends, other players get "The machine is busy". If your inventory fills up during the vend, you get your points back.

The machine refuses a drink whose effects you all have already, such as "You already have Vigoraid", and charges nothing. There is no prompt in that case.

## Perk limit

You can hold `players.perk_limit` perks at once, 4 by default.

- A machine still sells you a perk when you're at the limit. Drinking it is refused with "You can only hold 4 perks", and the drink stays in your inventory.
- A perk you already have, and effects that aren't perks, don't count.
- A potion that would add two new perks needs room for both.
- Only drinking is checked. Splash and lingering potions and `/effect` can take a player past the limit.

An effect is a perk when it's in the `hellstorm:perks` mob effect tag. A datapack can add its own effects to the tag. See [Datapacks](Datapacks).

## Losing perks

Going down takes away every beneficial effect: perks and buffs such as Resistance. So does dying in a game, leaving the game, logging out, and the game ending. Harmful effects stay.

## Power and lights

A new machine needs power. Turn that off with `/hs wallbuy power false`. See [Power and Traps](Power-and-Traps).

The machine is lit while it can sell: in a running game that includes it, and with the power on if it needs power. Then its screen animates and it hums. It fades between lit and dark over 1 second. Outside a game it's dark.

## Color

The machine's green paint takes the color of what it sells. The color is the item's own tint color, so potions, perk cans, dyed leather armor, and modded items with an item color all count. An item without a color leaves the machine green. Up to 6 copies of the item stand on its shelves behind the glass.

| Perk | Color |
|---|---|
| Vigoraid | `#D33A2C` |
| Load-Up | `#3FAE4A` |
| Hellfire | `#E3A92B` |
| Saint's Brew | `#4AA3DF` |
| Wandering Spirit | `#F2D64B` |
| Off-Hand | `#2F8F5B` |

To give a machine another color, sell a drink with a `CustomPotionColor` tag. For example, this sells a Vigoraid can colored purple:

```
/give @s hellstorm:vigoraid{CustomPotionColor:8388736}
/hs wallbuy set 2500 held
```

## Scripts

A purchase from a vending machine sends `perk_bought` when the drink is handed over, with the player, the item, and the cost. It doesn't send `wall_buy`. See [Game Events](Game-Events).
