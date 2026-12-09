# TASK-035 Tiered Route Catalog, Usage Aggregation, and Multi-CLI Sync

Expected handoff: Docs/Handoffs/TASK-035-route-catalog-and-multi-cli-sync.md

## Objective
Implement the approved multi-provider route catalog (`tier`, `effort`, `tasks`, `runner`, `available`, anti-pattern validation), route/tier/rolling-window usage aggregation in `metrics.py`, and multi-CLI sync (`AGENTS.md`/`CLAUDE.md` deduplication, `agent-sync mcp --config --client agy`, and `.agents/hooks.json` Antigravity hooks).

## Relevant files
- `Docs/Architecture.md`, `AGENTS.md`, `CLAUDE.md`, `README.md`
- `src/agent_sync/data/providers.json`
- `src/agent_sync/delegate.py`, `src/agent_sync/main_session.py`, `src/agent_sync/cli.py`, `src/agent_sync/mcp_server.py`
- `src/agent_sync/hooks.py`, `src/agent_sync/installer.py`, `src/agent_sync/metrics.py`
- `tests/test_delegate.py`, `tests/test_mcp.py`, `tests/test_cli.py`, `tests/test_metrics.py`, `tests/test_hooks.py`, `tests/test_installer.py`

## Architectural constraints
- `Docs/Architecture.md` is authoritative (Python 3.11+ stdlib only, no outbound network/LLM calls, Windows + POSIX, SQLite WAL).
- Preserve backward compatibility with legacy `~/.agent-sync/providers.json` `models` maps and `--model <model_id>` invocations.
- Keep GPT (`codex`), Gemini (`agy`), and transitional Claude native routes `available: false` until their runners/subscriptions are enabled.

## Allowed modifications
- `Docs/Architecture.md`, `AGENTS.md`, `CLAUDE.md`, `README.md`
- `src/agent_sync/data/providers.json`
- `src/agent_sync/delegate.py`, `src/agent_sync/main_session.py`, `src/agent_sync/cli.py`, `src/agent_sync/mcp_server.py`
- `src/agent_sync/hooks.py`, `src/agent_sync/installer.py`, `src/agent_sync/metrics.py`
- `tests/test_delegate.py`, `tests/test_mcp.py`, `tests/test_cli.py`, `tests/test_metrics.py`, `tests/test_hooks.py`, `tests/test_installer.py`
- `Docs/Tasks/TASK-035-route-catalog-and-multi-cli-sync.md`, `Docs/Handoffs/TASK-035-route-catalog-and-multi-cli-sync.md`

## Prohibited modifications
- Do not modify `db.py` schema (`SCHEMA_VERSION` stays 4).
- Do not fabricate token or dollar estimates in `metrics.py`.

## Acceptance criteria
1. **Phase 1 (Route Catalog):** `providers.json` defines `routes` across Tiers 1-4 (`flash-t1`, `qwen-t2`, `glm-review`, `sol-t2`, `hydrogen-t2`, `neon-t3`, `sol-t3`, `neon-t4`, `astra-t4`, `opus-t3`, `sonnet-t2`) with `provider`, `runner`, `model`, `tier`, `effort`, `tasks`, `available`, and `unavailable_reason`. Anti-patterns (`sonnet` + `xhigh`, `gemini-4-hydrogen` + `low`) fail validation. `delegate` and MCP `delegate` accept route IDs or unambiguous model IDs, support optional `effort`, pass `AGENT_SYNC_ROUTE`, and fail closed on `available: false`. `list_models` surfaces the route metadata cleanly.
2. **Phase 2 (Usage Aggregation):** `hooks.py` tags sessions with `AGENT_SYNC_ROUTE` when present; `metrics.compute_metrics` aggregates `by_route`, `by_tier`, and deterministic `tasks_last_5h` / `tasks_last_7d` windows.
3. **Phase 3 (Multi-CLI Sync):** `CLAUDE.md` imports `@AGENTS.md`; `agent-sync mcp --config --client agy` outputs JSON for `~/.gemini/config/mcp_config.json`; `agent-sync hooks install --client agy` writes `.agents/hooks.json` and `hooks.py` normalizes Antigravity hook payloads into `state.db`.

## Required tests
- `python -m pytest`
