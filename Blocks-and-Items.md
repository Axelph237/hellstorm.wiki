# Blocks and Items

This page lists every block and item Hellstorm adds, what each is for, and how to get it.

## How to get them

Every item below is in the **Hellstorm Map Tools** creative tab, except the Window Barricade. You can also give one by id:

```
/give @s hellstorm:wall_buy
```

The machines, the spawn marker, and the barricade can't be broken outside creative mode, and they drop nothing when broken. Players in a game are in adventure mode and can't break blocks.

To change a machine's settings, look at it and use its `/hs` commands, or use it outside a game while in creative mode with operator permission to open its settings screen. Anyone else who uses a machine outside a game sees its settings in chat.

## Blocks

| Block | Id | What it's for | Page |
|---|---|---|---|
| Zombie Spawn Marker | `hellstorm:spawn_marker` | A spot where zombies can spawn. It belongs to the room that contains it. During a game it's invisible and has no outline. | [Windows and Spawns](Windows-and-Spawns) |
| Window Barricade | `hellstorm:barricade` | One block of a window opening, with boards that zombies tear off and players rebuild. It has no item. `/hs zones add window` places it. | [Windows and Spawns](Windows-and-Spawns) |
| Power Switch | `hellstorm:power_switch` | A lever that turns the map's power on for the rest of the game. | [Power and Traps](Power-and-Traps) |
| Vending Machine | `hellstorm:perk_machine` | Sells a perk drink, or any item. Two blocks wide and two tall. | [Perk Machines](Perk-Machines) |
| Wall-Buy | `hellstorm:wall_buy` | A plate on a wall that sells one gun or item. | [Wall-Buys](Wall-Buys) |
| Mystery Crate | `hellstorm:mystery_crate` | One place the crate can appear. Gives a random gun or item for points. Two blocks wide. | [Mystery Crate](Mystery-Crate) |
| Dante's Toil | `hellstorm:pap_machine` | The upgrader. Upgrades the item a player holds. Two blocks wide. | [Upgrader](Upgrader) |
| Trap Controller | `hellstorm:trap_controller` | Gives a redstone signal for a while when bought, then cools down. | [Power and Traps](Power-and-Traps) |

## Items

| Item | Id | What it's for | Page |
|---|---|---|---|
| Zone Wand | `hellstorm:zone_wand` | Selects boxes of blocks for rooms, doors, and windows. Right-click sets a corner, and every two corners add a box to the selection. Sneak and right-click to clear the selection. | [Building Rooms](Building-Rooms) |
| Vigoraid | `hellstorm:vigoraid` | A can of the Vigoraid perk. Drink it like a potion. | [Perk Machines](Perk-Machines) |
| Load-Up | `hellstorm:load_up` | A can of the Load-Up perk. Drink it like a potion. | [Perk Machines](Perk-Machines) |

Each block above except the barricade has an item of the same id, which places it.

## Potions and effects

Each perk is an effect, and each has a potion with the same id. The potions also come as splash and lingering potions and tipped arrows, as vanilla potions do. Get one with `/give`:

```
/give @s minecraft:potion{Potion:"hellstorm:saints_brew"}
```

| Perk | Effect and potion id |
|---|---|
| Vigoraid | `hellstorm:vigorade` |
| Load-Up | `hellstorm:reload` |
| Hellfire | `hellstorm:hellfire` |
| Saint's Brew | `hellstorm:saints_brew` |
| Wandering Spirit | `hellstorm:jockey_energy` |
| Off-Hand | `hellstorm:off_hand` |

Two mob effect tags decide what the effects do in a game. `hellstorm:perks` lists the effects that count as perks. `hellstorm:self_revive` lists the effects that let a player alone revive themselves, which is Saint's Brew. See [Perk Machines](Perk-Machines) and [Datapacks](Datapacks).

## Player attributes

Hellstorm adds four attributes to every player. The perks change them, and commands, effects, and other mods can change them like any attribute.

| Attribute | Base | Range | What it does | Changed by |
|---|---|---|---|---|
| `hellstorm:reload_speed` | 1 | 0.1 to 10 | How fast TacZ guns reload. 2 reloads in half the time. | Load-Up, +1 |
| `hellstorm:revive_speed` | 1 | 0.1 to 10 | How fast the player revives teammates. | Saint's Brew, +1 |
| `hellstorm:fire_rate` | 1 | 0.1 to 10 | Multiplies a TacZ gun's rounds per minute. | Hellfire, +0.33 |
| `hellstorm:extra_weapon_slots` | 0 | 0 to 9 | Guns the player can carry on top of `players.weapon_slots`. | Off-Hand, +1 |

## Other things Hellstorm registers

- **Power-up** (`hellstorm:power_up`), the entity a power-up drop floats as. See [Gameplay](Gameplay#power-ups).
- **Zombies Builder**, a world type in the world creation screen. The overworld is empty void, for building maps from nothing. The Nether and the End generate as usual.
- Sounds under `hellstorm:`, such as `hellstorm:music.round_start`. A resource pack can replace them. See [Compatibility](Compatibility).

## Worlds from before the rename

Worlds saved by early versions of the mod carry `packapunch:` ids. Hellstorm maps each one to its `hellstorm:` id when the world loads, including the perks and the crate under their new names, so those worlds open intact.
