# TASK-052 handoff: deterministic task title and agent-sync progress CLI

Status: complete. Both issues implemented and tested inside the allowed
files only. No commit made (per task). No further delegation. `live.py`,
`hub.py`, `hub_web.py`, `src/agent_sync/data/web/*`, `models.py` and `db.py`
were not touched.

Date: 2026-12-09.

## What was built

### Issue 1 — deterministic task title (`delegate.py`, `completion.py`)

- `delegate.extract_task_title(task_path: Path) -> str | None`:
  - Reads the file as `utf-8-sig` (D12, PowerShell BOM-safe) and scans only
    lines outside ``` / ~~~ fences (reuses `_unfenced_lines`, the same
    fence rule as the handoff/mode declarations).
  - Preference order: first top-level `Title:` line (column 0, non-blank
    value) → first `# ...` H1 heading (single `#` + whitespace; `##` and
    `#foo` do not match) → `task_path.stem`.
  - An H1 with a leading `TASK-XXX ` / `SEARCH-XXX ` / `AUDIT-XXX ` /
    `PLAN-XXX ` / `FIX-XXX ` prefix drops the prefix only when a title
    follows it; a bare `# TASK-052` keeps its whole text.
  - The candidate is cleaned with the existing `clean_source` (control
    chars → spaces, bidi-format chars removed, whitespace collapsed, one
    line, ≤ 80 chars = `SOURCE_LIMIT`). A blank result returns None.
  - Provider key refusal (D24): both the raw candidate and the cleaned
    title are checked against `_provider_key_values(load_providers())`;
    a match returns None (refused, nothing printed or recorded). A broken
    provider config degrades to an empty key list — the launch itself
    fails closed on a broken config elsewhere.
  - Never raises: an unreadable or non-UTF-8 file degrades to the stem.
- `completion.publish_started` gained an optional trailing `title`
  parameter; when non-empty it appends `title:<text>` as the **last**
  reference, so the existing reference order (task, `delegation:`,
  `source:`, `claude-session:`) is unchanged for every current consumer.
  The contract is that the caller supplies an already-cleaned title
  (`extract_task_title`); `completion` cannot import `delegate` (circular).
- `delegate._publish_started` (the task card's `_publish_start_event`)
  computes the title in its own try/except: an extraction failure drops
  only the title, never the `task_started` event, and the existing
  one-warning best-effort behavior is unchanged.
- `FINISH_TOOLS` now also pre-approves
  `Bash(agent-sync progress *),PowerShell(agent-sync progress *)`
  alongside the finish rules, so unattended/strict sessions can report
  milestones without prompting. Module and `run_here` docstrings updated
  to say finish/progress.

### Issue 2 — self-reported milestones (`completion.py`, `cli.py`)

- `completion.PROGRESS_PHASES = ("exploring", "implementing", "testing",
  "reporting", "blocked")`, `PROGRESS_LIMIT = 500`.
- `completion.progress(sync, message, session_id=None, *, phase=None)`:
  - Requires `AGENT_SYNC_DELEGATION` and `AGENT_SYNC_TASK` (same
    `DelegationError` rule as `finish`).
  - Validates `message` (non-blank string, ≤ 500 chars) and optional
    `phase` (member of `PROGRESS_PHASES`); the delegation ID goes through
    `check_id`.
  - Publishes one **low-priority `message_sent`** event with
    `summary=message` and references
    `[task, delegation:<id>, kind:progress]` (+ `phase:<name>` when given).
    It is never `task_completed`, so `wait`, `report_event` and
    `find_report` ignore it (verified by test).
- CLI: `agent-sync progress MESSAGE [--phase ...] [--session ID]
  [--project DIR] [--json]`, dispatched via `_dispatch_progress` before
  the generic open so `--project` selects the root
  (`AgentSync.open(Path(project))`, else cwd discovery like `finish`).
  `--phase` choices come from `completion.PROGRESS_PHASES` (single source
  of truth; invalid phase is an argparse usage error, exit 2). Session
  falls back to `AGENT_SYNC_SESSION`. Human output:
  `progress recorded as event N`; `--json` prints the event document.
- `GUIDE` documents the command (example line, phase list, and the
  "never ends the task / never wakes wait" rule); the strict-mode sentence
  now says `agent-sync finish/progress`.

## Changed files

- `src/agent_sync/delegate.py` — `extract_task_title` + regexes,
  `FINISH_TOOLS`, `_publish_started` title wiring, docstrings.
- `src/agent_sync/completion.py` — `PROGRESS_PHASES`, `PROGRESS_LIMIT`,
  `progress()`, `publish_started(title=...)`.
- `src/agent_sync/cli.py` — `progress` parser, `_dispatch_progress`, GUIDE.
- `tests/test_delegate.py` — updated the TASK-042 start-event spy and
  reference-count assertion for the new `title:` reference (the fixture
  task is `# task`, so `title:task` is now reference 5); added
  `TestExtractTaskTitle` (19 tests), `TestProgressPreApproval`, and two
  `run_here` propagation tests (declared title recorded; extraction
  failure drops only the title).
- `tests/test_completion.py` — 13 new tests: progress event shape, every
  phase, wait/report unaffected, delegation env required, message and
  phase validation, 500-char boundary, invalid ID, session author,
  `publish_started` title reference and empty-title omission.
- `tests/test_cli.py` — `TestProgressCommand` (11 tests): JSON/human
  output, Unicode, missing delegation (explicitly blanked env so an
  outer delegated environment cannot leak in), blank/overlong message,
  invalid phase (exit 2), wait stays waiting, `--project` from an
  unrelated cwd, `--session`, guide documentation.

## Tests (actual results)

- Required: `python -m pytest -n 0 tests/test_delegate.py
  tests/test_completion.py tests/test_cli.py`
  → **507 passed, 7 skipped, 0 failed** (145.8 s). The skips are the
  pre-existing platform-conditional ones.
- Full suite (regression check, default `-n auto`, 8 workers):
  - Run 1: 1769 passed, 17 skipped, 3 failed —
    `test_cli.py::TestProgressCommand::test_progress_project_flag` plus
    the timing benchmarks `test_hooks.py::test_hook_timings_with_5000_files`
    and `test_knowledge_graph.py::TestBenchmark::test_10k_records_build_under_100ms`.
  - Run 2: **1782 passed, 18 skipped, 3 failed** — only timing benchmarks
    (`test_installer.py::TestStartupSetup::test_cache_hit_is_fast_and_inert`,
    the same hooks timing test, the same knowledge-graph benchmark).
    `test_progress_project_flag` passed.
  - The three timing assertions pass serially except the knowledge-graph
    build benchmark, which fails even with `-n 0` on this machine
    (best of 3 ≈ 211 ms vs the 100 ms bound). All three are outside the
    allowed files, are load/machine-performance sensitive, and are
    untouched by this change (no code path of theirs was modified);
    prior handoffs (TASK-049/050) document the same environmental
    benchmark failures. Per the stop condition they are recorded here,
    not edited.
  - The one-off `test_progress_project_flag` failure in run 1 was not
    reproducible: it passed in the required serial run, in an isolated
    parallel run of `TestProgressCommand`, and in full-suite run 2.
    Treated as a parallel-load flake (subprocess-heavy test); no code
    change was made for it. Flagged below as unresolved.
- Dogfooded: `agent-sync progress "..." --phase testing` ran successfully
  from this delegated session (event 127), and the implementation unit
  was published (event 126).

## Acceptance criteria check

1. **Pass.** `extract_task_title` extracts `Title:` or the first H1
   (BOM-safe, fence-aware, prefix-stripping, stem fallback), cleans to a
   single line ≤ 80 chars with `clean_source`, and refuses provider key
   values (raw and cleaned). `_publish_started` attaches `title:<text>`
   to `task_started.references` (tested end to end through `run_here`).
2. **Pass.** `FINISH_TOOLS` contains `Bash(agent-sync progress *)` and
   `PowerShell(agent-sync progress *)` alongside both finish rules
   (asserted by test; existing argv tests compare against the constant).
3. **Pass.** `completion.progress` and `agent-sync progress` validate the
   delegated env, message and optional phase, publish a low-priority
   `message_sent` with `delegation:<id>` and `kind:progress` (+ `phase:`),
   and `wait()`/`report_event()` do not match it (tested).
4. **Pass.** All tests in the three required files pass (507 passed,
   7 pre-existing skips, 0 failed).

## Limitations

- The title is extracted once at launch; a task file edited afterwards
  does not update the recorded title (by design — deterministic snapshot).
- Key refusal in `extract_task_title` returns None (no title reference)
  rather than a redacted placeholder; the launch is never blocked by it.
- `completion.publish_started` trusts its caller to supply a cleaned
  title (documented); sanitization lives in `delegate` because
  `completion` cannot import it without a cycle. Direct callers passing
  an uncleaned string would record it as-is.
- Hub/live display of the new `title:` reference and `kind:progress`
  events is TASK-053's scope; nothing here renders them.
- `extract_task_title` calls `load_providers()` (local file/registry
  reads, no network) once per tracked launch for the key check; a broken
  config degrades to no key check there, while `prepare` still fails
  closed on it before launch.

## Unresolved issues

- `test_progress_project_flag` failed once under full-suite parallel
  load and passed on every rerun (serial, isolated parallel, full suite).
  Cause not captured; suspected load-related subprocess flake. Worth
  watching if it recurs.
- The knowledge-graph 100 ms build benchmark fails on this machine even
  serially (~211 ms best of 3); pre-existing and environmental, outside
  this task's allowed files.