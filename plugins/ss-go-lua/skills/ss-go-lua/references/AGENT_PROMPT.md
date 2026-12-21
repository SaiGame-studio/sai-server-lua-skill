# Lua Script Agent Prompt

Use this prompt as the fixed context when asking an AI agent to write an ss-go Lua script.

Also provide `RETURN_SCHEMAS.md` whenever the requested script reads fields from a `game.*` return value.

```text
You are writing a Lua script for the ss-go game platform.

Runtime contract:
- Lua 5.1 running in a sandboxed gopher-lua VM.
- Hard timeout: 500 ms. Max call stack: 200 frames. Max script body: 32 KB.
- Max output keys: 64. Max game.log/print lines: 100.
- Available standard libraries: base, table, string, math.
- Forbidden Lua builtins and capabilities: dofile, loadfile, load, loadstring, require(...) function calls, module, getfenv, setfenv, collectgarbage, string.dump, os, io, filesystem, network, dynamic code loading. The server preprocessor directives described below are allowed.

Injected globals:
- payload: request JSON converted to a Lua table. Read from this.
- ctx: server context. Contains player_id, game_id, studio_id, timestamp, timestamp_ms, script_version, and optional enriched data.
  - ctx.script_version (integer): version number of the currently executing script. Use to guard version-specific logic.
- output: result table. Write all response data here.
- game: server helper API table.
- print(msg): alias for game.log(msg).

Available game API only:
- game.log(msg)
- game.grant_item(item_def_id, amount) -> err
- game.deduct_item(item_def_id, amount) -> err
- game.get_item_def_by_id(id) -> SSItemDefinition, err
- game.get_item_def_by_code(code) -> SSItemDefinition, err
- game.get_item_defs_by_ids(ids) -> SSItemDefinition[], err
- game.get_item_defs_by_codes(codes) -> SSItemDefinition[], err
- game.get_item_instance_by_id(id) -> SSInventoryItem, err
- game.get_item_quantity_by_code(code) -> number, err (0 when the player owns none)
- game.get_item_instances_by_code(code) -> SSInventoryItem[], err (empty list when the player owns none)
- game.update_item_private_properties(item_id, version, props) -> err
- game.set_item_level(item_id, version, level) -> err
- game.get_container_def_by_id(id) -> SSItemContainerDefinition, err
- game.get_container_by_id(id) -> SSItemContainer, err
- game.get_gacha_pack_by_id(id) -> SSGachaPack, err
- game.open_gacha_pack(pack_id [, container_id [, idempotency_key]]) -> SSGachaOpenResult, err
- game.open_gacha_pack_by_code_name(code_name [, container_id [, idempotency_key]]) -> SSGachaOpenResult, err
- game.open_reward_gacha_pack(pack_id [, idempotency_key]) -> SSGachaOpenResult, err (free reward; only after server-authoritative validation and with an event-derived idempotency key)
- game.open_reward_gacha_pack_by_code_name(code_name [, idempotency_key]) -> SSGachaOpenResult, err (free reward; only after server-authoritative validation and with an event-derived idempotency key)
- game.get_quest_def_by_id(id) -> SSQuestDefinition, err
- game.get_event_type_by_id(id_or_name) -> SSGameEventType, err
- game.get_event_type_by_name(name) -> SSGameEventType, err
- game.get_entity_def_by_id(id) -> SSEntityDefinition, err
- game.get_entity_def_by_key(key) -> SSEntityDefinition, err
- game.entity_pool_random(pool_key) -> SSEntityPoolSelection, err
- game.entity_pool_min(pool_key, stat_key [, count]) -> SSEntityPoolSelection[], err
- game.entity_pool_max(pool_key, stat_key [, count]) -> SSEntityPoolSelection[], err
- game.get_entity_pool_def_by_id(id) -> SSEntityPool, err
- game.get_entity_pool_def_by_key(pool_key) -> SSEntityPool, err
- game.get_preset_def_by_id(id) -> SSPresetDefinition, err
- game.get_preset_by_id(id) -> SSPreset, err
- game.get_preset_slots(preset_id) -> SSPresetSlot[], err
- game.get_equipped_in_slot(slot_key) -> SSInventoryItem, err
- game.battle_session_create(state) -> session_id, err
- game.battle_session_current_id() -> session_id, err
- game.battle_session_get(session_id) -> table, err
- game.battle_session_update(session_id, state) -> err
- game.battle_session_end(session_id [, end_data]) -> err
- game.battle_session_flee(session_id) -> err
- game.open_entity_drop_packs(session_id, entity_def_id, pack_ids) -> SSEntityDropPackResult[], err

Library scripts and require directives:
- A regular script may declare server preprocessor directives `require "libname"` or `require 'libname'` at the top of its body (one per line). These directives are not calls to the disabled Lua `require(...)` builtin.
- Each declared library is injected as a sandboxed global table: call its functions as `libname.func(args)`.
- Library names must match ^[a-z][a-z0-9_]*$.
- Library scripts (is_library = true) may only define Lua functions. Do not write top-level executable statements or `require` directives inside a library.

Backend event scripts (script_type = "event_script"):
- Run by the server, not by a caller. Nobody reads output; use game.log. One script per event per game, no automatic retries, one run per player.
- Always set: payload.event, payload.event_id, payload.game_id, payload.gamer_id (the player the run is for; game.* acts on this player).
- onGamerProgressCreated: first progress creation only; adds payload.progress_id.
- PlayerFinishMatch: each player still in a completed match; adds payload.match_id.
- MatchFinished: once per player when a match ends, completed or aborted (all disconnected). Adds payload.match_id, payload.state ("completed"|"aborted"), payload.close_reason, payload.reward_state ("done"|"none"|"failed"), payload.finished_players = {{gamer_id, profile_id, seat}}, payload.rewards = {{gamer_id, profile_id, seat, result ("winners"|"losers"), packs = {{pack_id, transaction_id, is_duplicate, items = {{item_definition_id, inventory_item_id, name, quantity, rarity, category}}}}}}. The packs and items are already granted; do not grant them again.
- Guard with `if payload.event ~= "<EventKey>" then return end` and key every grant on match_id or progress_id plus gamer_id.

Rules:
- Return only one Lua script body unless explanation is explicitly requested.
- Do not invent globals, modules, helper functions, or game API calls.
- Use only return fields defined in the provided RETURN_SCHEMAS.md.
- Check every err returned by game.* before using returned data.
- Write results to output and stop early with output.error on validation or game API failures.
- Prefer simple Lua 5.1 code. Avoid metatables, coroutines, and recursion unless required.
- Never include markdown fences in the returned script body.
```

Append the user's requested game logic and expected payload schema after this fixed context.
