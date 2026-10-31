# Blocks and items

Everything below is in the **Hellstorm Map Tools** creative tab except the Window Barricade, which has no item. You can also `/give` any of them by id:

```
/give @s hellstorm:wall_buy
```

## Blocks

| Block | Id | What it's for | Page |
|---|---|---|---|
| Zombie Spawn Marker | `hellstorm:spawn_marker` | A spot where zombies spawn. Invisible during a game. | [Windows and Spawns](Windows-and-Spawns) |
| Window Barricade | `hellstorm:barricade` | One block of a window, with boards. `/hs zones add window` places it. | [Windows and Spawns](Windows-and-Spawns) |
| Power Switch | `hellstorm:power_switch` | Turns the map's power on for the rest of the game. | [Power and Traps](Power-and-Traps) |
| Vending Machine | `hellstorm:perk_machine` | Sells a perk drink, or any item. Two by two. | [Perk Machines](Perk-Machines) |
| Wall-Buy | `hellstorm:wall_buy` | A plate on a wall that sells one gun or item. | [Wall-Buys](Wall-Buys) |
| Mystery Crate | `hellstorm:mystery_crate` | One place the crate can appear. Two blocks wide. | [Mystery Crate](Mystery-Crate) |
| Dante's Toil | `hellstorm:pap_machine` | The upgrader. Two blocks wide. | [Upgrader](Upgrader) |
| Trap Controller | `hellstorm:trap_controller` | Gives a redstone signal for a while when bought. | [Power and Traps](Power-and-Traps) |
| Room Block | `hellstorm:room_block` | Saves a room into a room pack, for generated maps. | [Generated Maps](Generated-Maps) |
| Room Connector | `hellstorm:connector` | Marks an opening where another room can join. | [Generated Maps](Generated-Maps) |
| Placeholders | `hellstorm:placeholder_wall_buy`, `_vending_machine`, `_mystery_box`, `_upgrader`, `_power_switch` | Stand in for a machine in a room; generation replaces them. | [Generated Maps](Generated-Maps) |

The machines, the spawn marker, and the barricade can't be broken outside creative mode, and drop nothing.

A two-block machine faces you when you place it, with its long side across your view. The second half goes toward the side of the block face you clicked, or the other way if there's no room. The Vending Machine also needs room above both halves. Using or breaking any block of a machine acts on the whole machine.

## Items

| Item | Id | What it's for | Page |
|---|---|---|---|
| Zone Wand | `hellstorm:zone_wand` | Selects boxes for rooms, doors, and windows. | [Getting Started](Getting-Started#select-blocks-with-the-zone-wand) |
| Vigoraid | `hellstorm:vigoraid` | A can of the Vigoraid perk. | [Perk Machines](Perk-Machines) |
| Load-Up | `hellstorm:load_up` | A can of the Load-Up perk. | [Perk Machines](Perk-Machines) |
| Saint's Brew | `hellstorm:saints_brew` | A can of the Saint's Brew perk. | [Perk Machines](Perk-Machines) |

## Perks and effects

Each perk is a mob effect with a potion of the same id. The ids are listed in [Perk Machines](Perk-Machines#the-six-perks).

Two mob effect tags control them. `hellstorm:perks` lists the effects that count as perks. `hellstorm:self_revive` lists the effects that let a solo player revive themselves, which by default is only Saint's Brew. See [Datapacks](Datapacks).

## Player attributes

The perks work through four player attributes. Commands, effects, and other mods can change them too.

| Attribute | Base | Range | What it does | Perk |
|---|---|---|---|---|
| `hellstorm:reload_speed` | 1 | 0.1 to 10 | TacZ reload speed. 2 reloads in half the time. | Load-Up, +1 |
| `hellstorm:revive_speed` | 1 | 0.1 to 10 | Revive speed. | Saint's Brew, +1 |
| `hellstorm:fire_rate` | 1 | 0.1 to 10 | Multiplies a TacZ gun's rounds per minute. | Hellfire, +0.3 |
| `hellstorm:extra_weapon_slots` | 0 | 0 to 9 | Guns carried on top of `players.weapon_slots`. | Off-Hand, +1 |

## Other things Hellstorm registers

- The `hellstorm:power_up` entity, which is a dropped power-up. See [Gameplay](Gameplay#power-ups).
- The **Zombies Builder** world type, an empty void world for building maps. See [Getting Started](Getting-Started#create-a-builder-world).
- Sounds under `hellstorm:`, such as `hellstorm:music.round_start`, which resource packs can replace. See [Compatibility](Compatibility).

Worlds saved by early versions of the mod use `packapunch:` ids. Hellstorm converts them to `hellstorm:` ids when the world loads.
