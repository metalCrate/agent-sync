# TASK-005 — Claude Code hooks (M4) handoff

Model: qwen4-max
Date: 2026-12-06

## Status

Done. Hook entry point (`python -P -m agent_sync hook`), all six events,
tracked edits (migration 4, D22), notification state (D21), the pure snapshot
formatter (D23), the installer, `guide`, flag-based `publish` and
`allow_abbrev=False` are implemented per the task specification. The full
test suite passes on Windows 11 (the authoring platform, Python 3.13.2).
No git commits were made (prohibited). No hooks were installed in this or
any real project; `~/.claude*` was never touched; `claude` was never started;
no packages were installed; tests use `tmp_path` only.

## Files changed

### New

- `src/agent_sync/hooks.py` — hook dispatch and handlers. Top level imports
  only stdlib + `paths`/`errors`; every core/db/scanner import is lazy inside
  handlers, so the PreToolUse shell guard never imports the core or opens the
  database. `handle()` catches every per-event failure (D20): SessionStart
  falls back to a short `systemMessage`, other events to no output; always
  exit 0. ASCII-escaped JSON output. `hooks.log` append with pre-append
  truncation below 1 MB; prompts, commands and file contents are never
  logged (regression-tested with sentinel strings).
- `src/agent_sync/context.py` — pure formatting, no package imports:
  `clean_line`, `format_event`, `format_record`, `fit_lines`, `omission_line`,
  `build_snapshot`. 9,000-char total, whole-line cuts, 300-char items,
  15-update cap, 2,000-char content reservations for accepted records and
  for project.md+constraints.md, omission line with count and commands.
- `src/agent_sync/installer.py` — `check_importable()` (real subprocess,
  `sys.executable -c "import agent_sync"`, no PYTHONPATH, cwd = temp dir),
  `install()` (merge into `.claude/settings.local.json`, atomic write, BOM
  tolerated, invalid file untouched with error, repeat = no write, changed
  Python path replaced in place, then one detection), `uninstall()` (only
  AgentSync's entries and the containers they leave empty).
- `tests/test_hooks.py` — 44 tests, all hooks as real subprocesses with JSON
  on stdin (acceptance 1-8, 11, the 500-record end-to-end snapshot and the
  5,000-file timings).
- `tests/test_context.py` — 25 pure formatting tests (acceptance 9).
- `tests/test_installer.py` — 26 tests (acceptance 10 and 12, publish flags,
  `allow_abbrev=False`).
- `Docs/Handoffs/TASK-005.md` — this file.

### Extended (allowed)

- `src/agent_sync/db.py` — `SCHEMA_VERSION = 4`; added `_M4`: `sessions.notified`
  and `sessions.stop_reminded` (INTEGER NOT NULL DEFAULT 0), table `edits`
  (`worktree`, `path`, `display_path`, `digest`, `session_id` FK, `updated_at`;
  PK `(worktree, path, session_id)` — same keys as `claims`), index on
  `session_id`. **Migrations 1-3 are byte-for-byte unchanged** (verified by
  diff).
- `src/agent_sync/core.py` — `publish_event` now also settles the session's
  tracked edits of its `changed_files` in the current worktree, in the same
  transaction (D22). New methods: `ensure_session` (keeps a known session's
  agent label), `session_exists`, `mark_notified` (monotonic),
  `get_unnotified_updates` (beyond both notified and cursor, not own),
  `count_edits`, `track_edit` (upsert), `publish_unpublished_edits` (one
  event per worktree + row deletion in one transaction, no claims),
  `stale_edit_sessions` (>2 h, excluding the starting session),
  `claim_stop_reminder` (check-and-flag in one write transaction),
  `snapshot_data` (plain JSON-able data for context.py).
- `src/agent_sync/detection.py` — `_load_tracked()` reads `edits` digests per
  worktree under the write lock; `_unclaimed()` treats content equal to any
  tracked digest like claimed content (optional `tracked` parameter, existing
  call shape preserved). Detection never deletes `edits` rows; claim
  deletion is unchanged.
- `src/agent_sync/scanner.py` — only the permitted addition: public
  `is_excluded(root, rel, config) -> bool` applying the scan's exact exclude
  rules (defaults + Unity + config, case-insensitive) to one path.
- `src/agent_sync/cli.py` — `allow_abbrev=False` on EVERY parser (main,
  parents, all subparsers); `hooks install|uninstall` and `guide` dispatched
  before `AgentSync.open` (guide works without a project); `publish` accepts
  `--type/--summary/--details/--system/--file...` instead of FILE (the FILE
  form still works — see deviation 11); `GUIDE_TEXT`; `_project_relative`.
- `src/agent_sync/__main__.py` — handles `hook` before importing the CLI.

`models.py`, `errors.py`, `paths.py`, `knowledge.py` were allowed but needed
no change: `Session`'s dataclass/JSON shape is untouched (notified and
stop_reminded stay internal), so no existing output contract moved.

### Existing tests modified (only where the schema version broke them)

1. `tests/test_knowledge.py` — `test_v2_database_with_data_upgrades_without_loss`
   asserted `user_version == 3` after upgrade; now asserts
   `== db.SCHEMA_VERSION` (4), with a comment. **This is the only change to
   any existing test file.** All `*_review.py` files were NOT modified and
   pass. No prohibited file was touched (`Docs/Architecture.md`,
   `pyproject.toml`, migrations 1-3).

## Test command and real output

```
python -m pytest
```

Real output summary (Windows 11, Python 3.13.2, full suite):

```
554 passed, 4 skipped in 78.31s (0:01:18)
```

The 4 skips are the pre-existing Windows privilege/platform skips in
`test_scanner.py` (1) and `test_scanner_review.py` (3), unrelated to this task.

New tests alone:

```
python -m pytest tests/test_context.py tests/test_hooks.py tests/test_installer.py -q
95 passed in 41.42s
```

The pre-existing suite (with the implementation changes, before the new test
files were added) gave `459 passed, 4 skipped in 37.28s`.

### Acceptance coverage

1. `TestTwoSessions::test_full_flow` — A edits+publishes; B sees event 1
   exactly once at its next prompt (second prompt: no output); acknowledge
   moves the cursor; after `compact` B gets the snapshot again. Plus
   unregistered-prompt handling, notified/cursor floor, env-file rules,
   identity (input model → ANTHROPIC_MODEL → claude-code; provider from
   ANTHROPIC_BASE_URL host; label kept when the model changes), ASCII output.
2. `TestTrackedEdits` — tracked edit not external, later user edit is;
   publish settles; detection keeps the row; prompt shows the unpublished-
   edits line; NotebookEdit/subagent; excluded, outside-project,
   other-database and git-ignored files not tracked; linked worktree tracked
   under its own worktree key with the shared database.
3. `TestAutoPublication` — SessionEnd publishes once per worktree (real
   linked worktrees), ends the session, no scan; does not claim a file
   someone else changed afterwards (claims table empty, detection reports
   it); stale race with 4 simultaneous SessionStart **processes** publishes
   exactly once; the starting session is excluded from stale publication;
   recent edits are not stale; 4-process SessionEnd race publishes exactly
   once.
4. `TestStop` — blocks once, not after publishing, never with
   `stop_hook_active` (which also does not consume the reminder), 4-process
   Stop race blocks exactly once.
5. `TestGuard` — Bash and PowerShell `--as-user` → `ask` with reason;
   harmless commands → no output; no database opened (no -wal/-shm, no
   hooks.log, db mtime unchanged); no project → nothing.
6. `TestFailures` — all six events × {no project, invalid JSON/UTF-8, missing
   fields, locked database (real `msvcrt` byte-range lock on Windows, chmod
   000 on POSIX), corrupt database, broken config.json}: always exit 0 with
   valid or empty output; SessionStart total failure → `systemMessage`;
   broken config still injects with the "could not be checked" line; log
   stays below 1 MB and never contains the sentinel prompt/command.
7. `TestShadowedStdlib` — a project containing its own `json.py` and
   `sqlite3.py` (both raise on import): SessionStart, guard and PostToolUse
   all work under `-P`.
8. Worktrees, outside files, ignored/excluded files and subagent input are
   covered in `TestTrackedEdits` (see 2).
9. `test_context.py` (500 long records, reservations, multi-line/control
   characters, non-ASCII, ordering, caps, omission line) plus
   `test_500_records_snapshot_through_subprocess` end-to-end.
10. `TestInstall`/`TestImportCheck` — install, repeat (byte- and
    mtime-identical), uninstall, foreign hooks/settings preserved, changed
    Python path replaced, BOM, invalid file untouched, paths with spaces
    (project AND interpreter path), the installed command runs without a
    shell, import check fails with a `pip install` suggestion on an
    uninstalled Python and passes in the venv, a project-local fake package
    cannot satisfy the check.
11. `test_v3_database_with_data_upgrades_without_loss` — sessions, events,
    knowledge and a baseline survive 3→4; notified/stop_reminded default 0;
    a hook works on the upgraded database.
12. `test_guide_prints_and_every_command_parses` — all 26 guide commands
    parse with the real parser; `TestGuideAndAbbrev` also proves `--as`
    cannot bypass the required `--as-user`.

### Hook wall times in a project with 5,000 files (real run, `-s`)

```
Hook wall times in a 5,000-file project (Windows, Python 3.13.2):
  SessionStart (first scan): 3.44s
  SessionStart (quiet): 0.26s
  UserPromptSubmit (quiet): 0.27s
  PreToolUse (harmless): 0.06s
  PreToolUse (--as-user): 0.06s
  PostToolUse (Write): 0.15s
  Stop (with edits): 0.11s
  SessionEnd: 0.11s
```

All within the installed timeouts (60 s SessionStart, 30 s UserPromptSubmit,
10 s otherwise). The first scan pays for hashing 5,000 files; quiet runs
reuse the baseline digests. Reproduce with
`python -m pytest tests/test_hooks.py::test_hook_timings_with_5000_files -s`.

## Failures during development (reported as failures)

1. First `test_hooks.py` run: **3 failed, 39 passed**.
   - The shadowing test (acceptance 7) failed: the project's `json.py` WAS
     imported despite `-P`. Root cause: the shared `cli_env` fixture builds
     `PYTHONPATH = src + os.pathsep + old`, and a trailing separator creates
     an EMPTY entry, which resolves to cwd even with `-P`. Fixed in the hook
     test fixture (clean `PYTHONPATH=src`). The implementation was correct;
     the installed hook command runs without PYTHONPATH at all.
   - `test_session_end_does_not_claim_a_file_changed_afterwards`: wrong
     expectation — the baseline predates the file, so detection reports it
     as `added`, not `modified`. Test bug, fixed.
   - v3 upgrade test: forgot the knowledge write creates a second event.
     Test bug, fixed.
2. The 500-record end-to-end snapshot test failed once: the project.md +
   constraints.md reservation measured 1,989 < 2,000 because the guarantee
   counted section headings. Implementation strengthened: reservations now
   cover item CONTENT only (headings are extra), so ≥2,000 characters of
   records/files are always shown when needed.
3. `test_installer.py` first run: 1 failure — the `cli` fixture shadowed the
   imported `cli` module (`AttributeError`). Fixed with an import alias.

All final runs are green; no implementation failure was hidden.

## Deviations and interpretations (every one, however small)

1. **Guard requires a project.** The spec table states the `--as-user` guard
   unconditionally, but D20 ("in a directory without AgentSync, hooks do
   nothing") is binding and global: the guard first finds the project root
   (cheap, no core import, no database) and does nothing without one.
2. **PostToolUse registers an unregistered session** quietly before tracking
   (the spec prescribes SessionStart-like handling only for
   UserPromptSubmit). Subagents share the parent's session id, so this only
   matters when hooks were installed mid-session.
3. **Detection-failure note** is injected even when nothing else is new
   (prompt), and joins the always-shown snapshot header (SessionStart), per
   "add one line saying that external changes could not be checked".
4. **notified on prompts** is set to the highest event id actually injected,
   not the current revision, so an event published concurrently is never
   marked shown without being shown. SessionStart sets notified = revision
   (the snapshot covers the whole current state, including the omitted-items
   pointer), per "set notified".
5. **Snapshot "unseen updates" are cursor-based (D7)**, not notified-based:
   D21 explicitly re-shows the snapshot after resume/clear/compact/fork.
   Prompt injection uses the floor `max(notified, cursor)`.
6. **Update ordering**: high priority first, then newest; normal and low
   share the second tier (the spec names only "high priority first, then
   newest").
7. **Reservations cover content, headings are extra**, and whole-line
   guarantees may exceed 2,000 by up to one line (≤300 chars) so the cut
   never shrinks them below 2,000.
8. **Omitted-item counting**: events beyond the 15 cap, every dropped
   record/event line, and each knowledge file with ANY dropped line (one
   item per file). The omission line names `agent-sync changes --since
   <cursor>` and `agent-sync knowledge list --all`.
9. **Automatic publication bypasses `validate_event`'s path normalization**
   for `changed_files` (exactly like detection does): names such as `c:d`
   are valid POSIX file names. Type, summary and verification are still
   validated; the event is inserted via `_insert_event_row` with NO claims.
10. **Summary wording is verbatim** `N files edited; no explanation was
    published`, including "1 files edited" (the spec fixes the string; no
    singular special case).
11. **`publish` keeps the positional FILE form** alongside the new flags.
    The spec says "instead of FILE", but existing tests (which may only be
    changed for schema breakage) use FILE/stdin; flags and FILE are mutually
    exclusive (exit 2 when combined, exit 2 when neither is given).
12. **`--file PATH`**: absolute paths must resolve inside the project
    (otherwise `ValidationError` naming `file`, exit 1); relative paths pass
    through and are normalized by `validate_event` (backslashes → `/`).
13. **install: a failed initial detection is a warning (exit 0)**, printed
    to stderr after the settings were written — the hooks ARE installed and
    the first session retries detection anyway. The import-check failure is
    a hard exit 1 with the `pip install` suggestion, before any write.
14. **uninstall keeps an emptied settings file as `{}`** (empty containers
    up to `hooks` are removed; deleting the file itself is not specified).
    A missing file is a no-op, exit 0.
15. **AgentSync entries are identified by `type == "command"` and
    `args == ["-P","-m","agent_sync","hook"]`**; a changed `command` (Python
    path) is replaced in place, preserving group position and foreign hooks.
    Repeat install performs no write at all when the merged document equals
    the existing one (bytes and mtime unchanged).
16. **The import check runs from `tempfile.gettempdir()`** ("another
    directory"), with only PYTHONPATH removed from the environment; a
    project-local `agent_sync` package cannot satisfy it (regression-tested).
17. **`ensure_session` keeps the stored agent label** by re-registering with
    it; the `model` column is refreshed. With subagents the model column can
    flip between parent/subagent values while the label (and thus D6 cursor
    inheritance) stays stable — exactly the specified identity rule.
18. **`edits.digest` NULL means a tracked deletion** (mirrors claims): a file
    removed between tool call and hook is tracked as a deletion claim.
    Unreadable (locked) files are not tracked; the failure is logged.
19. **`git check-ignore -q -- <rel>`**: exit 0 → ignored; exit 1, 128 (no
    repository) or git missing → trackable. Plain semantics (no `--no-index`),
    as the spec names `git check-ignore`.
20. **hooks.log truncation**: before appending, if the file would exceed
    1 MB, the tail ~500 KB is kept at a line boundary. Best-effort under
    concurrency (see limitations).
21. **SessionStart total-failure systemMessage**: "AgentSync could not
    synchronize this session; continuing without it."
22. **Invalid JSON / missing fields exit 0 with no output and no log entry
    when no project can be found** (there is nowhere to log; D20).
23. **Prompt injection budget** is 10,000 characters (hook fact) with 310
    reserved for its omission line; items use the same 300-char formatting.
24. **Test technique for the installer success path**: a session-scoped
    `python -m venv --without-pip` under the pytest tmp tree, in a directory
    WITH SPACES, plus a `.pth` file pointing at `src/`. No package is
    installed; the venv python is a real interpreter that imports
    `agent_sync` without PYTHONPATH from any directory, so the subprocess
    check, the CLI and the installed hook command all run for real. Nothing
    outside `tmp_path` was touched.
25. **The hook test fixture sets `PYTHONPATH` to exactly `src`** (no trailing
    separator) — see development failure 1; `conftest.py` was not modified.
26. **`handle()` catches `Exception` per event; `main()` has a last-resort
    catch and swallows stdout failures** — the hook always exits 0 (D20).
27. Wording of the Stop block reason and the unpublished-edits prompt line
    was chosen to match the spec's intent ("publish them or say why not").

## Limitations

- PostToolUse runs up to two git subprocesses (worktree mapping for the
  file's root, `check-ignore`) and hashes the edited file: 0.15 s measured
  in the 5,000-file project. Fine against the 10 s timeout.
- Any session's tracked digest for a path suppresses the external report
  (spec wording "content equal to a tracked digest"). An external revert to
  an older tracked digest is therefore not reported while that row exists;
  publication or automatic publication settles it.
- Stale publication runs only at SessionStart (and unregistered prompts).
  A stale session's edits wait until some session starts or its own
  SessionEnd fires; there is no background timer (none is specified).
- The Stop reminder is consumed only when a block is actually issued, and
  only once per session: after publishing, later new edits do not trigger a
  second block (per spec "once per session").
- hooks.log truncation is best-effort: two concurrent appenders can both
  pass the size check and overshoot 1 MB by one line each; the next append
  truncates. No locking is specified for the log.
- The snapshot reads all active records and all unseen events per
  SessionStart; formatting 500 records is sub-millisecond, but a project
  with tens of thousands of unseen events would pass a large list to the
  formatter (the 15-item cap is applied after sorting).
- Timings are from the authoring machine (Windows 11, Python 3.13.2, walk
  mode — no git in the timing project); git-mode projects scan via
  `ls-files` and are typically faster.
- The installer success-path tests depend on `python -m venv` (standard
  library) being available; the failure path is tested with the authoring
  Python, which has no installed package.
- `CLAUDE_ENV_FILE` appending is best-effort: a write failure is logged and
  the session continues (the export line is a convenience, not a contract).
- The guard is a substring check ("contains `--as-user`"), so it also asks
  for commands that merely mention the option (e.g. `echo --as-user`).
  D23: this guards against mistakes, not against a hostile agent.

## Open questions

1. Should stale publication also run on UserPromptSubmit for registered
   sessions? The spec lists it only under SessionStart; currently a long-lived
   session's stale edits are published when any session starts or at its own
   SessionEnd.
2. Should the snapshot's "unseen updates" respect `notified` as well as the
   cursor? Currently cursor-only (D7), so a compact re-shows events that
   were shown but not acknowledged — which seems to be D21's intent.
3. Should `uninstall` delete `settings.local.json` when it becomes `{}`?
   Currently the file is kept (deviation 14).
4. Automatic publication uses the plural summary verbatim for N=1
   ("1 files edited; ..."). If a singular form is wanted, the spec string
   needs an amendment.
5. Should an automatic-publication event also settle OTHER sessions' tracked
   edits of the same paths? Currently only the authoring session's rows are
   deleted (per spec), so another session's identical tracked digest keeps
   suppressing detection until that session publishes or ends.
