# TASK-001 handoff: Core storage and CLI (M1)

Status: **complete**. All 141 tests for this task pass. No git commits made.

## Files created (all within the allowed list)

- `src/agent_sync/errors.py` — `AgentSyncError` base; `ValidationError` (names the field), `UsageError`, `NotInitializedError`, `ConflictError`, `DatabaseError`.
- `src/agent_sync/paths.py` — D1 root walk (config check before `.git` boundary, file or dir), D2 database location (`AGENT_SYNC_DB` absolute override; linked-worktree mapping via `git rev-parse --path-format=absolute --git-common-dir --show-toplevel`; non-`.git` common dir or no git → root itself).
- `src/agent_sync/db.py` — WAL / `foreign_keys=ON` / `busy_timeout=5000`, `isolation_level=None` with explicit `BEGIN IMMEDIATE` (`transaction()` context manager), `user_version` migrations applied one atomic transaction each with a re-check under the write lock; newer version refused untouched; append-only triggers on `events`.
- `src/agent_sync/models.py` — event types (13 + `external_change_detected`), priorities, verification statuses, author kinds; full input validation incl. unknown/system-assigned fields, bool-is-not-int, `changed_files` normalization to `/` with absolute/`..` rejection; `Event`, `Author`, `Verification`, `Session`, `PublishResult`, `Status` dataclasses with proposal-shaped `to_json()`; UTC `Z` timestamps.
- `src/agent_sync/core.py` — `AgentSync` per the task API (plus a small public `get_session` helper). D5 idempotency compares canonical JSON of the normalized input **and** the derived author; D6 cursor inheritance (max cursor of same-agent sessions), reopen-on-reregister with provider/model fill-or-update, cursor never back / never past revision; D7 updates exclude own events; D8 authorship derived from the session row, `unknown`/`user`/`external` otherwise; `init` creates only missing files (race-safe `open("x")`), never overwrites.
- `src/agent_sync/cli.py`, `src/agent_sync/__main__.py` — all 8 commands, `--json` on each, `--session`/`AGENT_SYNC_SESSION` fallback, `--as-user` (ignores env, conflicts with explicit `--session` → exit 2), `utf-8-sig` input from file/stdin bytes, UTF-8 stdout/stderr via `reconfigure`, one-line stderr errors, exit codes 0/1/2/3.
- `tests/conftest.py` — `project_root`/`sync` fixtures (real `tmp_path` SQLite files, no DB mocks), `cli_env`/`run_cli` subprocess helpers, git helpers.
- `tests/test_paths.py` (12 tests), `tests/test_db.py` (7), `tests/test_core.py` (86), `tests/test_cli.py` (32), `tests/test_concurrency.py` (4).
- `Docs/Handoffs/TASK-001.md` (this file).

Nothing else was modified: `pyproject.toml`, `__init__.py`, architecture/proposal docs untouched; `scanner.py` / `tests/test_scanner.py` not touched (another agent owns them; their fixtures are self-contained, so my `conftest.py` does not interfere).

## Tests — exact commands and real output

```
> python -m pytest tests/test_paths.py tests/test_db.py tests/test_core.py tests/test_cli.py tests/test_concurrency.py -q
141 passed in 12.84s

> python -m pytest --ignore=tests/test_scanner.py -q
141 passed in 12.71s
```

Full `python -m pytest` at the time of writing: **interrupted by a collection error in `tests/test_scanner.py`** (`SyntaxError: unterminated string literal`, line 180) — that file is being written concurrently by the TASK-002 agent and is outside my scope. An earlier full run (before their latest edit) showed `15 failed, 154 passed, 1 skipped`, with every failure in `tests/test_scanner.py`. All TASK-001 acceptance criteria are covered:

1. Root lookup from subdirectory, `.git` dir/file boundary, config-wins-over-`.git`, paths with spaces, `AGENT_SYNC_DB` override (+ relative override rejected).
2. Real linked worktrees with committed config: subdirectory project, root-level project, and open from a deeper subdirectory all resolve to the main worktree's `state.db`; main and linked worktree share one database.
3. Raw-SQL UPDATE/DELETE abort via triggers; newer `user_version` refused and left byte-untouched (no tables created); injected failing migration rolls back fully (`partial_marker` absent, `user_version` stays 1, earlier migration intact).
4. 4 separate OS processes × 25 events → 100 events, IDs exactly 1–100, per-process monotonic; 6 processes opening a not-yet-created database concurrently all succeed.
5. Idempotent retry (`created=False`), conflicting content/author reuse → `ConflictError`, same key+content published by 4 concurrent processes → one event, one `created=True`; same key+different content concurrently → exactly one winner, three conflicts.
6. All D6/D7 cursor rules: inheritance (max of same agent, 0 for other agents), reregister keeps cursor/reopens/updates metadata, agent mismatch error, ack at/below cursor no-op, above revision error, never moves back, updates exclude own and acknowledged events.
7. Every validation table rule parametrized (~50 cases) incl. unknown fields and `event_id`/`timestamp`/`author`; each error names the field and writes nothing.
8. CLI via `subprocess` + `python -m agent_sync`: every command, `--json` (single parsed JSON document), exit codes 0/1/2/3, BOM-prefixed file and BOM stdin, non-ASCII (`Ünïcödé 测试 🚀`) through stdin and stdout, env-session fallback, `--as-user` semantics, run from subdirectory, one-line stderr without tracebacks.
9. `init` twice preserves edited `project.md` and edited `config.json`, recreates only deleted files, keeps the database (API and CLI).

Concurrency tests were run repeatedly; stable.

## Deviations / decisions the spec left open

- **WAL retry loop in `db.connect`** (beyond literal D3): `PRAGMA journal_mode=WAL` does not honor `busy_timeout` and failed with "database is locked" when several processes first-created one database (caught by acceptance test 4). Added bounded backoff retry (≤5 s). This is the only behavior addition not explicitly spelled out in the architecture.
- Event output JSON always includes `details`, `references`, `idempotency_key` (null when absent) — a superset of the proposal's example shape.
- Knowledge headings chosen: `# Project knowledge`, `# Constraints`, `# Open questions` (spec says "heading only", text unspecified).
- CLI JSON shapes not fixed by the spec were defined as: init `{root, database}`; sync `{session_id, events}`; changes `{events}`; publish `{created, event}`; session/acknowledge → session object; status → `{revision, sessions:[…+unseen]}`.
- Missing session for `session end`/`sync`/`acknowledge` (no `--session`, no env) → exit 2 (usage); an unknown session id → exit 1 (domain). Unregistered `session_id` on `publish` → exit 1.
- `AGENT_SYNC_DB` relative path → domain error naming the variable.
- `base_revision` upper bound is checked inside the write transaction against the current revision (structural checks in `models.py`).

## Limitations

- D2's submodule/bare-repo branch (common dir not named `.git`) is implemented but only exercised indirectly; no real-submodule test (heavy setup). No-git and linked-worktree branches are fully tested.
- `git rev-parse` runs on every `database_path()` call (no caching) — a few ms per open; fine for CLI use.
- Timestamps have second precision; ordering guarantees come from `event_id`, not timestamps (per D4).
- `status()` computes unseen counts with one COUNT query per session — fine at M1 scale.
- No knowledge/messages/tasks/hooks/scanner surface added, per prohibitions.

## Open questions

1. Should publishing into an **ended** session be allowed? Currently yes (only reregistration reopens); the spec is silent.
2. Is the chosen heading text for the three knowledge files acceptable, or is exact wording expected downstream (M3)?
3. Should `sync --json` also include the session cursor and project revision? Currently `{session_id, events}` only.
