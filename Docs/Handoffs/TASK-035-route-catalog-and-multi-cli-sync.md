# TASK-035 Handoff — Tiered Route Catalog, Usage Aggregation, and Multi-CLI Sync

**Status:** Complete (Phases 1–3). **Date:** 2026-12-08.

## Summary of Changes

### Phase 1 — Tiered Route Catalog, Effort & Availability
- **`src/agent_sync/data/providers.json`:** Expanded to 4 providers (`qwencloud`, `openai`, `google`, `claude`) and 11 tiered routes (`flash-t1`, `qwen-t2`, `glm-review` marked `available: true`; `sol-t2`, `hydrogen-t2`, `neon-t3`, `sol-t3`, `neon-t4`, `astra-t4`, `opus-t3`, `sonnet-t2` marked `available: false` with explicit `unavailable_reason`), each declaring `provider`, `runner`, `model`, `tier` (`1..4`), `effort`, `tasks`, and `available`.
- **`src/agent_sync/delegate.py`, `main_session.py`, `cli.py`, `mcp_server.py`:**
  - Backward-compatible `load_providers()` merges both top-level `routes` and legacy `providers.<name>.models` overrides in `~/.agent-sync/providers.json`.
  - Shared `EFFORTS = ("low", "medium", "high", "xhigh", "max")` and `validate_model_effort()` blocking audited routing anti-patterns (`sonnet` at `xhigh`, `gemini-4-hydrogen` at `low`).
  - `delegate` (`--model` / `--route` / `--agent` and optional `--effort`) and MCP `delegate` (`model` + optional `effort`) accept either route IDs (`flash-t1`) or unambiguous model IDs (`qwen4-max`), inject `AGENT_SYNC_ROUTE`, and fail closed in preflight on `available: false` routes (suggesting available alternatives in the same tier).
  - `delegate --list` (`--json` and text) and MCP `list_models` order entries by `(not available, tier, route)` and expose `route`, `tier`, `effort`, `runner`, `tasks` (aliased to `role`), `available`, and `unavailable_reason`.

### Phase 2 — Route, Tier & Rolling-Window Usage Aggregation
- **`src/agent_sync/hooks.py`:** `_identity()` records `AGENT_SYNC_ROUTE` in `sessions.agent` while preserving raw model IDs in `sessions.model` (no DB schema migration required).
- **`src/agent_sync/metrics.py`:** `compute_metrics()` adds `sessions.by_route`, `sessions.by_tier`, and a top-level `routing` summary (`sessions_by_route`, `sessions_by_tier`, `completed_tasks_by_route`, `completed_tasks_by_tier`, plus deterministic `now`-anchored `rolling_windows.last_5h` and `rolling_windows.last_7d` task counts without any token/cost fabrication).

### Phase 3 — Multi-CLI Sync (`AGENTS.md`, Antigravity MCP & Hooks)
- **`CLAUDE.md` & `AGENTS.md`:** Replaced `CLAUDE.md` with `@AGENTS.md` so Claude Code, Codex, and Antigravity share a single authoritative rule file without drift.
- **`src/agent_sync/mcp_server.py` & `cli.py`:** Added `agent-sync mcp --config --client agy` emitting the `mcpServers` JSON document for `~/.gemini/config/mcp_config.json` (keeping `--client codex` TOML as default).
- **`src/agent_sync/installer.py` & `hooks.py`:** Added `agent-sync hooks install --client agy` / `uninstall --client agy` managing `.agents/hooks.json` (`agent-sync` entry, preserving other workspace hooks) and `_handle_agy()` normalizing Antigravity camelCase protojson events (`SessionStart`, `PreInvocation` gated on `invocationNum == 0`, `PreToolUse` `--as-user` -> `force_ask`, `PostToolUse` `write_file|edit_file`, and `Stop` `continuationActive` -> `continue`).
- **`Docs/Architecture.md`:** Updated D24 and D28 to reflect tiered route metadata, availability/anti-pattern validation, and Antigravity MCP/hooks integration.

## Verification & Next Step (Phase 4)
- Full `pytest` suite verified (`1263 passed, 14 skipped`).
- **Phase 4 (deferred until CLIs are installed):** Once `@openai/codex` (`codex`) and Antigravity CLI (`agy`) are installed on `PATH` and authenticated, wire `codex exec` and `agy -p` runner dispatch in `delegate.py` and flip `sol-*`, `astra-*`, `hydrogen-*`, and `neon-*` to `"available": true`.
