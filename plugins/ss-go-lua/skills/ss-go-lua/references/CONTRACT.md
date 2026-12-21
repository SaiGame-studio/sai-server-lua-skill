# ss-go Lua Script Contract

This is the contract an AI agent must follow when generating Lua scripts for studio members.

## Runtime

| Rule | Value |
| --- | --- |
| Lua runtime | Lua 5.1 via gopher-lua |
| Execution timeout | 500 ms |
| Call stack depth | 200 frames |
| Script body size | 32 KB |
| Output keys | 64 |
| Log lines | 100 |
| Standard libraries | `base`, `table`, `string`, `math` |

Forbidden or unavailable builtins: `dofile`, `loadfile`, `load`, `loadstring`, `require()` (function call), `module`, `getfenv`, `setfenv`, `collectgarbage`, `string.dump`, filesystem, network, `os`, and `io`.

> **Library loading:** Use `require "libname"` at the top of a script to load a library. This is a **preprocessor directive** stripped by the server before Lua execution — not the Lua `require()` builtin.

## Script Shape

Script names must match `^[a-z][a-z0-9_]*$`.

Scripts read from `payload` and `ctx`, then write JSON-serializable values to `output`.

```lua
local attack = payload.attack or 0
local defense = payload.defense or 0

output.damage = math.max(0, attack - defense)
game.log("damage=" .. output.damage)
```

## Injected Globals

| Global | Purpose |
| --- | --- |
| `payload` | Request payload converted from JSON to Lua tables. |
| `ctx` | Server execution context with `player_id`, `game_id`, `studio_id`, `timestamp`, `timestamp_ms`, `script_version`, plus optional enriched data. |
| `output` | Result table collected by Go and returned in the run response. |
| `game` | Server-authoritative helper API table. |
| `print` | Alias for `game.log`. |

### `ctx` fields

| Field | Type | Description |
| --- | --- | --- |
| `ctx.player_id` | string (UUID) | Authenticated player running the script. |
| `ctx.game_id` | string (UUID) | Game the script belongs to. |
| `ctx.studio_id` | string (UUID) | Studio that owns the game. |
| `ctx.timestamp` | number | Unix epoch seconds at execution start. |
| `ctx.timestamp_ms` | number | Unix epoch milliseconds at execution start (same instant as `ctx.timestamp`). |
| `ctx.script_version` | number (integer) | Version number of the currently executing script definition. Use this to guard version-specific logic. |

Additional keys (e.g. `ctx.packs`, `ctx.item_definitions`) may be present when the caller requested server-side data enrichment via `payload.context`.

## Error Handling

Every `game.*` call that returns an error must be checked before returned data is used.

```lua
local item, err = game.get_item_def_by_id(payload.item_def_id)
if err ~= nil then
    output.error = err
    return
end

output.item_name = item.name
```

Single-value side-effect helpers return only `err`.

```lua
local err = game.grant_item(payload.item_def_id, 1)
if err ~= nil then
    output.error = err
    return
end
```

## Available `game.*` API

Concrete fields for every table or list result are defined in `RETURN_SCHEMAS.md`. Read that reference before accessing returned fields.

| Function | Return pattern | Notes |
| --- | --- | --- |
| `game.log(msg)` | none | Captures one log line. `print(msg)` is an alias. |
| `game.grant_item(item_def_id, amount)` | `err` | Grants an item definition to the current player. `amount` must be positive. |
| `game.deduct_item(item_def_id, amount)` | `err` | Deducts an item definition from the current player. `amount` must be positive. |
| `game.get_item_def_by_id(id)` | `SSItemDefinition, err` | Fetches an item definition by UUID. |
| `game.get_item_def_by_code(code)` | `SSItemDefinition, err` | Fetches an item definition by code. |
| `game.get_item_defs_by_ids(ids)` | `SSItemDefinition[], err` | Fetches multiple item definitions by UUID array — single DB query. |
| `game.get_item_defs_by_codes(codes)` | `SSItemDefinition[], err` | Fetches multiple item definitions by code array — single DB query. |
| `game.get_item_instance_by_id(id)` | `SSInventoryItem, err` | Fetches a player inventory item instance by UUID. |
| `game.get_item_quantity_by_code(code)` | `number, err` | Total quantity the player owns of an item code, summed over all stacks. `0` when none; `err` when the code does not exist. |
| `game.get_item_instances_by_code(code)` | `SSInventoryItem[], err` | All of the player's stacks of an item code, oldest first. Empty list when none; `err` when the code does not exist. |
| `game.update_item_private_properties(item_id, version, props)` | `err` | Merges private properties. A `level` key is stored as a plain property and does not change the item's built-in `level` field. |
| `game.set_item_level(item_id, version, level)` | `err` | Sets the item's built-in `level` field (`level >= 1`) and increments its version. The player must own the item; a stale `version` returns a version conflict. |
| `game.get_container_def_by_id(id)` | `SSItemContainerDefinition, err` | Fetches an item container definition by UUID. |
| `game.get_container_by_id(id)` | `SSItemContainer, err` | Fetches a player container by UUID. |
| `game.get_gacha_pack_by_id(id)` | `SSGachaPack, err` | Fetches a gacha pack definition by UUID. |
| `game.open_gacha_pack(pack_id [, container_id [, idempotency_key]])` | `SSGachaOpenResult, err` | Opens one gacha pack and consumes its configured key requirements from `container_id`. |
| `game.open_gacha_pack_by_code_name(code_name [, container_id [, idempotency_key]])` | `SSGachaOpenResult, err` | Resolves a game-scoped pack by `code_name`, then opens it with the same key requirement behavior. |
| `game.open_reward_gacha_pack(pack_id [, idempotency_key])` | `SSGachaOpenResult, err` | Opens a free reward pack without consuming key requirements; only use after server-authoritative reward validation. |
| `game.open_reward_gacha_pack_by_code_name(code_name [, idempotency_key])` | `SSGachaOpenResult, err` | Resolves a game-scoped free reward pack by `code_name`; only use after server-authoritative reward validation. |
| `game.get_quest_def_by_id(id)` | `SSQuestDefinition, err` | Fetches a quest definition by UUID. |
| `game.get_event_type_by_id(id_or_name)` | `SSGameEventType, err` | Fetches an event type by UUID or name. |
| `game.get_event_type_by_name(name)` | `SSGameEventType, err` | Fetches an event type by name. |
| `game.get_entity_def_by_id(id)` | `SSEntityDefinition, err` | Fetches an entity definition by UUID. |
| `game.get_entity_def_by_key(key)` | `SSEntityDefinition, err` | Fetches an entity definition by key. |
| `game.entity_pool_random(pool_key)` | `SSEntityPoolSelection, err` | Weighted random entity from a pool. |
| `game.entity_pool_min(pool_key, stat_key [, count])` | `SSEntityPoolSelection[], err` | Lowest-stat entities. Always a list; `count` max is 100. |
| `game.entity_pool_max(pool_key, stat_key [, count])` | `SSEntityPoolSelection[], err` | Highest-stat entities. Always a list; `count` max is 100. |
| `game.get_entity_pool_def_by_id(id)` | `SSEntityPool, err` | Fetches an entity pool definition by UUID. |
| `game.get_entity_pool_def_by_key(pool_key)` | `SSEntityPool, err` | Fetches an entity pool definition by key. |
| `game.get_preset_def_by_id(id)` | `SSPresetDefinition, err` | Fetches a preset definition by UUID. |
| `game.get_preset_by_id(id)` | `SSPreset, err` | Fetches a preset instance by UUID. |
| `game.get_preset_slots(preset_id)` | `SSPresetSlot[], err` | Fetches preset slots. |
| `game.get_equipped_in_slot(slot_key)` | `SSInventoryItem, err` | Fetches the player's equipped item in a slot. |
| `game.battle_session_create(state)` | `session_id, err` | Creates an active battle session. |
| `game.battle_session_current_id()` | `session_id, err` | Returns the current active battle session ID for the script's game/player context. |
| `game.battle_session_get(session_id)` | `table, err` | Reads battle session state. |
| `game.battle_session_update(session_id, state)` | `err` | Overwrites battle state. |
| `game.battle_session_end(session_id [, end_data])` | `err` | Ends a battle session. |
| `game.battle_session_flee(session_id)` | `err` | Marks a battle session as fled. |
| `game.open_entity_drop_packs(session_id, entity_def_id, pack_ids)` | `SSEntityDropPackResult[], err` | Opens enemy drop packs. Uses the player's main inventory for configured key requirements. Max 7 pack IDs. |

## Library Scripts & `require` Directives

A **library script** is a `ScriptDefinition` with `is_library = true`. Libraries may only define Lua functions — no top-level executable statements, no `require` directives.

A **regular script** may declare `require` directives at the very top of its body:

```lua
require "math_utils"
require 'combat_helpers'

local dmg = math_utils.clamp(payload.attack - payload.defense, 0, 999)
output.damage = combat_helpers.apply_crit(dmg, payload.crit_rate)
```

> These are **preprocessor directives** — the server strips them and loads the library before passing code to the Lua VM. They are **not** the Lua `require()` builtin (which is disabled).

### Rules

| Rule | Detail |
| --- | --- |
| Syntax | `require "<libname>"` or `require '<libname>'` — one per line, at the top of the file |
| Library name | Must match `^[a-z][a-z0-9_]*$` |
| Access pattern | `libname.func(args)` — each library is exposed as a sandboxed global table |
| Nesting | Libraries cannot include other libraries |
| Cap | No separate limit (subject to the game's total script quota) |
| Scope | Libraries are game-scoped; a script may only include libraries in the same game |

### Library authoring

```lua
-- math_utils (is_library = true)
function clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

function lerp(a, b, t)
    return a + (b - a) * t
end
```

Only function definitions are allowed at the top level. Non-function values (numbers, strings, tables) will be rejected at save time.

---

## Agent Rejection Rules

Reject or rewrite scripts that:

- Call any function not listed above.
- Call `require(...)` as a Lua function (use `require "libname"` directives instead).
- Use `os`, `io`, filesystem, network, dynamic code loading, or bytecode APIs.
- Depend on wall-clock randomness for security-critical outcomes without a server-provided seed.
- Modify data outside `output` unless using an explicit documented side-effect helper.
- Call `game.open_reward_gacha_pack` without first proving a server-authoritative reward condition and deriving an idempotency key from that event.
- Ignore `err` from `game.*` before reading returned data.
- Use `require` directives inside a library script.
- Define non-function top-level values in a library script.

## Backend event scripts

An event script is a script with `script_type = "event_script"`. The server runs it by itself when a backend event happens in a game. It is not a request handler: nobody calls it, nobody reads its `output`, and a player can never run it through the run endpoint.

### Rules

- Only an active, non-library script can be an event script. A library script cannot.
- Each game binds at most one script per event, and one event per script.
- The server runs the saved main script snapshot after the event is committed. Libraries resolve at execution time.
- The script runs once per player listed by the event. Runs are independent; one failing run does not stop the others.
- There are no automatic retries. A run that fails halfway keeps the `game.*` effects it already applied, so make every grant idempotent (see the idempotency rules above).
- Do not rely on a return value. Use `game.log()` to trace what happened.
- Every `game.*` call acts on the player in `payload.gamer_id`.
- `payload` is built by the server and is not client input. Payloads of ordinary scripts remain client-controlled.

### Payload fields common to every event

| Field | Type | Meaning |
|---|---|---|
| `payload.event` | string | Event key, for example `"MatchFinished"`. Guard on it first. |
| `payload.event_id` | string (UUID) | Unique id of this run. |
| `payload.game_id` | string (UUID) | Game id. |
| `payload.gamer_id` | string (UUID) | Player user id the run is for. Equals `ctx.player_id`. |

### Event catalogue

| Event key | Fires | Runs for | Extra payload |
|---|---|---|---|
| `onGamerProgressCreated` | The first time a player's game progress is created. | The new player, once. | `payload.progress_id` |
| `PlayerFinishMatch` | A match is completed by its players' finish action. | Each player still in the match. | `payload.match_id` |
| `MatchFinished` | A match ends: all remaining players confirmed finish (`completed`), or every player disconnected (`aborted`). | Each player in the result (see below). | `payload.match_id`, `payload.state`, `payload.close_reason`, `payload.reward_state`, `payload.finished_players`, `payload.rewards` |

#### `onGamerProgressCreated`

Use it for starter items or a welcome gift. Fires on first creation only, never again for the same progress. Use `payload.progress_id` in the idempotency key of any pack you open.

#### `PlayerFinishMatch`

One run per participant still in the match when it completes. Players who left earlier are skipped. Use `payload.match_id` together with `payload.gamer_id` in the idempotency key, because the script runs once per player.

#### `MatchFinished`

Sent after the match ends. For a completed match it is sent after the reward worker has opened the mode's win or lose packs, so the payload already contains what each player received. For an aborted match (every player disconnected) there are no rewards.

The script runs once per player, and every run receives the same match-wide fields:

| Field | Type | Meaning |
|---|---|---|
| `payload.match_id` | string (UUID) | The match. |
| `payload.state` | string | `completed` or `aborted`. |
| `payload.close_reason` | string | `mutual_finish` for completed, `all_disconnected` for aborted. |
| `payload.reward_state` | string | `done`, `none` (no packs configured or no agreed result) or `failed` (packs kept failing to open). Empty for aborted. |
| `payload.finished_players` | array | Players who confirmed finish: `{gamer_id, profile_id, seat}`. |
| `payload.rewards` | array | One entry per rewarded player, see below. Empty when nothing was awarded. |

Each `payload.rewards[i]` is `{gamer_id, profile_id, seat, result, packs}`:

- `result` is `"winners"` or `"losers"`.
- `packs[j]` is `{pack_id, transaction_id, is_duplicate, items}`.
- `items[k]` is `{item_definition_id, inventory_item_id, name, quantity, rarity, category}`.

`payload.gamer_id` is the player this run is for. To read only that player's rewards, compare `reward.gamer_id` with `payload.gamer_id`. The packs and items are already granted by the server; the script must not grant them again.

```lua
if payload.event ~= "MatchFinished" then return end

for _, reward in ipairs(payload.rewards or {}) do
    if reward.gamer_id == payload.gamer_id then
        for _, pack in ipairs(reward.packs) do
            for _, item in ipairs(pack.items) do
                game.log(reward.result .. " got " .. item.quantity .. "x " .. item.name)
            end
        end
    end
end
```

### Binding and testing (studio API)

| Purpose | Endpoint |
|---|---|
| List events and their bindings | `GET /api/v1/games/{game_id}/script-events` |
| Attach, replace or detach a script | `PATCH /api/v1/games/{game_id}/script-events/{event_key}` with `{"action": "attach", "script_id": "..."}`; `replace` and `detach` also need `binding_id` and `revision` from the list |
| Run the saved script once as yourself | `POST /api/v1/games/{game_id}/scripts/{script_id}/simulate-event` with `{"event_key": "..."}` |
| Event sample scripts | `GET /api/v1/scripts/event-samples` |

Binding errors: `INVALID_EVENT_BINDING` (400), `INVALID_EVENT_SCRIPT` (422), `EVENT_BINDING_CONFLICT` (409). Simulate runs the saved script once for the calling studio member with the payload shape a real event builds. Its `game.*` calls are real and apply to that member's own game progress. It returns `EVENT_SIMULATION_NO_PROFILE` (422) when the member has no progress in the game. For `MatchFinished` the simulated payload has one finished player and an empty `rewards` array.
