# Compatibility

This page lists what Hellstorm needs, how it works with gun packs, renderer mods, and resource packs, how to run it on a server, and the licenses of its files.

## Requirements

| Requirement | Version | Notes |
| --- | --- | --- |
| Minecraft | 1.20.1 | |
| Forge | 47 or newer | Hellstorm is built against Forge 47.4.10. NeoForge for 1.20.1 also loads it. |
| TacZ (Timeless and Classics Zero) | 1.1.8 or newer | Required on the client and the server. Hellstorm is built against 1.1.8-hotfix2. |
| GeckoLib | 4.8 or newer, below 5.0 | Bundled in the Hellstorm jar. You don't install it. |
| LuaJ | 3.0.8-figura | Bundled in the Hellstorm jar. You don't install it. |
| Java | 17 | The version Minecraft 1.20.1 runs on. |

Install the Hellstorm jar, not the `-slim` jar. The slim jar has no bundled libraries. If another mod bundles a newer GeckoLib 4, Forge loads only one copy.

Hellstorm changes some of TacZ's own classes as the game loads, for bullet hit points, reload times, magazine size, and terrain damage during a match. If a TacZ release changes those classes, the game can fail to start, even though the version is inside the allowed range. If that happens after a TacZ update, go back to TacZ 1.1.8.

## TacZ gun packs

Hellstorm reads its guns from TacZ's gun index. That index holds every gun from every gun pack TacZ has loaded, so guns from other gun packs work like TacZ's default guns.

- `/hs give` and `/hs wallbuy set <cost> gun <gun>` suggest every installed gun.
- The Mystery Crate's default pool, `hellstorm:default`, holds every installed gun at the same weight, minus the guns the map sells on its Wall-Buys. To pick the guns yourself, write a pool in a datapack. See [Mystery Crate](Mystery-Crate) and [Datapacks](Datapacks).
- Dante's Toil upgrades any TacZ gun. A gun with no upgrade of its own gets the `[pap]` multipliers for damage, magazine size, and fire rate. See [Upgrader](Upgrader).
- Reserve ammo is stored on the gun. Players don't carry ammo items. Guns that feed from the inventory, such as TacZ's minigun, can't use this reserve.
- Hellstorm ships gun balance only for the guns in TacZ's default gun pack. Guns from other packs keep their pack's damage and ammo until a datapack adds balance for them at `data/<gun namespace>/hellstorm/gun_balance/<gun path>.json`. See [Datapacks](Datapacks).
- A downed player draws a gun whose TacZ type is `pistol`. A player with no pistol is lent the first pistol in `players.starting_guns`, or `tacz:m1911`.

Maps name guns by id. A map that sells `tacz:ak47` needs that gun on every server that plays it. `/hs map validate` reports a Wall-Buy whose gun isn't installed. If you remove TacZ's default gun pack, change `players.starting_guns` in the server config, because its default is `tacz:m1911`. See [Configuration](Configuration).

## The zombie renderer

With dismemberment on, which is the default, Hellstorm replaces the renderer for `minecraft:zombie` with its own. It draws the same model and textures as Minecraft's, but it hides lost limbs and lays crawlers face down. Only plain zombies lose limbs. Husks, drowned, and mobs from other mods keep their own renderers.

The client log says which renderer it built, with one of these lines:

```
Zombies drawn by Hellstorm's renderer, for dismemberment
Zombies drawn by Minecraft's renderer (dismemberment is off)
```

### Entity Texture Features, Entity Model Features, and Fresh Animations

These work with dismemberment on. Their textures and Fresh Animations' zombie model show. Lost limbs stay hidden and crawlers lie face down. Fresh Animations' own animation replaces the crawler's arm movement, so a crawler's arms don't reach forward as it moves.

### Other mods that replace the zombie renderer

Hellstorm and another mod that replaces the zombie renderer can't both draw zombies. One of them wins. Either the other mod's zombies show and lost limbs don't, or Hellstorm's zombies show and the other mod's look is gone.

To keep the other mod's look, turn dismemberment off:

1. Open `config/hellstorm-common.toml`.
2. Set `dismemberment = false` in the `[zombies]` section.
3. Restart the game. On a server, change the server's copy too, and restart the server.

With dismemberment off, shots don't take limbs off, and Hellstorm builds Minecraft's own zombie renderer instead of its own. A zombie tagged as a crawler still has a crawler's low hitbox and slow speed, but it is drawn standing.

The server and each client read their own copy of the common config. The server's copy decides whether limbs come off. A player's copy decides how their client draws zombies. Keep them the same on every side.

## Resource packs

A resource pack can replace any of Hellstorm's assets under `assets/hellstorm/`: textures, block and item models, GeckoLib models (`geo/`) and animations (`animations/`), and sounds.

Every name that players see comes from the language file, so a resource pack can rename perks, power-ups, and machines in `assets/hellstorm/lang/en_us.json`. These keys rename a machine everywhere it appears in messages:

| Key | Shown name |
| --- | --- |
| `name.hellstorm.pack_a_punch` | Dante's Toil |
| `name.hellstorm.mystery_crate` | Mystery Crate |

Perk names are under `effect.hellstorm.*`, and power-up names under `powerup.hellstorm.*`. Text that only ops see, such as `describe` output and command feedback, is in English and isn't in the language file.

Zombie texture packs work with Hellstorm's renderer, because it uses Minecraft's zombie texture. Packs that change the zombie's model need Entity Model Features. See the section about the zombie renderer above.

## Multiplayer and dedicated servers

Hellstorm runs on dedicated servers, on LAN worlds, and in single player.

- Install Hellstorm and TacZ on the server and on every client. Install the same TacZ gun packs on every side.
- The server sends its `hellstorm-server.toml` to each player who joins. Each player keeps their own `hellstorm-client.toml`. See [Configuration](Configuration).
- The server decides every purchase, revive, and pickup. Clients only ask.
- Map packs live in `hellstorm/maps/` in the server folder. Put a pack there, then run `/hs map import <name>`. See [Map Packs](Map-Packs).
- Building and machine commands need permission level 2. Players join, leave, start, and check games without being ops. See [Commands](Commands).
- Each level runs one game at a time. Maps in separate dimensions can run games at the same time.
- A game holds up to `players.max_players` players, 4 by default. A player who joins after the start spectates until the next round.
- A player who disconnects mid-game keeps their place, points, and perks for `players.reconnect_grace_ticks`, one minute by default.
- If the server stops mid-game, each player gets their own inventory back the next time they log in.
- Commands from map scripts run at `scripting.command_permission_level`, 2 by default. Set `scripting.enabled = false` to run no scripts. See [Scripting](Scripting).

## Licenses

Hellstorm's own code and assets are under the BSD Zero Clause License (0BSD). It lets you use, copy, change, and share them, with or without a fee. The repository's `LICENSE` file has the full text. Two groups of files are excluded.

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
