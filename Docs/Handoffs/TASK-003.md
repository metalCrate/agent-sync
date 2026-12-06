# TASK-003 — Detect unpublished changes (M2b) handoff

Model: qwen4-max

## Status

Done. Migration 2, claims, `AgentSync.detect_changes()`, scan configuration
and `agent-sync detect [--json]` are implemented per the task specification.
The full test suite passes on Windows (the authoring platform). No git
commits were made (prohibited by the task).

## Files changed

- `src/agent_sync/detection.py` — new. Baselines (zlib-compressed snapshot
  blobs), claim filtering, scan-config loading, the single
  `external_change_detected` event, and the version-guarded write
  transaction with at most 3 attempts.
- `src/agent_sync/db.py` — `SCHEMA_VERSION = 2`; added `_M2` (tables
  `baselines` and `claims`, `claims.event_id` references `events`).
  Migration 1 is byte-for-byte unchanged.
- `src/agent_sync/models.py` — added `DETECTION_STATUSES` and
  `DetectionResult` (`.status`, `.event`, `.changes`, `.unreadable`,
  `to_json()`); imports `ChangeSet` from the scanner (no cycle: the scanner
  imports nothing from the package).
- `src/agent_sync/core.py` — extracted `_insert_event_row()` (shared by
  `publish_event` and detection); `publish_event` now computes claim digests
  before its transaction and upserts them in the same transaction as a newly
  created agent/user event; added `AgentSync.detect_changes()`.
- `src/agent_sync/scanner.py` — only the permitted addition: public
  `file_state(root, rel, config) -> FileState | None` (None for missing,
  `OSError` for unreadable). The hashing code was extracted into a private
  `_hash_state()` shared by `_capture_file` and `file_state`;
  `_capture_file`'s behavior is unchanged (all pre-existing scanner tests,
  including the untouchable `tests/test_scanner_review.py`, pass unmodified).
- `src/agent_sync/cli.py` — `detect` subcommand with `--json`; `ScanError`
  is caught in `main()` and exits 1 (one-line error, no traceback).
  `status` and `sync` still never scan (regression-tested).
- `tests/test_detection.py` — new. 41 tests covering acceptance criteria
  1–11 with real files, real git repositories (including a real linked
  worktree and a real branch switch), real SQLite files, real subprocesses,
  and a real Windows byte-range file lock.
- `Docs/Handoffs/TASK-003.md` — this file.

No existing test file needed modification: `tests/test_db.py` references
`db.SCHEMA_VERSION` dynamically, so its migration/atomicity tests exercise
version 2 unchanged. No prohibited file was touched (`Architecture.md`,
migration 1, `test_scanner_review.py`, `pyproject.toml`). No hooks, knowledge
records, background processes or runtime dependencies were added.

## Test command and real output

```
python -m pytest -q
```

Output summary (Windows, real run):

```
226 passed, 4 skipped in 20.12s
```

Before the change the same command gave `185 passed, 4 skipped in 14.94s`;
the 4 skips are the pre-existing privilege/platform skips (symlinks on
Windows, tab-in-filename on POSIX). New tests alone:

```
python -m pytest tests/test_detection.py -q
41 passed in 5.06s
```

Acceptance coverage: (1) `TestBasics` incl. git mode; (2)
`test_published_edit_no_event_then_edit_again_does`,
`test_claimed_deletion_yields_no_event`; (3)
`test_mix_of_claimed_and_unclaimed`; (4)
`test_four_processes_detecting_same_edit_produce_one_event` (4 OS processes)
plus forced-retry and retry-exhaustion tests; (5)
`test_two_worktrees_keep_separate_baselines_and_claims`; (6) `TestGitHead`
(branch switch with real HEAD values in `details`, empty commit gives no
event but rewrites the baseline); (7)
`test_edit_while_locked_reported_after_unlock` (real `msvcrt.locking` lock
on Windows); (8) 250-file truncation, exclude/max_hash_bytes config, config
change rebaseline, 9 invalid-config cases + CLI exit 1; (9)
`test_failure_between_event_and_baseline_leaves_neither` (failure injected
between the event INSERT and the baseline write; event, baseline and claim
deletion all roll back); (10)
`test_v1_database_with_events_upgrades_without_loss`; (11)
`test_unchanged_second_run_opens_no_file_for_hashing` (any `open` in the
scanner during the second run fails the test; the blob is byte-identical,
only `scanned_at_ns` and `version` move).

## Deviations from the task text (all small, listed in full)

1. `detection.py` validates configured exclude patterns with the scanner's
   private `_compile_exclude`. Scanner modifications were restricted to
   `file_state`, so no public validator could be added; duplicating the
   pattern grammar was the alternative.
2. Claims are re-read inside the step-4 write transaction (after the version
   check), not only before it. The spec requires only the version guard;
   re-reading additionally honors a publish that lands between the scan and
   the commit. Strengthening, no specified behavior changed.
3. Retry exhaustion raises `AgentSyncError` (exit 1). `errors.py` is not in
   the allowed-modification list, so no dedicated exception type was added.
4. `claims.path` is stored normcased (on Windows: lowercased with `\`). The
   spec says paths are *compared* through `normcase`; storing the normcased
   key makes the primary key itself case-insensitive. Event `changed_files`
   keep the D11 `/` form.
5. The blob-rewrite comparison also covers `mode`/`config_key`, so the
   `IncompatibleSnapshots` path always replaces the blob ("replace it").
6. `details` is a JSON-encoded **string** (`validate_event` requires a
   string): counts `added`/`modified`/`deleted`/`omitted`, plus
   `old_head`/`new_head` and `old_branch`/`new_branch` only when they changed.
7. `changed_files` order in the external event: added + modified + deleted
   (each sorted), truncated to 200; `omitted` counts the rest. The spec does
   not fix an order.
8. `file_state`'s `config` parameter defaults to `ScanConfig()`, and it
   returns None for non-regular files (directories, links) exactly like the
   scan does; the spec only named the missing-file case.
9. A claiming `publish_event` (session or explicit user, with
   `changed_files`) now reads the scan config and hashes those files before
   its transaction. Consequence: an invalid `scan` config also fails such a
   publish with the same field-naming `ValidationError`. Idempotent retries
   still store nothing.
10. `_insert_event_row` lives in `core.py`; `detection.py` imports it lazily
    inside the transaction because `core` imports `detection` at module top
    (avoids a circular import).
11. A corrupt/unreadable baseline blob raises `AgentSyncError` ("corrupt
    baseline snapshot") instead of a raw `zlib`/`KeyError` traceback.
    Defensive; not specified.
12. CLI human output for `detect`: `status: <status>`, then the event line
    (existing format) when one was created, then `unreadable: N path(s)`
    when non-empty.

## Limitations

- The locked-file test uses a real `msvcrt` byte-range lock on Windows; on
  POSIX the same test patches `scanner.open` (advisory POSIX locks do not
  block reads). The D14 carry-over logic itself is platform-independent.
- Files above `max_hash_bytes` get `stat:<size>:<mtime_ns>` digests, in
  claims as well as baselines; the scanner's inherent same-size/same-mtime
  shortcut therefore applies to claim matching too.
- Claims for paths that never appear in a diff persist (the spec deletes
  only processed paths). They are harmless unless a later external edit
  happens to reproduce the claimed digest exactly.
- Under sustained contention (3 consecutive version conflicts) detection
  raises a domain error instead of blocking longer; the CLI exits 1.
- The 2 s racy-mtime guard is inherited from the scanner unchanged; a quiet
  period shorter than that rehashes recently touched files (correct, just
  slower).

## Open questions

- Should a `rebaselined` run (scan config or mode changed) also drop claims
  computed under the old config? Currently they are kept, per the spec's
  "delete claims for processed paths" wording only. A config change forces
  a rebaseline with no event, so stale claims cannot cause a false event by
  themselves.
- A HEAD/branch-only change reports status `unchanged` (no file changes)
  while still rewriting the baseline; the four specified statuses have no
  dedicated value for that case.
- `Docs/Tasks/TASK-003-change-detection.md` is untracked in git; left as
  found, since commits are prohibited for this task.
