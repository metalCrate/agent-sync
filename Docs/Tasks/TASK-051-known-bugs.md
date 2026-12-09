# TASK-051 Fix known bugs: start --model route resolution, worktree setup cache, and blocked completion outcome

Expected handoff: Docs/Handoffs/TASK-051-known-bugs.md

## Objective

Fix the three open known bugs listed in `Docs/Roadmap.md` (and `Docs/Handoffs/SESSION-2026-12-09-state.md`):

1. **Bug 1 — `agent-sync start --model <route>` passes the route name to Claude as a model name (`src/agent_sync/main_session.py`):**
   - Resolve `--model` through `delegate._resolve_route` (or `delegate.load_providers` route lookup) the same way `delegate` does, so passing `--model flash-t1` or `--model qwen-t2` resolves to the route's actual `model`, `provider`, and default `effort`, and rejects unavailable/unimplemented routes cleanly. Keep backward compatibility for unambiguous raw model names and saved session records.
2. **Bug 2 — Git worktrees of one repository overwrite each other's `setup_cache.json` entries (`src/agent_sync/installer.py`):**
   - Because all linked git worktrees share one database directory (D2), `setup_cache.json` beside `state.db` is shared across worktrees. Key the per-project hook cache entries in `setup_cache.json` by resolved worktree root path (`str(Path(root).resolve())`, normalized consistently on Windows), while remaining backward-compatible when reading an older un-keyed `setup_cache.json` (treating legacy format as a cache miss and upgrading on write).
3. **Bug 3 — Blocked runs are logged as `task_completed` with no `blocked` outcome (`src/agent_sync/completion.py`, `src/agent_sync/hub.py`, `src/agent_sync/metrics.py`):**
   - In `completion.finish(..., blocked: bool = False)`: when `blocked=True`, record `"outcome:blocked"` in `references` (and set `verification.status` to `"blocked"` if no verification object was provided, or preserve an explicit verification object while still tagging `"outcome:blocked"`). Keep the event type `task_completed` so `wait()` still wakes cleanly, while exposing `"outcome": "blocked"` (vs `"reported"` / `"completed"`) in `completion` helpers, `hub.py` delegation rows, and `metrics.py` delegation outcomes (`outcomes["blocked"]`).
   - Note: do NOT edit `cli.py` (another agent is editing it in parallel); the `--blocked` CLI flag wiring will be added during integration after this task finishes.

## Relevant files

- `Docs/Roadmap.md` (Known bugs)
- `Docs/Architecture.md` (D2, D24, D25, D27, D28)
- `src/agent_sync/main_session.py`, `tests/test_sessions.py`
- `src/agent_sync/installer.py`, `tests/test_installer.py`
- `src/agent_sync/completion.py`, `src/agent_sync/hub.py`, `src/agent_sync/metrics.py`
- `tests/test_completion.py`, `tests/test_hub.py`, `tests/test_metrics.py`

## Architectural constraints

- `Docs/Architecture.md` D2, D24, D25, D27, D28, D29.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, case-insensitive drive letters) and POSIX compatible.
- `hub.py` and `metrics.py` remain strictly read-only.
- Do not touch `cli.py`, `db.py`, `models.py`, `knowledge.py`, `core.py`, `delegate.py`, or `Docs/Architecture.md` (other agents are editing those in parallel).

## Allowed modifications

- `src/agent_sync/main_session.py`
- `src/agent_sync/installer.py`
- `src/agent_sync/completion.py`
- `src/agent_sync/hub.py`
- `src/agent_sync/metrics.py`
- `tests/test_sessions.py`
- `tests/test_installer.py`
- `tests/test_completion.py`
- `tests/test_hub.py`
- `tests/test_metrics.py`
- `Docs/Handoffs/TASK-051-known-bugs.md`

## Prohibited modifications

- All other files (especially `cli.py`, `db.py`, `models.py`, `knowledge.py`, `core.py`, `delegate.py`, `Docs/Architecture.md`).
- Do not commit or delegate further.

## Acceptance criteria

1. `main_session` resolves route IDs (e.g. `flash-t1`, `qwen-t2`) to their provider, actual model name, and default effort, and rejects unavailable routes, while preserving direct unambiguous model names.
2. Two different worktree roots sharing one DB directory maintain independent `setup_cache.json` entries without overwriting each other, and legacy `setup_cache.json` files do not crash.
3. `completion.finish(..., blocked=True)` tags `"outcome:blocked"`, wakes `wait`, and is surfaced distinctly as `"blocked"` in `hub.py` and `metrics.py` (`outcomes["blocked"]`).
4. All tests in `tests/test_sessions.py`, `tests/test_installer.py`, `tests/test_completion.py`, `tests/test_hub.py`, and `tests/test_metrics.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_sessions.py tests/test_installer.py tests/test_completion.py tests/test_hub.py tests/test_metrics.py`

## Stop conditions

- If `models.py` restricts `verification.status` values (so `"blocked"` would fail `models.py` validation), do NOT edit `models.py`; use `"outcome:blocked"` in `references` (and keep `verification.status` valid, e.g. `"unverified"` or omitted) and note this in the handoff.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-051-known-bugs.md`.
