# TASK-053 Live deterministic transcript progress and hub display

Expected handoff: Docs/Handoffs/TASK-053-live-progress-and-hub-display.md

## Objective

Implement deterministic live transcript progress parsing in `live.py` (Issue 2, Fix 1) and display task titles (`<Title> · <id>`), live progress, and self-reported milestones in the web hub (`hub.py` + `src/agent_sync/data/web/`):

1. **Deterministic transcript progress (`src/agent_sync/live.py`):**
   - Add `read_live_progress(transcript_path: Path) -> dict | None`:
     - Strictly read-only, reusing `live.py`'s bounded 256 KiB tail reading and line-safety rules (no network, no DB writes, returns `None` if transcript is missing or unreadable, D31/D33).
     - Scans the parsed tail entries to compute deterministic, non-LLM progress stats:
       - `turns`: count of assistant/user message entries in the tail (integer)
       - `edited_files_count`: count of distinct file paths passed to `Edit`/`Write`/`MultiEdit`/`NotebookEdit` tool calls seen in the tail
       - `last_tool`: name of the most recent tool call (or `None`)
       - `last_detail`: short clipped (~60 char) detail of the most recent tool call (e.g. target filename basename or command prefix, sanitized single-line)
       - `phase`: deterministic phase string inferred from the most recent tool activity (`"reporting"` if running `agent-sync finish` or writing a handoff under `Docs/Handoffs/`, `"testing"` if running `pytest`/`unittest`/`evals`, `"editing"` if `Edit`/`Write`/`MultiEdit` was used recently or `edited_files_count > 0` with recent edits, `"exploring"` if `Read`/`Grep`/`Glob`/`WebSearch`/`WebFetch` or read-only commands, else `"working"`).
     - Returns `{"turns": int, "edited_files_count": int, "last_tool": str | None, "last_detail": str | None, "phase": str, "clipped_tail": bool}`.
2. **Hub backend (`src/agent_sync/hub.py`):**
   - Strictly read-only (D29).
   - Extract `title` from `task_started.references` (`title:<text>`, falling back to `None` if absent) and include `"title"` on each delegation row.
   - Extract the latest self-reported milestone for each delegation from events referencing `delegation:<id>` with `"kind:progress"` in `references` (recording `"milestone": {"summary": ..., "phase": ..., "timestamp": ..., "event_id": ...}` or `None`).
   - For active/running delegations with a resolved transcript path (or via `read_live_progress`), attach `"live_progress": {...}` (or `None` if no transcript exists). Do not fabricate progress when no transcript exists.
3. **Web hub UI (`src/agent_sync/data/web/app.js`, `src/agent_sync/data/web/app.css`):**
   - In the delegations list/cards:
     - Display `<Title> · <id>` when `title` is present (keeping `<id>` visible so `wait`/`review` still work), falling back to `<id>` when absent.
     - Show a compact live-progress line for running/active delegations when `live_progress` or `milestone` is available (e.g. `phase · N turns · M edits · last: Tool detail` and/or the latest self-reported milestone), clearly styled and XSS-safe (`textContent`, never `innerHTML` with untrusted text).

## Relevant files

- `Docs/Architecture.md` (D29, D30, D31, D33)
- `src/agent_sync/live.py`
- `src/agent_sync/hub.py`
- `src/agent_sync/data/web/app.js`
- `src/agent_sync/data/web/app.css`
- `tests/test_live.py`, `tests/test_hub.py`, `tests/test_hub_web.py`

## Architectural constraints

- `Docs/Architecture.md` D29, D30, D31, D33.
- Python 3.11+ stdlib only at runtime; no outbound network or LLM calls; `hub.py` and `live.py` must remain strictly read-only.
- Never render raw transcript/title/milestone strings via `innerHTML`; use DOM `textContent`.
- Do not touch `delegate.py`, `completion.py`, `cli.py`, `models.py`, or `db.py` (another agent is editing those in parallel).

## Allowed modifications

- `src/agent_sync/live.py`
- `src/agent_sync/hub.py`
- `src/agent_sync/data/web/app.js`
- `src/agent_sync/data/web/app.css`
- `tests/test_live.py`
- `tests/test_hub.py`
- `tests/test_hub_web.py`
- `Docs/Handoffs/TASK-053-live-progress-and-hub-display.md`

## Prohibited modifications

- All other files (especially `delegate.py`, `completion.py`, `cli.py`, `models.py`, `db.py`).
- Do not commit or delegate further.

## Acceptance criteria

1. `live.read_live_progress` parses bounded transcript tails read-only, infers deterministic phases (`reporting`, `testing`, `editing`, `exploring`, `working`), counts turns and edited files, handles missing/malformed transcripts cleanly, and returns `None` when absent.
2. `hub.py` exposes `title`, `milestone`, and `live_progress` on delegation rows read-only without breaking existing hub JSON contracts.
3. `app.js` renders `<Title> · <id>` and compact live progress / milestone status using `textContent` (XSS-safe).
4. All tests in `tests/test_live.py`, `tests/test_hub.py`, and `tests/test_hub_web.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_live.py tests/test_hub.py tests/test_hub_web.py`

## Stop conditions

- If any test outside allowed files breaks, document it in the handoff rather than editing prohibited files.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-053-live-progress-and-hub-display.md`.
