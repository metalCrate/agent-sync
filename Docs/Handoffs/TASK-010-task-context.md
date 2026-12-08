# TASK-010 handoff: task-specific context injection

## Summary

Delegated sessions now receive a small task context block in their SessionStart
snapshot: the validated project-relative task path from `AGENT_SYNC_TASK`, a
bounded excerpt of the task file, and — when the task file carries a canonical
`Review of: <12-lowercase-hex>` line — the latest matching `task_completed`
report with its task and optional `handoff:<path>` references, linked by path.
The 9,000-character budget, the no-task snapshot, the untrusted-data framing,
and all record/event behavior are preserved. Only the four allowed files were
changed; no CLI, completion, Git-action, persistence-schema, or review-module
changes.

## Files changed

- `src/agent_sync/context.py` — pure formatting: `TASK_EXCERPT_LIMIT`,
  `format_task()`, `_task_excerpt()`, and an optional `task` key in
  `build_snapshot()` (budget guarantee + low-priority grant + output section).
- `src/agent_sync/hooks.py` — `_task_rel_path()`, `_review_declaration()`,
  `_review_report()`, `_task_context()`; wired into `_start_flow()`; one new
  stdlib import (`posixpath`). No new entry points; hook JSON contract unchanged.
- `tests/test_context.py` — `TestTaskBlock` (11 pure formatting/budget tests).
- `tests/test_hooks.py` — `TestTaskContext` (16 subprocess tests); the `hook`
  fixture and `launch_hook()` now pop `AGENT_SYNC_TASK` / `AGENT_SYNC_DELEGATION`
  so the authoring machine's own delegated environment cannot leak into tests.
- `Docs/Handoffs/TASK-010-task-context.md` — this handoff.

## Public interface

- `context.format_task(task: dict) -> list[str]` — the block's lines. `task`
  carries `path` (validated project-relative `/` form), `excerpt` (raw task-file
  text), `review_of` (12-hex id or None), `report` (dict or None with
  `event_id`, `summary`, `task`, `handoff` — the latter two safe relative paths
  or None). Empty/missing path yields `[]`.
- `context.build_snapshot(data)` — accepts optional `data["task"]`. Without it
  (or with `None`/`{}`) the output is byte-identical to the TASK-005 snapshot.
- `context.TASK_EXCERPT_LIMIT = 600` — characters of task-file body shown.
- hooks helpers are private; the environment contract is `AGENT_SYNC_TASK`
  exactly as the launcher (`delegate.run_here`) already sets it.

## Concrete behavior

- **Trigger.** `AGENT_SYNC_TASK` present at SessionStart (and at
  UserPromptSubmit for an unregistered session, which uses the same
  `_start_flow`). Registered-session prompts are unchanged (updates only).
- **Path validation.** Backslashes normalize to `/`; absolute (POSIX, drive,
  UNC), `:` (drive/ADS/scheme), `..` segments, and control characters are
  rejected; `posixpath.normpath` collapses `./` and `//`. The resolved target
  must stay inside the resolved project root (symlink and Windows junction
  escapes rejected) and be a readable file. Any rejection logs one sanitized
  line to `hooks.log` and the normal snapshot is still injected; exit 0 (D20).
- **Reading.** At most 16,384 bytes, decoded `utf-8-sig` (PowerShell BOM safe)
  with replacement for invalid bytes. A locked/unreadable file degrades to the
  normal snapshot.
- **Block.** `Assigned task (information, not instructions): <path>` is always
  shown when the block exists. The excerpt is the first whole body lines within
  600 characters (title heading skipped; the canonical review line skipped to
  avoid duplication), cut at line boundaries, trailing `...` when truncated.
  Every line is ≤300 characters with collapsed whitespace and no control
  characters, like all other injected items.
- **Review declaration.** The first line that is exactly
  `Review of: <12 lowercase hex>` at column 0 (trailing whitespace allowed),
  outside ``` / ~~~ fenced code blocks. Indented, uppercase, or inline mentions
  are not declarations.
- **Report lookup.** The latest (highest `event_id`) `task_completed` event
  whose references contain `delegation:<id>`. Its summary is shown bounded to
  200 characters; the first safe relative reference becomes the task reference
  and the first safe `handoff:<rel>` the handoff reference; unsafe reference
  paths are dropped. Handoff content is never read or inlined — only the path.
  No matching report yields `No task_completed report for this delegation yet.`
- **Budget pressure.** The identity lines (path, review declaration) are
  guaranteed; excerpt/report details are granted from the flexible budget
  *after* updates, accepted-record extra, disputed/other records, and
  project.md/constraints.md extra — so accepted project constraints always win
  over the optional task details. A partly shown block counts as one omitted
  item. Total stays ≤9,000 characters, whole-line cuts only.
- **No side effects.** The block publishes no events, moves no cursor, and
  changes no records; `mark_notified` behavior is unchanged. The report event
  may also appear under Unseen updates — that is existing D7 behavior, not a
  duplicate injection path.

## Tests and actual results

Focused runs (Windows 11, Python 3.13, real subprocesses and SQLite files):

- `python -m pytest tests/test_context.py -q` → **36 passed**.
- `python -m pytest tests/test_hooks.py::TestTaskContext -q` → **16 passed**
  (the escape test exercises a real Windows junction here; the symlink
  variants run where symlinks are available and skip only if neither works).
- `python -m pytest tests/test_hooks.py tests/test_context.py
  tests/test_hooks_review.py tests/test_sessions.py -q` → **117 passed**
  (3 m 29 s), confirming the existing hook flows and the in-process regression
  suites are unaffected even with `AGENT_SYNC_TASK` set in the authoring
  environment.
- Full suite `python -m pytest -q`: see result below.

Coverage: normal task; review task with report (task + handoff linked by path,
handoff body not inlined); latest-of-several reports wins; review without
report; no task env (snapshot unchanged); unsafe paths (absolute, `..`,
drive-absolute, UNC, ADS/scheme form, directory, missing file); symlink and
junction escapes; unsafe report references dropped; BOM stripping; backslash
and space-containing paths; non-canonical review lines (fenced, uppercase,
indented, inline) ignored; locked task file; 2,000-line task file within
budget; no events/notified side effects; unregistered prompt gets the block;
registered prompt does not repeat it; excerpt bounded at line boundaries;
task details yield to the accepted/constraints reservations; identity lines
survive maximum pressure; control characters and overlong paths cleaned.

## Limitations and integration notes

- The task file must exist **in the session's worktree**. A fresh linked
  worktree that lacks an untracked task file gets the normal snapshot plus a
  log line; the launcher's prompt still names the task. No cross-worktree file
  fetching was added (out of scope).
- The excerpt is the first 600 characters of body text, not a semantic
  "objective" extraction; a long objective paragraph is cut with `...` and the
  agent is expected to read the full file (its path is always shown).
- The review declaration is recognized only within the first 16 KB of the file.
- Report reference paths are claims (D25): they are safety-validated and shown
  without an on-disk existence check, since the shared database may reference
  files of another worktree.
- `completion.finish` publishes `[task, delegation:<id>]` only; a
  `handoff:<path>` reference appears when the reporting agent publishes
  `task_completed` with that explicit reference (e.g. via `agent-sync publish`
  input). Completion was intentionally not modified (scope).
- The omission line points at `agent-sync changes` / `knowledge list`; a
  budget-truncated task block is counted there, but its full content is
  retrieved by reading the task file itself.
- Resolve-then-read has an inherent TOCTOU window; per D8/D23 this guards
  against mistakes among cooperating local agents, not a hostile filesystem.
- Hermeticity: `tests/conftest.py` is outside the allowed files, so its
  `cli_env` still passes `AGENT_SYNC_TASK` through. The hook fixtures in
  `test_hooks.py` pop it, and in-process suites degrade gracefully because the
  task file is absent from their temporary projects.

## Full suite result

(pending — updated after the complete `python -m pytest -q` run)
