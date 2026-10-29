# Perk machines

A vending machine sells a drink that gives a perk. A perk is an effect that lasts until you go down.

Place a **Vending Machine** (`hellstorm:perk_machine`). It's two blocks wide and two tall. A new machine sells a Vigoraid potion for 2500 points, refuses a second purchase, and needs power.

## The six perks

| Perk | Effect id | What it does |
|---|---|---|
| Vigoraid | `hellstorm:vigorade` | +20 max health (10 hearts), and heals the added health. |
| Load-Up | `hellstorm:reload` | Reloads TacZ guns twice as fast. |
| Hellfire | `hellstorm:hellfire` | TacZ guns fire 33% faster, on top of the upgrader's fire rate. |
| Saint's Brew | `hellstorm:saints_brew` | Revives teammates twice as fast. Playing alone, you revive yourself. |
| Wandering Spirit | `hellstorm:jockey_energy` | Moves 7% faster. |
| Off-Hand | `hellstorm:off_hand` | One more weapon slot. |

Three ids (`vigorade`, `reload`, `jockey_energy`) keep older names so saved maps keep working.

Solo self-revive works only when you're the only player in the game. Going down uses up the Saint's Brew, and you get `downs.solo_self_revives` self-revives a game, 3 by default. See [Gameplay](Gameplay#downs-and-revives).

## Drinks

Each perk has a potion, `minecraft:potion` with `Potion` set to the effect id, plus splash and lingering potions and tipped arrows:

```
/give @s minecraft:potion{Potion:"hellstorm:hellfire"}
```

Vigoraid, Load-Up, Saint's Brew, Off-Hand and Wandering Spirit also come as cans, `hellstorm:vigoraid`, `hellstorm:load_up`, `hellstorm:saints_brew`, `hellstorm:off_hand` and `hellstorm:jockey_energy`. You drink a can in 1.6 seconds, like a potion. It leaves no bottle and doesn't stack. Each can's tooltip says what it does: Vigoraid "Doubles HP", Load-Up "Doubles reload speed", Saint's Brew "Doubles revive speed", Off-Hand "Carries a third gun", Wandering Spirit "Boosts movement speed".

Looking at a vending machine shows its prompt in front of the machine, with the drink's lore on a smaller line under its name and price: the can's own line, or the drink's `Lore` tag if it has one, such as `/give @s hellstorm:load_up{display:{Lore:['"Tastes like iron"']}}`.

A machine can also sell anything a wall-buy can.

## Set what a machine sells

A vending machine is a kind of wall-buy, so it uses the wall-buy's settings screen. Hold the drink, such as `/give @s hellstorm:load_up`, and use the machine as an op in creative mode, outside a game, to open the screen; set its cost and click **Done**. Drinks don't stack, so buying again defaults to `deny`. See [Wall-Buys](Wall-Buys#repurchase-modes) for the other settings and modes.

## Buying

Look at the machine and press the use key. The prompt shows the drink and price, such as "Vigoraid [2500]", or "No power". The machine charges you at once, shakes silently for 1.6 seconds, and puts the drink in your inventory. While it vends, other players get "The machine is busy". If your inventory fills up meanwhile, you get your points back.

If you already have every effect a drink gives, the machine shows no prompt and refuses with a message such as "You already have Vigoraid".

## Perk limit

You can hold `players.perk_limit` perks at once, 5 by default. At the limit, the machine still sells you a drink, but drinking it is refused with "You can only hold 5 perks" and the drink stays in your inventory.

- A perk you already have doesn't count, and neither do effects that aren't perks.
- A potion with two new perks needs room for both.
- Only drinking is checked. Splash and lingering potions and `/effect` can go past the limit.

An effect is a perk when it's in the `hellstorm:perks` mob effect tag, which datapacks can add to. See [Datapacks](Datapacks).

Going down takes away every beneficial effect, including buffs such as Resistance. So do dying, leaving the game, logging out, and the game ending. Harmful effects stay.

## Lights and color

The machine lights up, animates, and hums while it can sell, which means during a game and with the power on if it needs power. Turn off its power requirement with **Needs power** on its settings screen. See [Power and Traps](Power-and-Traps).

The machine takes the color of the item it sells, and shows up to 6 copies on its shelves. Any item with a tint color works, such as potions, cans, and dyed leather armor. An item without one leaves the machine green.

| Perk | Color |
|---|---|
| Vigoraid | `#D33A2C` |
| Load-Up | `#3FAE4A` |
| Hellfire | `#E3A92B` |
| Saint's Brew | `#D6A44F` |
| Wandering Spirit | `#F2D64B` |
| Off-Hand | `#2F8F5B` |

For another color, sell a drink with a `CustomPotionColor` tag. This sells a purple Vigoraid can:

```
/give @s hellstorm:vigoraid{CustomPotionColor:8388736}
```

Then open the machine's settings screen holding it.

A purchase sends the `perk_bought` script event when the drink is handed over, not `wall_buy`. See [Game Events](Game-Events).
