# Scripting

Datapacks can carry Lua scripts that react to [game events](Game-Events), such as a round starting or a zombie dying. A script can run Minecraft commands, read the round and the players, and write to the log. Scripts run in a sandbox, so a downloaded map can't reach the server's files or network.

## Put scripts in a datapack

Scripts are `.lua` files under `data/<namespace>/hellstorm/scripts/`. Event defs, which bind an event to a script function, are `.json` files under `data/<namespace>/hellstorm/events/`. A script's id is its namespace and its path under `scripts/`, without `.lua`, so `data/mymap/hellstorm/scripts/rooms/basement.lua` is `mymap:rooms/basement`. [Examples](#examples) shows a whole pack.

Hellstorm loads the scripts of every enabled datapack in the world, not only the map's. To ship scripts with a map, put them in `datapacks/<map name>`. See [Map Packs](Map-Packs).

## When scripts run

Each game gets its own Lua state. Hellstorm builds it when the game opens, with the first `/hs game join` in a level, and throws it away when the game ends. Nothing carries over to the next game.

When the state is built, these run in order:

1. Every script named `main` (`<namespace>:main`), in order of id.
2. Every script that an event def names, if it hasn't run yet.

Any other script runs only when another script loads it with `require`. Top-level code runs once, as the script loads. At that point `game.round()` returns 0, and players may still be joining.

All scripts in a game share one set of globals, across every namespace and datapack. A global function named `on_round_end` in one pack replaces one with the same name in another. To avoid clashes, keep your functions in a local table and return it, as the examples do.

After you change a script or an event def, run `/reload`, then `/hs scripts reload` to rebuild the running game's scripts. Otherwise the change applies from the next game.

## Bind an event with an event def

Each event def is one JSON file under `events/`, with any file name.

```json
{
  "event": "round_start",
  "script": "mymap:announcer",
  "function": "on_late_round",
  "filter": { "round_min": 10, "round_max": 20 },
  "priority": -10
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `event` | string | required | The event name. See [Game Events](Game-Events). |
| `script` | string | required | The script id, with its namespace. |
| `function` | string | required | The function to call. |
| `filter.round_min` | integer | none | The lowest round the binding fires in. |
| `filter.round_max` | integer | none | The highest round the binding fires in. |
| `priority` | integer | `0` | Lower numbers run first among listeners for the same event. |

Hellstorm looks for the function first as a field of the table the script returns, such as `M.on_late_round` in a script that ends with `return M`, then as a global function.

`filter` checks the event's own round for `round_start`, `round_end`, `game_end`, and `wave_event_started`, and the current round for every other event. `game_start` counts as round 1, the round it starts.

Listeners added with `events.on` have priority 0 and no filter. Two listeners with the same priority run in no fixed order.

An event def that names an unknown event, a missing script, or an undefined function is a load error. A file that isn't valid JSON, or has a field of the wrong type, is skipped, and the log shows `Bad event def <id>` with the reason.

## Lua API

Hellstorm adds these globals to standard Lua.

| Name | Returns | What it does |
| --- | --- | --- |
| `events.on(name, fn)` | nothing | Calls `fn(e)` each time the event `name` fires, with the event's table. |
| `command(cmd)` | `success`, `result` | Runs a Minecraft command. |
| `require(id)` | the script's value | Loads another script by id. |
| `log.info(msg)`, `log.warn(msg)`, `log.error(msg)` | nothing | Writes `msg` to the server log. |
| `print(...)` | nothing | Writes its arguments to the log at info level, separated by tabs. |
| `game.round()` | integer | The current round. |
| `game.players()` | table | The players in the game. |

### `events.on(name, fn)`

Call `events.on` at the top level of a script, so it runs once as the script loads. An unknown event name raises an error that lists the known names. Each listener gets its own copy of the event's table.

```lua
events.on("zombie_killed", function(e)
  if e.headshot then
    command("playsound minecraft:entity.experience_orb.pickup master @a")
  end
end)
```

### `command(cmd)`

`command` runs a command as the server and returns `true` or `false` for success, plus the command's integer result. A command that fails or doesn't parse returns `false, 0` instead of raising an error.

The command runs in the game's level, with its output hidden, at the permission level in `scripting.command_permission_level`. The default, 2, matches a datapack function. Its position is the center of the map's first start room, which is what `~ ~ ~` means. The leading `/` is optional. To target one player, use a UUID from an event or from `game.players()`:

```lua
command("effect give " .. e.player .. " minecraft:speed 10 1")
```

### `require(id)`

`require` takes a full script id, such as `require("mymap:util")`, and loads only scripts from `hellstorm/scripts/` folders. The first call runs the script and keeps its return value, or `true` if it returns nothing. Later calls return the same value without running it again.

A missing script raises `no script '<id>'`. A loop raises an error that names it, such as `require cycle: mymap:main -> mymap:a -> mymap:b -> mymap:a`.

### `log` and `print`

Each log line names the script, as in `Script [mymap:main] mymap scripts loaded`. `log.error` also sends the message to ops in the game, as described in [Find script errors](#find-script-errors).

### `game.round()` and `game.players()`

`game.round()` returns the current round during a round, the round just finished between rounds, the round reached after the game is over, and 0 before round 1.

`game.players()` returns a list with one table per player in the game:

| Field | Type | What it is |
| --- | --- | --- |
| `uuid` | string | The player's UUID. |
| `name` | string | The player's name, or their UUID if they're offline. |
| `points` | integer | The player's points. |
| `alive` | boolean | `false` if the player is down or spectating. |

Both functions only read. Scripts change the world through `command`.

## The sandbox

The sandbox protects the machine the server runs on, not the world. A script's commands can do anything a datapack function can at the same permission level. Install scripts only from map makers you trust with your world.

Scripts can use the base functions `assert`, `error`, `getmetatable`, `ipairs`, `next`, `pairs`, `pcall`, `print`, `rawequal`, `rawget`, `rawlen`, `rawset`, `require`, `select`, `setmetatable`, `tonumber`, `tostring`, `type`, `xpcall`, `_G`, and `_VERSION`. They also get `math`, Hellstorm's globals, and these parts of `string` and `table`:

- `string`: `byte`, `char`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `rep`, `reverse`, `sub`, `upper`.
- `table`: `concat`, `insert`, `pack`, `remove`, `sort`, `unpack`.

The `io`, `os`, `debug`, `coroutine`, `package`, and `luajava` libraries are gone, and so are `dofile`, `loadfile`, `load`, `loadstring`, `collectgarbage`, `module`, `string.dump`, and loading compiled Lua.

### Limits

| Limit | Setting | What happens |
| --- | --- | --- |
| Instructions per listener call, or per script load with its `require`s | `scripting.instruction_budget`, 1,000,000 | Hellstorm stops it and logs `instruction budget of 1000000 exceeded (an endless loop?)`. `pcall` can't catch this. |
| Recursion depth | | Hellstorm stops it and logs `stack overflow (runaway recursion?)`. |
| Length of a string from `string.rep`, `..`, `string.format`, `string.gsub` or `table.concat` | `scripting.max_string_length`, 1,000,000 bytes | It refuses with an error. Each `..` also costs one instruction per 64 bytes it builds. |
| Memory | | A listener that runs the server out of memory is turned off at once. |
| Errors in a row from one listener | `scripting.max_consecutive_errors`, 5 | Hellstorm turns the listener off for the rest of the game and logs `disabled after 5 errors in a row`. A success resets the count, and `/hs scripts reload` turns it back on. |

These settings are in the `[scripting]` section of the [server config](Configuration#scripting), along with `enabled` and `command_permission_level`. A map's own settings can't change them, so a downloaded map can't raise its own permission level.

## Find script errors

Every script error goes to the server log, and to the chat of every op in the game in red, starting with `Script error`. `/hs debug show_errors false` keeps them out of chat for this world.

Each error names where it came from, then gives a line number and the Lua stack:

| Source in the message | What failed |
| --- | --- |
| `loading mymap:main` | The script's top-level code. |
| `event def mymap:announcer#on_round_end` | A listener bound by an event def, or the binding itself. |
| `events.on('round_end') in mymap:main` | A listener added with `events.on`. |


## Reload and check scripts

Both commands need permission level 2.

`/hs scripts reload` rebuilds the scripts of the game in your level from the loaded datapacks. Every `main` script runs again, commands included, and listeners start fresh. It reports `Scripts reloaded` or lists the load errors, and fails with `No game here` outside a game. Run `/reload` first if you changed files. With `scripting.enabled` off, it reports success but loads nothing.

`/hs scripts check` loads every script and event def in a separate Lua state with commands off, and lists the load errors or reports `<n> scripts and <m> event defs load cleanly`. Top-level code still runs, so its log lines appear, but `command` returns `false, 0`. The running game's scripts don't change. Outside a game, it only counts the loaded scripts and event defs.

## Examples

The three examples below make one datapack. Each was run through Hellstorm's Lua runtime before it went on this page.

```
mymap_scripts/
  pack.mcmeta
  data/mymap/hellstorm/
    scripts/
      util.lua
      announcer.lua
      main.lua
      rewards.lua
    events/
      round_end_title.json
      late_rounds.json
      hounds_reward.json
      power_on.json
```

`pack.mcmeta` uses `pack_format` 15 for Minecraft 1.20.1:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "My map's Hellstorm scripts"
  }
}
```

`util.lua` holds helpers that the other scripts load with `require("mymap:util")`:

```lua
local util = {}

-- A JSON text component for /title and /tellraw, with quotes and backslashes escaped.
function util.text(message, color)
  local escaped = message:gsub("\\", "\\\\")
  escaped = escaped:gsub('"', '\\"')
  return '{"text":"' .. escaped .. '","color":"' .. (color or "white") .. '"}'
end

-- The name of a player in the game, from their UUID.
function util.name_of(uuid)
  for _, p in ipairs(game.players()) do
    if p.uuid == uuid then
      return p.name
    end
  end
  return "Someone"
end

return util
```

To try the pack, copy it into the world's `datapacks` folder, run `/reload`, open a game with `/hs game join`, and run `/hs scripts check`. With no other scripts in the world, it reports `4 scripts and 4 event defs load cleanly`.

### Example 1: show a title when a round ends

`announcer.lua` returns a table of functions, and two event defs bind them.

```lua
local util = require("mymap:util")

local M = {}

function M.on_round_end(e)
  command("title @a title " .. util.text("Round " .. e.round .. " survived", "red"))
end

function M.on_late_round(e)
  command("title @a subtitle " .. util.text("They won't stop coming", "gray"))
  command("title @a title " .. util.text("Round " .. e.round, "dark_red"))
end

return M
```

`events/round_end_title.json`:

```json
{
  "event": "round_end",
  "script": "mymap:announcer",
  "function": "on_round_end"
}
```

`events/late_rounds.json` fires from round 10:

```json
{
  "event": "round_start",
  "script": "mymap:announcer",
  "function": "on_late_round",
  "filter": { "round_min": 10 }
}
```

### Example 2: name the headshot leader each round

`main.lua` runs as the game opens, so it needs no event def. It counts headshot kills with `events.on` and names the leader when the round ends. The `headshots` table lasts until the game ends or you run `/hs scripts reload`.

```lua
local util = require("mymap:util")

-- Headshot kills this round, by player UUID.
local headshots = {}

events.on("zombie_killed", function(e)
  if e.killer and e.headshot then
    headshots[e.killer] = (headshots[e.killer] or 0) + 1
  end
end)

events.on("round_end", function(e)
  local best, most = nil, 0
  for uuid, count in pairs(headshots) do
    if count > most then
      best, most = uuid, count
    end
  end
  if best then
    command("tellraw @a " .. util.text(util.name_of(best) .. " landed " .. most .. " headshots in round " .. e.round, "gold"))
  end
  headshots = {}
end)

log.info("mymap scripts loaded")
```

`e.killer` is missing when no player made the kill, as with a trap or a Nuke.

### Example 3: reward players before late hounds rounds

`rewards.lua` gives every living player a minute of Resistance as a hounds round starts, and announces who turned the power on.

```lua
local util = require("mymap:util")

local M = {}

-- Every living player gets a minute of Resistance as a hounds round starts.
function M.before_hounds(e)
  if e.wave_event ~= "hellstorm:hounds" then
    return
  end
  for _, p in ipairs(game.players()) do
    if p.alive then
      command("effect give " .. p.uuid .. " minecraft:resistance 60 0")
    end
  end
end

function M.on_power(e)
  local who = e.player and util.name_of(e.player) or "Someone"
  command("tellraw @a " .. util.text(who .. " turned the power on", "yellow"))
  command("playsound minecraft:block.beacon.activate master @a ~ ~ ~ 1 1 1")
end

return M
```

`events/hounds_reward.json` fires from round 10, so the first hounds round gets no reward. The function checks `e.wave_event`, because every wave event fires `wave_event_started`. Priority -10 runs it before other listeners.

```json
{
  "event": "wave_event_started",
  "script": "mymap:rewards",
  "function": "before_hounds",
  "filter": { "round_min": 10 },
  "priority": -10
}
```

`events/power_on.json`:

```json
{
  "event": "power_on",
  "script": "mymap:rewards",
  "function": "on_power"
}
```

The mod's source repository has two more packs in `examples/datapacks/`. `hellstorm_example` is a map script, and `hellstorm_sandbox_check` tries what the sandbox must block.
