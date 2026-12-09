# TASK-051 handoff: the three known bugs fixed

Status: complete. All three `Docs/Roadmap.md` known bugs are fixed and tested.
No commit made (per task). No further delegation. `cli.py`, `db.py`,
`models.py`, `knowledge.py`, `core.py`, `delegate.py` and
`Docs/Architecture.md` were not touched.

Date: 2026-12-09.

## What was built

### Bug 1 — `agent-sync start --model <route>` (`main_session.py`)

`start()` now resolves `--model` the way `delegate` does:

- A **route ID** (`flash-t1`, `qwen-t2`, ...) is resolved through
  `delegate._resolve_route` and `delegate._require_route_available`. The
  session launches the route's actual `model` (not the route ID), on the
  route's provider, with the route's default `effort` unless `--effort` is
  given explicitly. Unavailable routes and routes with an unimplemented
  runner (`codex`, `agy`) are rejected with delegate's own clear
  `DelegationError` before anything launches.
- A **raw unambiguous model name** (`qwen4-max`, `glm-5.4`, `opus`, ...) is
  kept verbatim and gains no default effort, preserving the previous
  behaviour and every existing saved session record.
- Saved records written by the buggy build (a route ID stored as `model`)
  are canonicalized on resume (`_actual_model`): `find_last` maps the stored
  route to its provider so the conversation is found, and the resumed launch
  passes the actual model name. `_valid`/`load`/`remember` are unchanged, so
  existing store files keep loading.

### Bug 2 — worktree-shared `setup_cache.json` (`installer.py`)

The cache is now format 2 and keyed per project:

```json
{"format": 2,
 "projects": {"<normcased resolved root>": {"version": ..., "python": ..., "files": {...}}}}
```

- `_setup_cache_key(root)` = `os.path.normcase(str(Path(root).resolve()))`,
  so Windows case-insensitive paths cannot create duplicate entries.
  `_setup_cache_hit(cache_path, key, tracked)` checks only this project's
  entry; `_write_setup_cache` reads the existing document and merges this
  project's entry, preserving the other worktrees' entries.
- A legacy un-keyed format-1 file, a malformed file or a missing file is a
  cache miss (never a crash) and is upgraded to format 2 on the next write.
- A short `setup_cache.lock` beside the cache serializes read-modify-write
  merges between two worktrees starting at once (best effort: after a 5 s
  busy wait it still merges, so the worst case is one recomputed startup).
- `_setup_cache_path`, the opt-out file location and `ensure_startup_setup`'s
  return contract are unchanged.

### Bug 3 — blocked reports (`completion.py`, `hub.py`, `metrics.py`)

- `completion.finish(..., blocked=False)` gained the keyword-only
  `blocked` flag. When true it appends the self-reported
  `"outcome:blocked"` reference; the event type stays `task_completed`, so
  `completion.wait()` still returns `("finished", event)`.
- `models.VERIFICATION_STATUSES` has no blocked status (stop condition), so
  `models.py` was not edited and no invalid status is written.
  `completion.report_outcome(references)` derives the outcome from the
  reference: `"blocked"` or `"completed"`. A blocked report without explicit
  evidence carries no verification object (nothing is fabricated); an
  explicit `verification` object is preserved unchanged.
- `hub._delegation_rows` now adds `"outcome"` (`"blocked"` / `"completed"` /
  `None` before a report) to every delegation row, terminal text renders a
  blocked outcome line, and `_backfill_reports` carries the outcome as well.
  Task-path detection ignores `outcome:` references so the marker is never
  mistaken for the task path.
- `metrics.OUTCOMES` gained `"blocked"`, and a delegation whose latest
  report carries the marker is counted under `delegations.outcomes["blocked"]`
  and `items[i]["outcome"] == "blocked"` instead of `"reported"`. The latest
  report decides: a later normal report supersedes an earlier blocked one.

## Changed files (only the allowed set)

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

New tests: route resolution/default effort/explicit-effort/raw-model/legacy
record/unavailable/unimplemented-runner in `test_sessions.py`; shared-cache,
two-worktree, legacy-format and malformed-cache cases in `test_installer.py`;
blocked report, blocked+verification, hub row/text and metrics outcome tests
in `test_completion.py`, `test_hub.py`, `test_metrics.py`.

## Tests run (actual results)

Required command:

```
python -m pytest -n 0 tests/test_sessions.py tests/test_installer.py \
  tests/test_completion.py tests/test_hub.py tests/test_metrics.py
```

Result: **218 passed, 5 skipped in 127.53 s** (exit 0). The 5 skips are the
pre-existing platform/POSIX-permission skips, not new tests.

Additional verification (not required, to protect parallel work):
`python -m pytest -n 0 tests/test_hub_web.py` -> **53 passed, 2 skipped**
(the new hub row key did not break the web contract tests).

The offline eval suite (`test_offline_eval_suite_passes`, inside
`test_metrics.py`) also passed; its corpus comparison is a subset compare, so
the added `outcomes["blocked"]` key does not break it.

## Acceptance criteria

1. **Pass.** `main_session` resolves `flash-t1` / `qwen-t2` to
   `deepseek-v4.1-flash-1017` / `qwen4-max`, their providers and default
   efforts (`max` / `high`); unavailable routes (`glm-review`, `sol-t2`) and
   an available route with an unimplemented runner are rejected; raw model
   names and legacy route-ID session records keep working.
2. **Pass.** Two worktree roots (real `git worktree` test, plus an
   `AGENT_SYNC_DB` two-root test) keep independent `projects` entries and
   each remains a warm cache hit; a legacy format-1 file is a miss and is
   upgraded without crashing.
3. **Pass.** `finish(..., blocked=True)` tags `"outcome:blocked"`, `wait`
   wakes (`finished`), and hub rows/text and metrics
   (`outcomes["blocked"]`, item `outcome`) expose `"blocked"` distinctly.
4. **Pass.** All tests in the five named files pass (see above).

## Limitations and unresolved issues

- **`--blocked` CLI flag not wired.** Per the task it belongs to
  `cli.py` (prohibited here); the integration step must add the flag and
  pass `blocked=args.blocked` to `completion.finish`.
- **Browser UI does not show the new outcome yet.** `data/web/app.js` is
  outside the allowed set; the overview JSON already carries
  `delegations[].outcome`, so a later UI change only needs to render it.
- **Outcome vocabulary is per surface:** `completion.report_outcome` and hub
  rows use `"completed"`, metrics keeps its existing `"reported"` label plus
  the new `"blocked"`.
- **Blocked reports still count as reports** in
  `delegations["reported"]`/`report_count` (they are completion reports with
  a `blocked` outcome, not silence). This is intentional but worth knowing
  when reading metrics.
- **Setup cache lock is best effort** (5 s busy wait, then a lockless merge)
  and leaves `setup_cache.lock` in the runtime directory. A lost update under
  pathological contention only costs one recomputed startup.
- **Legacy cache contents are discarded**, not migrated, because the old
  format has no root key to attribute entries to; it is a miss by design.
- **Raw model names that match only an unavailable route** (for example
  `glm-5.4`, whose only route is the disabled `glm-review`) remain accepted
  as direct model names for backward compatibility, as the task required.
  Route availability is enforced only when a route ID is passed.