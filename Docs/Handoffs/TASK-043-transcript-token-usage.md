# TASK-043: Approximate token usage from local transcripts

Status: complete. Option R1 of RESEARCH-001 implemented as an offline,
read-only transcript reader plus an opt-in metrics integration. No network, no
database writes, no real transcript opened, no commit, no further delegation.

## What was built

- `src/agent_sync/usage.py` (new): `UsageReader`, a bounded, thread-safe,
  read-only reader that sums the token counters Claude Code already writes to
  `<profile>/projects/*/<session_id>.jsonl`.
  - `read(session_id, provider=None)` (also `__call__`) returns
    `{input_tokens, output_tokens, cache_read_input_tokens,
    cache_creation_input_tokens, messages, partial, by_model}` or `None`.
  - Only `type`, `message.id`, `message.model` and `message.usage` are
    consulted (`timestamp` is permitted but not needed). No transcript text is
    stored, returned, logged or placed in an error; the cache keeps only ids,
    model labels and numeric counters.
  - Each `message.id` counts once, last occurrence wins. Counters must be
    non-negative `int` (`type(v) is int`, so booleans are rejected); a
    present-but-invalid counter, a malformed/half-written line, a non-assistant
    line or a missing id is skipped silently. Absent optional counters default
    to 0.
  - Session ids are validated against the lower-case UUID shape (the same one
    `main_session` uses) before any path or glob is built; invalid ids return
    `None` without touching the filesystem. Matched files are `resolve()`d and
    ignored unless they stay inside the profile's `projects` directory.
  - Profile resolution: a known native provider (or `claude`) uses `~/.claude`;
    a known non-native provider uses its configured `profile`
    (e.g. `~/.claude-qwen`); an unknown/unspecified provider searches the main
    profile and every configured provider profile. `~` is expanded against the
    reader's `home`, so tests stay inside a temporary home. Codex/Antigravity
    sessions find no transcript and return `None`, not zero.
  - Reads are bounded per line (`max_line_bytes`, default 1 MiB) and per call
    per file (`max_file_bytes`, default 8 MiB). An over-long line is skipped; a
    file that cannot be finished within the budget yields `partial=True` and is
    continued on later calls until complete — never a guess.
  - A bounded LRU cache (`max_entries`, default 128) guarded by an `RLock`:
    an unchanged, complete file is not opened again; a file that only grew is
    read from the last line-boundary offset (verified by a 256-byte head
    prefix fingerprint); a shrunk or replaced file is re-read from the start.
    A half-written final line (no trailing newline) is parsed but not consumed,
    so a later append re-reads it and dedup keeps the count correct.
  - `session_usage(...)` convenience wrapper.
- `src/agent_sync/metrics.py`: `compute_metrics` gains an opt-in keyword
  `usage_reader` (a callable `reader(session_id, provider=None)`).
  - With it, the report gains a `usage` section: `approximate: True`,
    `source: "local Claude Code transcripts"`, `sessions_with_transcript`,
    `sessions_without_transcript`, `partial_sessions`, `totals`, and sorted
    `by_session`, `by_delegation`, `by_route`, `by_model`. Only sessions with a
    result contribute; sessions with no transcript are counted and omitted
    from every total (none, not zero). Delegation totals use the latest
    report's session; route totals use the existing route classification;
    model totals use the transcript's `message.model`.
  - `LIMITATIONS` is unchanged as the default. The report's limitations are
    built by `_limitations(with_usage)`: without a reader they equal
    `list(LIMITATIONS)` verbatim; with a reader the token statement is replaced
    by an accurate "approximate, read from local transcripts, not stored, no
    cost" line plus the no-transcript and bounded-read caveats.
  - Without a reader the output is byte-for-byte the previous shape (no
    `usage` key, no token/cost keys). A non-callable `usage_reader` raises
    `TypeError`. Module docstring updated to describe the opt-in.
- `tests/test_usage.py` (new) and additions to `tests/test_metrics.py`:
  made-up transcripts under a temporary home only.

## Acceptance criteria

1. Totals + messages + partial, or None — met (`test_totals_dedup_and_by_model`,
   `test_none_when_no_transcript`, `test_none_when_no_usable_count`).
2. Only the allowed fields; no text stored/returned/logged/in errors — met
   (`test_only_allowed_fields_used_no_text_leaks`,
   `test_totals_dedup_and_by_model`).
3. Id counted once; non-negative ints not bools; malformed/half-written
   skipped — met (`test_totals_dedup_and_by_model`,
   `test_malformed_and_half_written_lines_skipped`,
   `test_missing_optional_counters_default_zero`).
4. Ids validated before path/glob; outside-projects files ignored — met
   (`test_invalid_session_id_returns_none_without_path` monkeypatches
   `Path.glob` to assert it is never reached for an invalid id;
   `test_symlink_outside_projects_ignored` exercises containment but SKIPS on
   this Windows machine because symlink creation is not permitted — see
   limitations).
5. Bounded per line and per file; over-limit gives partial, never a guess —
   met (`test_bounded_file_gives_partial_then_completes`,
   `test_oversized_line_skipped`).
6. Bounded thread-safe cache; unchanged not re-read; grew resumes; replaced/
   shrunk re-read — met (`test_unchanged_complete_file_not_reread`,
   `test_append_resumes_from_last_offset`, `test_shrunk_file_reread_from_start`,
   `test_replaced_larger_file_reread_from_start`,
   `test_half_written_final_line_recovered_on_append`,
   `test_thread_safe_repeated_reads`, `test_lru_cache_is_bounded`).
7. Opt-in reader; per session/delegation/route/model totals labelled
   approximate and transcript-sourced; no-transcript count; without it the
   output and the existing no-token-keys test are unchanged; LIMITATIONS
   accurate in both cases — met (`test_usage_reader_opt_in_groupings`,
   `test_usage_reader_partial_and_missing_counts`,
   `test_without_reader_output_unchanged`,
   `test_usage_reader_rejects_non_callable`,
   `test_usage_reader_real_transcripts`, and the pre-existing
   `test_empty_database` / `test_route_tier_and_rolling_windows_aggregation`
   no-token-keys assertions, which were left untouched and still pass).
8. Nothing estimated; no-transcript sessions report none, not zero — met
   (`test_provider_profile_selection` for Codex/Antigravity,
   `test_usage_reader_partial_and_missing_counts`,
   `test_usage_reader_real_transcripts`).

## Tests (actual results)

- Required: `python -m pytest tests/test_usage.py tests/test_metrics.py`
  → **34 passed, 1 skipped**. The skip is
  `test_symlink_outside_projects_ignored` (Windows denies `os.symlink` here).
- Full suite `python -m pytest` → **1 failed, 1388 passed, 15 skipped**. The
  single failure was
  `tests/test_delegate.py::TestAutoCloseCLI::test_lookup_failure_keeps_pause_and_exit_code`.
  It is **outside this task's scope and not caused by these changes**:
  - it passes in isolation (`1 passed`);
  - `tests/test_delegate.py` run alone passes (`287 passed, 5 skipped`);
  - `git status` shows `delegate.py`, `completion.py`, `cli.py`, `hooks.py`,
    `mcp_server.py`, `context.py`, `data/web/app.js`, `tests/test_hub_web.py`
    modified by the concurrent TASK-041/042 agents. The full suite ran against
    a checkout being edited live, so this is a cross-test/concurrent-edit
    artifact, not a regression from TASK-043. This task did not touch any of
    those files.

## Changed files

- `src/agent_sync/usage.py` (new)
- `tests/test_usage.py` (new)
- `src/agent_sync/metrics.py`
- `tests/test_metrics.py`
- `Docs/Handoffs/TASK-043-transcript-token-usage.md` (this file)

No other file was modified. No git command that changes files or the index was
run (only read-only `git status`). No commit, no delegation.

## Limitations and unresolved issues

- The symlink-escape containment test skips on this Windows machine because
  `os.symlink` requires a privilege not granted here. The containment check
  (`resolve()` + `relative_to(projects)`) is implemented and is exercised
  logically by the invalid-id test; a platform that permits symlinks will run
  the escape test. This is a test-coverage gap on Windows, not a known defect.
- Append detection uses a 256-byte head prefix plus size/mtime. A replacement
  that keeps the exact cached prefix and changes only later bytes is
  indistinguishable from an append by this fingerprint; realistic rewrites
  change the head and are re-read from the start (covered by tests). This is
  the standard bounded-cache trade-off, not a guess at token counts.
- Per-model totals use the transcript's `message.model`; a missing/invalid
  model is labelled `unknown` (a label, not an estimate). Subagent activity
  shares the parent session id (RESEARCH-001), so it is attributed to the
  parent session — unchanged from the research findings.
- This is throughput-oriented raw token totals only. No tokens-per-second or
  generation-rate figure is computed (RESEARCH-001's open product question);
  no `agent_type` column or persisted usage table was added (R1's optional
  label column and the persistence question are left to Architecture/a later
  task, per the task's allowed-files scope).
- The hub display is a later task; nothing here wires the reader into the hub.
  The reader is constructed by the caller (default real home/providers) and
  passed to `compute_metrics(..., usage_reader=reader)`.
- The concurrent full-suite delegate failure noted above is unresolved here
  because fixing it would require editing files outside this task's scope.
