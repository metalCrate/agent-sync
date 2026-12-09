# TASK-052 Deterministic task title at delegation and agent-sync progress CLI

Expected handoff: Docs/Handoffs/TASK-052-task-title-and-progress-cli.md

## Objective

Implement deterministic task-title extraction at delegation launch (Issue 1) and an optional self-reported `agent-sync progress` milestone command for delegated sessions (Issue 2, Fix 2):

1. **Deterministic task title (`src/agent_sync/delegate.py`):**
   - Add `extract_task_title(task_path: Path) -> str | None`:
     - Reads the task file as `utf-8-sig` (D12), ignores fenced code blocks, and looks first for a top-level `Title:` metadata line, then falls back to the first `# ...` H1 heading (stripping leading `TASK-XXX ` / `SEARCH-XXX ` / `AUDIT-XXX ` / `PLAN-XXX ` / `FIX-XXX ` prefix if followed by a title, or keeping the whole heading text if short), and finally falls back to `task_path.stem`.
     - Sanitizes to a single line of at most 80 characters (using the same control-char/whitespace cleaning as `clean_source`) and refuses/redacts if it contains a provider key value.
   - In `_publish_start_event` (when `task_started` is published): append `"title:<cleaned_title>"` to `references` when non-empty.
   - Also pre-approve `agent-sync progress` alongside `agent-sync finish` in `FINISH_TOOLS` (`--allowedTools`) so unattended/strict delegated sessions can report milestones without prompting.
2. **Self-reported milestone (`src/agent_sync/completion.py`, `src/agent_sync/cli.py`):**
   - In `completion.py`: add `PROGRESS_PHASES = ("exploring", "implementing", "testing", "reporting", "blocked")` and `progress(sync: AgentSync, message: str, session_id: str | None = None, *, phase: str | None = None) -> Event`:
     - Requires a delegated session (`AGENT_SYNC_DELEGATION` and `AGENT_SYNC_TASK` set, raising `DelegationError` otherwise, just like `finish`).
     - Validates `message` is a non-blank string (≤ 500 chars) and optional `phase` is in `PROGRESS_PHASES`.
     - Publishes a `low`-priority `"message_sent"` event with `summary=message`, `references=[task, f"delegation:{check_id(delegation)}", "kind:progress"]` (plus `f"phase:{phase}"` if provided). Does NOT count as `task_completed` so `wait` does not wake early.
   - In `cli.py`:
     - Add `agent-sync progress MESSAGE [--phase exploring|implementing|testing|reporting|blocked] [--session ID] [--project DIR] [--json]`.
     - Document `agent-sync progress` briefly in `GUIDE`.

## Relevant files

- `Docs/Architecture.md` (D24, D25, D30)
- `src/agent_sync/delegate.py`
- `src/agent_sync/completion.py`
- `src/agent_sync/cli.py`
- `tests/test_delegate.py`, `tests/test_completion.py`, `tests/test_cli.py`

## Architectural constraints

- `Docs/Architecture.md` D12, D24, D25, D30.
- Python 3.11+ stdlib only at runtime; no outbound network or LLM calls; Windows (paths with spaces, PowerShell UTF-8 BOMs) and POSIX compatible.
- Do not touch `live.py`, `hub.py`, `hub_web.py`, or `src/agent_sync/data/web/*` (another agent is editing those in parallel).

## Allowed modifications

- `src/agent_sync/delegate.py`
- `src/agent_sync/completion.py`
- `src/agent_sync/cli.py`
- `tests/test_delegate.py`
- `tests/test_completion.py`
- `tests/test_cli.py`
- `Docs/Handoffs/TASK-052-task-title-and-progress-cli.md`

## Prohibited modifications

- All other files (especially `live.py`, `hub.py`, `hub_web.py`, `src/agent_sync/data/web/*`, `models.py`, `db.py`).
- Do not commit or delegate further.

## Acceptance criteria

1. `extract_task_title` deterministically extracts `Title:` or the first H1 heading (BOM-safe, fence-aware, ≤ 80 chars, single-line, no provider key values) and `_publish_start_event` attaches `"title:<text>"` to `task_started.references`.
2. `FINISH_TOOLS` includes `agent-sync progress` alongside `agent-sync finish`.
3. `completion.progress` and `agent-sync progress` validate delegated env, message, and optional phase, publish a `low`-priority `message_sent` event with `delegation:<id>` and `kind:progress`, and do not trigger `wait()` completion.
4. All tests in `tests/test_delegate.py`, `tests/test_completion.py`, and `tests/test_cli.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_delegate.py tests/test_completion.py tests/test_cli.py`

## Stop conditions

- If any test outside allowed files breaks, document it in the handoff rather than editing prohibited files.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-052-task-title-and-progress-cli.md`.
