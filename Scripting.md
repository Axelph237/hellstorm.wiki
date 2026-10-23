# Scripting

Hellstorm runs Lua scripts from datapacks. A script reacts to [game events](Game-Events): a round starts, a zombie dies, a player buys a perk. It can run Minecraft commands, read the round and the players, and write to the log. The scripts run in a sandbox, so a downloaded map can't reach the files or the network of the machine it runs on.

You bind an event to a script in one of two ways:

- An **event def**, a JSON file that names the event, the script, and the function to call. It can filter by round and set a priority.
- A call to `events.on` inside a script.

This page covers where scripts go, the Lua API, the sandbox, and three complete examples. [Game Events](Game-Events) lists every event and its fields.

## Put scripts in a datapack

A script is a `.lua` file under `data/<namespace>/hellstorm/scripts/`. An event def is a `.json` file under `data/<namespace>/hellstorm/events/`.

```
<world>/datapacks/mymap_scripts/
  pack.mcmeta
  data/mymap/hellstorm/
    scripts/
      main.lua
      util.lua
      rooms/basement.lua
    events/
      round_end_title.json
```

A script's id is its namespace and its path under `scripts/`, without `.lua`:

| File | Script id |
| --- | --- |
| `data/mymap/hellstorm/scripts/main.lua` | `mymap:main` |
| `data/mymap/hellstorm/scripts/util.lua` | `mymap:util` |
| `data/mymap/hellstorm/scripts/rooms/basement.lua` | `mymap:rooms/basement` |

Use lowercase letters, digits, `_`, `-`, and `.` in folder and file names, as Minecraft requires for every datapack file. `pack.mcmeta` uses `pack_format` 15 for Minecraft 1.20.1.

Every script and event def in every enabled datapack in the world is loaded. Scripts aren't tied to one map. To ship scripts with a map, put them in the world's `datapacks/<map name>` folder. `/hs map export` then puts that folder in the map pack. See [Map Packs](Map-Packs).

## When scripts run

Each game gets its own Lua state. Hellstorm builds it when the game opens, with the first `/hs game join` in a level, and throws it away when the game ends. Nothing a script stores carries over to the next game.

When the state is built, these scripts run, in this order:

1. Every script named `main` (`<namespace>:main`), in order of id.
2. Every script that an event def names, if it hasn't run yet.

Any other script runs only when another script loads it with `require`. A script's top-level code runs once, when it loads. At that point the game has only just opened: `game.round()` returns 0, and players may still be joining.

All scripts in a game share one set of globals, across every namespace and every datapack. A global function named `on_round_end` in one pack replaces one with the same name in another. To avoid clashes, keep your functions in a local table and return it from the script, as the examples on this page do.

After you change a script or an event def:

1. Run `/reload` to read the datapacks again.
2. Run `/hs scripts reload` to rebuild the scripts of the game that is running. Otherwise, the change applies from the next game.

## Bind an event with an event def

An event def is one JSON file per binding, under `data/<namespace>/hellstorm/events/`. Its file name is up to you.

```json
{
  "event": "round_start",
  "script": "mymap:announcer",
  "function": "on_late_round",
  "filter": { "round_min": 10, "round_max": 20 },
  "priority": -10
}
```

| Field | Type | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `event` | string | yes | | The event name, such as `round_start`. See [Game Events](Game-Events). |
| `script` | string | yes | | The script id, with its namespace, such as `mymap:announcer`. |
| `function` | string | yes | | The function to call. |
| `filter` | object | no | no filter | Limits the binding to a range of rounds. |
| `filter.round_min` | integer | no | none | The lowest round the binding fires in. |
| `filter.round_max` | integer | no | none | The highest round the binding fires in. |
| `priority` | integer | no | `0` | The order among listeners for the same event. Lower numbers run first. |

Hellstorm finds the function in two places, in this order:

1. A field of the table the script returns, such as `M.on_late_round` in a script that ends with `return M`.
2. A global function with that name.

The round that `filter` checks is the event's own round for `round_start`, `round_end`, `game_end`, and `wave_event_started`. For every other event it is the current round, the same value `game.round()` returns. `game_start` fires before round 1 begins, at round 0, so a `round_min` of 1 or more never matches it.

Listeners added with `events.on` have priority 0 and no filter. Don't rely on the order of two listeners with the same priority.

An event def that names an unknown event, a script that doesn't exist, or a function the script doesn't define is a load error. A file that isn't valid JSON, or has a field of the wrong type, is skipped. The server log shows `Bad event def <id>` with the reason.

## Lua API

Hellstorm adds these globals to standard Lua.

| Name | Returns | What it does |
| --- | --- | --- |
| `events.on(name, fn)` | nothing | Calls `fn(e)` each time the event `name` fires. `e` is the event's table. |
| `command(cmd)` | `success`, `result` | Runs a Minecraft command. |
| `require(id)` | the script's value | Loads another script by id. |
| `log.info(msg)`, `log.warn(msg)`, `log.error(msg)` | nothing | Writes `msg` to the server log. |
| `print(...)` | nothing | Writes its arguments to the server log at info level, separated by tabs. |
| `game.round()` | integer | The current round. |
| `game.players()` | table | The players in the game. |

### `events.on(name, fn)`

`events.on` registers a listener. Call it at the top level of a script, so it runs once as the script loads. An unknown event name raises an error that lists the known names.

```lua
events.on("zombie_killed", function(e)
  if e.headshot then
    command("playsound minecraft:entity.experience_orb.pickup master @a")
  end
end)
```

Each listener gets its own copy of the event's table, so changing it doesn't affect the next listener.

### `command(cmd)`

`command` runs a command as the server and returns two values: `true` or `false` for success, and the command's integer result. A command that fails or doesn't parse returns `false, 0`. It doesn't raise a Lua error.

The command runs:

- In the game's level.
- At the map origin, which is the center of the map's first start zone. `~ ~ ~` in a command means that point.
- At the permission level in `scripting.command_permission_level`, 2 by default, the same as a datapack function.
- With its output hidden.

The leading `/` is optional. To target one player, use the UUID from an event or from `game.players()` as the target:

```lua
command("effect give " .. e.player .. " minecraft:speed 10 1")
```

### `require(id)`

`require` takes a full script id, with its namespace: `require("mymap:util")`. It loads only scripts from `data/<namespace>/hellstorm/scripts/`, never files from the disk. The first `require` of a script runs it and keeps the value it returns. Later calls return the same value without running the script again. A script that returns nothing gives `true`.

A missing script raises `no script '<id>'`. A loop of scripts that require each other raises an error that names the loop, such as `require cycle: mymap:main -> mymap:a -> mymap:b -> mymap:a`.

### `log` and `print`

Each log line names the script, as in `Script [mymap:main] mymap scripts loaded`. `log.error` also sends the message to ops in the game, as described in [Find script errors](#find-script-errors).

### `game.round()` and `game.players()`

`game.round()` returns:

- The round number while a round is on.
- The round just finished, between rounds.
- The round reached, after the game is over.
- 0 before round 1 starts.

`game.players()` returns a list with one table per player in the game:

| Field | Type | What it is |
| --- | --- | --- |
| `uuid` | string | The player's UUID, such as `"11111111-1111-1111-1111-111111111111"`. |
| `name` | string | The player's name. If the player is offline, their UUID. |
| `points` | integer | The player's points. |
| `alive` | boolean | `true` if the player is up. `false` if they are down or spectating. |

Both functions only read. Scripts change the world through `command`.

## The sandbox

The sandbox protects the machine the server runs on. It does not protect the world. A script's commands can do anything a datapack function can at the same permission level. Install scripts only from map makers you trust with your world.

### What scripts can use

- The base functions: `assert`, `error`, `getmetatable`, `ipairs`, `next`, `pairs`, `pcall`, `print`, `rawequal`, `rawget`, `rawlen`, `rawset`, `require`, `select`, `setmetatable`, `tonumber`, `tostring`, `type`, `xpcall`, `_G`, and `_VERSION`.
- `string`: `byte`, `char`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `rep`, `reverse`, `sub`, and `upper`.
- `table`: `concat`, `insert`, `pack`, `remove`, `sort`, and `unpack`.
- `math`.
- Hellstorm's `events`, `command`, `log`, and `game`.

### What is removed

- The `io`, `os`, `debug`, `coroutine`, `package`, and `luajava` libraries.
- `dofile`, `loadfile`, `load`, `loadstring`, `collectgarbage`, `module`, and `string.dump`.
- Loading compiled Lua (binary chunks).

### Limits

- **Instruction budget.** Each listener call, and each script load with the scripts it requires, may run `scripting.instruction_budget` Lua instructions (1,000,000 by default). Past that, Hellstorm stops it and logs `instruction budget of 1000000 exceeded (an endless loop?)`. `pcall` can't catch this stop, so a loop wrapped in `pcall` is still stopped. The server keeps running.
- **Recursion.** Runaway recursion is stopped and logged as `stack overflow (runaway recursion?)`.
- **String length.** `string.rep` refuses to build a string longer than `scripting.max_string_length` characters (1,000,000 by default).
- **Repeated errors.** A listener that fails `scripting.max_consecutive_errors` times in a row (5 by default) is turned off for the rest of the game. The log says `disabled after 5 errors in a row`. A successful call resets the count. `/hs scripts reload` turns it back on, since it builds the scripts again.

## Find script errors

Every script error goes to the server log. It also goes to the chat of every op (permission level 2) in the game, in red, starting with `Script error`. To keep errors out of chat, run `/hs debug show_errors false`. This setting is saved per world. The log gets the errors either way.

Each error names where it came from:

| Source in the message | What failed |
| --- | --- |
| `loading mymap:main` | The script's top-level code, as it loaded. |
| `event def mymap:announcer#on_round_end` | A listener bound by an event def, or the binding itself. |
| `events.on('round_end') in mymap:main` | A listener added with `events.on`. |

The message gives the script id, a line number, and the Lua stack. The line number can point at the first line of the function that failed rather than the line with the mistake.

To check your scripts without running their commands, use `/hs scripts check`.

## Scripting settings

The `[scripting]` section of `serverconfig/hellstorm-server.toml` in the world folder holds these settings. A map's own settings can't change them, so a downloaded map can't raise its own permission level. See [Configuration](Configuration).

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Runs datapack scripts and event defs in games. |
| `command_permission_level` | `2` | 0 to 4 | The permission level that `command` runs at. |
| `instruction_budget` | `1000000` | 1,000 to 1,000,000,000 | Lua instructions one listener call or one script load may run. |
| `max_consecutive_errors` | `5` | 1 to 1,000 | Failures in a row before a listener is turned off. |
| `max_string_length` | `1000000` | 1,000 to 100,000,000 | The longest string `string.rep` may build. |

The values apply when a game builds its scripts, and on `/hs scripts reload`.

## Reload and check scripts

Both commands need permission level 2. See [Commands](Commands) for the rest of `/hs`.

`/hs scripts reload` throws away the scripts of the game in your level and builds them again from the loaded datapacks. Every `main` script runs again, with its commands, and every listener starts fresh. It reports `Scripts reloaded`, or lists the load errors. Without a game in your level, it fails with `No game here`. Run `/reload` first if you changed files. With `scripting.enabled` off, it reports success but loads nothing.

`/hs scripts check` loads every script and event def in a separate Lua state with commands turned off, then lists the load errors or reports `<n> scripts and <m> event defs load cleanly`. Top-level code still runs, so its log lines appear, but `command` returns `false, 0`. The running game's scripts don't change. Without a game in your level, it only counts the loaded scripts and event defs. With none loaded, it tells you where to put them.

## Examples

The three examples below make one datapack, `mymap_scripts`. Each was run through Hellstorm's Lua runtime before it went on this page.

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

`pack.mcmeta`:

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

To install the pack:

1. Copy the `mymap_scripts` folder into your world's `datapacks` folder.
2. Run `/reload`.
3. Run `/hs game join` to open a game.
4. Run `/hs scripts check`. If no other pack in the world has scripts, it reports `4 scripts and 4 event defs load cleanly`.

### Example 1: show a title when a round ends

`announcer.lua` returns a table of functions. Two event defs bind them.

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

`events/round_end_title.json` calls `on_round_end` after every round:

```json
{
  "event": "round_end",
  "script": "mymap:announcer",
  "function": "on_round_end"
}
```

`events/late_rounds.json` calls `on_late_round` as each round from round 10 starts:

```json
{
  "event": "round_start",
  "script": "mymap:announcer",
  "function": "on_late_round",
  "filter": { "round_min": 10 }
}
```

### Example 2: name the headshot leader each round

`main.lua` runs as the game opens, so it needs no event def. It counts each player's headshot kills with `events.on` and names the leader when the round ends. The `headshots` table keeps its value until the game ends or you run `/hs scripts reload`.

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

`e.killer` is missing when no player made the kill, as with a trap or a Nuke, so the `if` checks it first.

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

`events/hounds_reward.json` binds `before_hounds` to `wave_event_started` from round 10, so the first hounds round, round 5, gets no reward. The function checks `e.wave_event`, because other wave events fire the same event. Its priority of -10 runs it before other listeners for the same event.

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

The mod's source repository has two more packs in `examples/datapacks/`: `hellstorm_example`, a map script, and `hellstorm_sandbox_check`, which tries what the sandbox must block.
