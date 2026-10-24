# Compatibility

## Requirements

| Requirement | Version | Notes |
| --- | --- | --- |
| Minecraft | 1.20.1 | |
| Forge | 47 or newer | Hellstorm is built against Forge 47.4.10. NeoForge for 1.20.1 also loads it. |
| TacZ (Timeless and Classics Zero) | 1.1.8 or newer | Required on the client and the server. Hellstorm is built against 1.1.8-hotfix2. |
| GeckoLib | 4.8 or newer, below 5.0 | Bundled. |
| LuaJ | 3.0.8-figura | Bundled. |
| Java | 17 | |

Install the Hellstorm jar, not the `-slim` jar, which has no bundled libraries. If another mod bundles a newer GeckoLib 4, Forge loads only one copy.

Hellstorm patches some TacZ classes as the game loads. A TacZ release that changes them can stop the game from starting, even inside the allowed version range. If that happens after a TacZ update, go back to 1.1.8.

## TacZ gun packs

Hellstorm reads guns from TacZ's gun index, so guns from any loaded gun pack work like the default ones. They show up in command suggestions, the Mystery Crate's default pool, and Dante's Toil.

- Hellstorm stores reserve ammo on the gun, so players don't carry ammo items. Guns that feed from the inventory, such as TacZ's minigun, fire straight from that reserve and never reload, so Hellstorm gives them one more magazine of it: 150 rounds for the minigun at the default `players.reserve_magazines` of 4.
- Hellstorm ships [gun balance](Datapacks#gun-balance) only for TacZ's default guns. Guns from other packs keep their own damage and ammo until a datapack adds balance for them.
- A downed player draws a gun of TacZ type `pistol`, or borrows the first pistol in `players.starting_guns`.

Maps name guns by id, so every server that plays a map needs the guns it sells. If you remove TacZ's default gun pack, change `players.starting_guns`, which defaults to `tacz:m1911`.

## The zombie renderer

With `dismemberment` on, the default, Hellstorm replaces the `minecraft:zombie` renderer with its own. It uses Minecraft's model and textures, but hides lost limbs and lays crawlers face down. Husks, drowned, and modded mobs keep their own renderers.

The client log says which it did:

```
Zombies drawn by Hellstorm's renderer, for dismemberment
Zombies drawn by whatever else draws them (dismemberment is off)
```

### Entity Texture Features, Entity Model Features, and Fresh Animations

These work with dismemberment on, including Fresh Animations' zombie model. Fresh Animations replaces the crawler's arm movement, so crawlers' arms don't reach forward.

### Other mods that replace the zombie renderer

Only one mod can draw zombies. To keep another mod's look, set `dismemberment = false` under `[zombies]` in `config/hellstorm-common.toml` and restart. On a server, change the server's copy too.

With it off, shots don't take limbs, and Hellstorm leaves the zombie renderer alone, so zombies are drawn by Minecraft or by whichever mod replaces it. A zombie tagged as a crawler keeps its low hitbox and slow speed, but is drawn standing.

The server's copy decides whether limbs come off, and each player's copy decides how their client draws zombies. If they differ, a player can see whole, standing zombies whose hitboxes are low to the ground. Keep them the same.

## Resource packs

A resource pack can replace anything under `assets/hellstorm/`, including GeckoLib models (`geo/`) and animations (`animations/`).

Every name players see comes from `assets/hellstorm/lang/en_us.json`, so a resource pack can rename perks, power-ups, and machines. These keys rename a machine in every message:

| Key | Shown name |
| --- | --- |
| `name.hellstorm.pack_a_punch` | Dante's Toil |
| `name.hellstorm.mystery_crate` | Mystery Crate |

Perk names are under `effect.hellstorm.*`, and power-up names under `powerup.hellstorm.*`. Text only ops see, such as command feedback, is English only.

Zombie texture packs work, because Hellstorm's renderer uses Minecraft's zombie texture. Packs that change the zombie's model need Entity Model Features.

## Multiplayer and dedicated servers

Hellstorm runs on dedicated servers, LAN worlds, and single player.

- Install Hellstorm, TacZ, and the same TacZ gun packs on the server and every client.
- The server sends its config to players as they join. See [Configuration](Configuration).
- Map packs go in `hellstorm/maps/` in the server folder. See [Map Packs](Map-Packs).
- Players don't need op to join and play. See [Commands](Commands#who-may-run-them).
- Each dimension runs its own game, so one server can run several at once.
- If the server stops mid-game, players get their inventory back the next time they log in.
- Map scripts run commands at `scripting.command_permission_level`, 2 by default. Set `scripting.enabled = false` to run none. See [Scripting](Scripting).

## Licenses

Hellstorm's own code and assets are under the BSD Zero Clause License (0BSD), in the repository's `LICENSE` file. Two groups of files are excluded.

Two textures contain Minecraft's own textures. They belong to Mojang, aren't relicensed, and are used under the Minecraft EULA and the Minecraft Usage Guidelines:

- `assets/hellstorm/textures/block/hellfire_upgrader.png` has copies of Minecraft's stone and enchanting table textures.
- `assets/hellstorm/textures/block/mystery_crate.png` is Minecraft's oak planks, darkened, with embers added.

Models that only name a `minecraft:` texture contain no Mojang pixels. The game loads those textures from its own files.

The sounds in `assets/hellstorm/sounds/` are cut from free recordings in Pixabay's sound library. That includes the cha-ching, the Vending Machine's sounds, and the files in `mystery_box/`, `power/`, `debris/`, `music/`, `upgrader/`, `player/`, and `ambient/`. They are used under the Pixabay Content License, which doesn't allow distributing them on their own. The Minecraft sounds that the game plays are named, not included.

The bundled libraries are under the MIT License:

| Library | Version |
| --- | --- |
| GeckoLib | 4.8.4 |
| mclib, bundled inside GeckoLib | 20 |
| LuaJ, FiguraMC's fork | 3.0.8-figura |

The outline renderer for the map tools is ported from the Outliner in Catnip, from the Create team, under the MIT License. The notices for all of these are in the repository's `THIRD_PARTY_NOTICES` file, and the jar has a copy at `META-INF/THIRD_PARTY_NOTICES`.

TacZ is a separate mod under its own licenses: GPL-3.0 for its code and CC BY-NC-ND 4.0 for its assets. Hellstorm includes none of its code or assets.

Hellstorm is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
