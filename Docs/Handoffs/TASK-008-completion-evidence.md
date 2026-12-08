# TASK-008 handoff: backward-compatible structured completion evidence

Task: `Docs/Tasks/TASK-008-completion-evidence.md`
Date: 2026-12-07
Status: **Complete.** Focused and full pytest run on Windows (Python 3.13.9);
no database, schema or event-type changes; no review or context code touched;
no network or provider calls; nothing outside the allowed files edited.

## Files changed

- `src/agent_sync/completion.py`: handoff declaration parsing
  (`_declared_handoff`), canonical handoff resolution (`_resolve_handoff`),
  extended `finish`; module docstring.
- `src/agent_sync/cli.py` (finish-specific parts only): `finish` flags
  `--handoff`, `--file` (repeatable), `--verification-file`; dispatch passes
  them through the existing `_project_relative` and `_read_event_json`
  helpers; two finish examples/paragraph lines in `GUIDE_TEXT`.
- `src/agent_sync/hub.py`: `_handoff_reference` helper; task extraction in
  `_delegations` skips `handoff:` references; `render_text` shows a
  `handoff: <path>` line under a report. **JSON document shape unchanged.**
- `tests/test_completion.py`: 22 new test functions (25 cases with
  parametrization) for legacy, declaration, override, escape and evidence.
- `tests/test_hub.py`: 3 new tests for handoff text, JSON contract and
  terminal safety.
- `Docs/Handoffs/TASK-008-completion-evidence.md`: this file.

`Docs/Tasks/TASK-008-completion-evidence.md` shows as untracked in git; it
was placed by the delegator and was not edited.

## Public interface

CLI (all optional, delegated sessions only, as before):

```
agent-sync finish SUMMARY [--handoff PATH] [--file PATH ...]
                          [--verification-file FILE] [--json] [--session ID]
```

- `--handoff PATH`: handoff file inside the project; overrides the task's
  `Expected handoff:` declaration.
- `--file PATH`: repeatable changed file; same path rules as `publish --file`
  (project-relative, or absolute inside the project; existence not required,
  so deleted files can be claimed).
- `--verification-file FILE`: JSON file (or `-` for stdin) with a verification
  object in the existing model (`status` required; `tests_passed`,
  `tests_failed`, `tests_not_run` optional). Decoded `utf-8-sig` (D12), so
  PowerShell 5.1 BOMs work. Validation is the existing `validate_event` one.

Python API, backward compatible (new parameters are keyword-only):

```python
completion.finish(sync, summary, session_id, *,
                  handoff=None, files=None, verification=None) -> Event
```

`files` takes project-relative paths exactly as the CLI supplies them after
`_project_relative`; `verification` takes the raw JSON object. Existing
three-argument callers are unchanged.

## Concrete behavior

- **Declaration.** The task file named by `AGENT_SYNC_TASK` is read
  (`utf-8-sig`) and the first line matching
  `^Expected handoff:[ \t]*(.+?)[ \t]*$` wins. The column-0 anchor means prose
  mentions, indented lines, list items, quotes and bold markup do not count.
  CRLF and BOM are tolerated. An explicit `--handoff` skips reading the task
  file entirely.
- **Handoff validation.** A declared or supplied handoff must resolve
  (symlinks/junctions followed) to an existing regular file inside the
  project, and is probed readable (open + read 1 byte). The stored reference
  is the canonical resolved project-relative POSIX path (D11): absolute
  paths inside the project, `./` prefixes and inner `..` all normalize;
  `../escape`, absolute outside paths, symlinks/junctions pointing outside,
  directories and missing files are `ValidationError` (exit 1) and publish
  nothing. Relative paths that exist only below the cwd are taken from there,
  like `publish --file`.
- **Event shape.** With a handoff, references are
  `[<task path>, handoff:<relative path>, delegation:<id>]`; without one, the
  legacy `[<task path>, delegation:<id>]` is byte-for-byte unchanged.
  `changed_files` and `verification` are the existing event fields, populated
  only when the flags are given; tool results stay self-reported (D25).
- **Task file errors.** Missing task file → no declaration → legacy event
  (preserves the pre-existing behavior and its test). Existing but unreadable
  (locked/permissions) or non-UTF-8 task file → `ValidationError`, so a
  declaration is never silently skipped. A task path outside the project is
  not read (delegate only sets project-relative paths).
- **Hub.** JSON keeps every existing key and value; the handoff travels inside
  `report.references` as before. Text view adds one line per reported
  delegation, between task and verification: `      handoff: <path>`
  (terminal-safe via `_line`, 300-char limit). Task extraction now skips
  `handoff:` references, so a handoff is never mistaken for the task path
  (a report with only `handoff:` + `delegation:` shows `task: ?`).
- `wait`, `delegate`, MCP, hooks, review and context code are untouched.

## Tests and actual results

Focused (Windows, Python 3.13.9):

```
python -m pytest tests/test_completion.py tests/test_hub.py -q
82 passed, 2 skipped in 42.57s
```

Full suite:

```
python -m pytest -q
881 passed, 12 skipped in 478.70s (0:07:58)
```

Baseline at HEAD: 855 passed, 10 skipped (derived, not re-run: 28 new cases
were added, 26 of which pass here and 2 are platform skips; every pre-existing
test passes unmodified).

New coverage: legacy with and without a task file; declaration attach;
override (including a missing declared handoff); relative/absolute/symlink/
junction escape; missing handoff; directory handoff; unreadable handoff
(POSIX); canonical path forms; complete evidence (files + verification +
handoff); evidence without a declaration; canonical-line parsing (prose,
indent, list, quote, bold ignored; first line wins; CRLF + BOM); unreadable
and non-UTF-8 task files; CLI end-to-end with BOM verification JSON, override,
escape/missing exits 1 with nothing published, and four invalid verification
inputs; hub handoff text, unchanged JSON key set, handoff-only report, legacy
report without a handoff line, and control-character safety.

The 2 focused skips on this machine: `test_unreadable_handoff_rejected`
(POSIX permissions only) and `test_symlinked_handoff_outside_rejected`
(Windows symlink privilege absent). The Windows reparse-point escape is
covered instead by `test_junction_handoff_outside_rejected` (`mklink /J`,
no privilege needed), which passed. POSIX behavior rests on the shared
pathlib code and the guarded tests; nothing was run on POSIX.

## Limitations and integration notes

- The declaration parser is line-anchored, not Markdown-aware: a canonical
  line inside a fenced code block at column 0 would be read as a declaration.
  Task authors should keep the declaration as plain top-level text (as this
  task does). First match wins if a task repeats the line.
- Readability is a point-in-time probe at `finish`; a handoff locked or
  deleted afterwards is not detected. A report remains a claim, not proof
  (D25) — the hub still labels verification self-reported.
- `--file` claims do not require the file to exist (publish convention);
  normalization and `..`/absolute rejection are the existing model's.
- Hub JSON consumers should read the handoff from `report.references`
  (`handoff:` prefix); no new JSON key was added, per the compatibility
  requirement. `wait --json` already returns the full event with evidence.
- An unreadable task file fails `finish` with exit 1; retry after the lock
  clears. This is deliberate: silently dropping a declared handoff would
  defeat the evidence requirement.
- README and Architecture were not updated (outside the allowed files); the
  CLI guide (`agent-sync guide`) documents the new flags.
- This report itself was produced by the new declaration path: the task
  declares `Expected handoff: Docs/Handoffs/TASK-008-completion-evidence.md`
  and `agent-sync finish` attached it without an explicit flag.