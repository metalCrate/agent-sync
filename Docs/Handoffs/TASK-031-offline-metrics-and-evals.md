# TASK-031 — Offline metrics and evaluation corpus (P2.1)

**Status:** complete. **Date:** 2026-12-08.
**Task:** `Docs/Tasks/TASK-031-offline-metrics-and-evals.md`.
**Changed files:** new only — `src/agent_sync/metrics.py`, `evals/` (9 files),
`tests/test_metrics.py`, this handoff. No existing module, schema, CLI, hub,
README or `Docs/Architecture.md` file was modified.
**Delegation:** none. **Commit:** none (prohibited). **`agent-sync finish`:**
run as the final step.

## 1. Result

Added a read-only, deterministic metrics module and a small offline eval suite.

- `src/agent_sync/metrics.py` computes delegation metrics from an `AgentSync`
  instance, a `sqlite3.Connection` (e.g. `db.connect_readonly`) or an existing
  database path. It issues only `SELECT` statements, never migrates or writes,
  and makes no network or LLM calls.
- `evals/` is a developer-side, deterministic corpus with two suites:
  context selection (including global invariants, scoped records, a no-op
  empty store and negative controls) and delegation outcomes (fixed-timestamp
  SQLite fixtures).
- `tests/test_metrics.py` covers an empty database, mixed outcomes,
  read-only/instance/path agreement, Windows-style paths with spaces, schema
  refusal, argument validation, lock-file state reading and the eval suite.

## 2. What `metrics.compute_metrics` reports

`compute_metrics(source, *, delegation_ids=None, lock_states=None, timeouts=None)`
returns a JSON-able dict:

| Area | Content |
| --- | --- |
| `sessions` | total, `ended`, `active` (no `ended_at`; **not** proven running), by agent/provider/model, start→end duration stats |
| `events` | total, by type, verification `present`/`absent`, per-status breakdown, self-reported test totals |
| `delegations` | discovered, distinct `reported`, report count, outcome counts, session states, verification breakdown, duration stats, per-delegation items |
| `limitations` | explicit honesty statements (tokens, cost, timeouts, active sessions, timestamps, self-reported verification) |

Outcome vocabulary is intentionally honest:

- `reported` — a `task_completed` event references `delegation:<id>`;
- `ended` — no report, and the caller supplied an `ended` lock state;
- `timeout` — no report, and the caller supplied an observed wait timeout
  (waits are not persisted, so this is never invented);
- `unknown` — everything else, including an open/running session.

Duration stats count only values derivable from stored timestamps. A
delegation duration uses `task_started`→report when such an event exists,
otherwise session start→report; missing, malformed or negative timestamps
produce `null` and increment `unknown`. No duration is estimated. There is no
`generated_at` clock value, so repeated calls on a fixed database are equal.
No token or cost key exists anywhere in the output (tested recursively), and
event summaries/details/content are never read or emitted.

`read_lock_states(directory)` is an optional read-only helper that probes
`<database parent>/delegations/*.lock` and returns `not_started`, `running`,
`ended` or `unknown`; `delegation_lock_directory(sync)` points at it. This is
how unreported delegations become visible; events/sessions alone cannot
enumerate them. Callers choose whether to pass the result.

## 3. Eval corpus (`evals/`)

Run with either command; both exit 0 on success and print deterministic JSON:

```sh
python -m evals.run_all
python evals/run_all.py
```

### Context selection (7 cases)

Each case gives records, optional updates, a project-relative `cwd`,
`recent_paths` and a budget. The runner compares two selections:

- **reference** — deterministic global-invariant → scoped-accepted →
  disputed/review → scoped-unaccepted → remaining-accepted → other ranking
  with recency/ID tie-breaks. This is the corpus baseline for TASK-025/TASK-030,
  not runtime code.
- **production** — the real `context.build_snapshot`. It enforces only
  invariants that already hold: determinism, ≤9,000 characters, every accepted
  global invariant shown, no duplicate record lines.

Cases: global invariants under a tight budget; `src/a` vs `src/b` scope with a
negative control; empty no-op store; Windows backslash separators and spaces;
global invariant under pressure from newer scoped records; duplicate/inactive
records (reference only); updates-only negative control.

Measured result: reference **7/7 relevant selected, 7/7 negative controls
excluded**; production **6/7 relevant selected, 0/7 negative controls
excluded**. The production gap is the expected current ID-order baseline —
scope selection (TASK-030) is not implemented in this tree, so it is reported,
not asserted. (The 6/7 is the reference-only duplicate case, whose production
snapshot is intentionally not evaluated.)

### Delegation outcomes (9-event fixture)

Seeds an isolated SQLite database under a temporary path containing a space
with fixed timestamps, computes metrics from both the `AgentSync` instance and
the read-only database path, and requires identical output. It covers:
`task_started`+report, session-start-only duration, a legacy report with no
session, an ended lock without a report, a recorded timeout, an unknown
running state, malformed verification JSON and an open session.

Measured result: sessions 4 (3 ended, 1 active); events 9; delegation outcomes
`reported: 4, ended: 1, timeout: 1, unknown: 1`; delegation durations observed
3 / unknown 4, total 690 s, min 90 s, max 480 s, mean 230.0 s, median 120 s.
All expected aggregate and per-delegation fields match.

## 4. Checks actually run

| Check | Result |
| --- | --- |
| `python -m pytest tests/test_metrics.py -q` | **8 passed** (0.55 s). |
| `python -m pytest -q` (full suite) | **1204 passed, 14 skipped** in 177.25 s. |
| `python -m evals.run_all` | exit 0, `ok: true`, no failures. |
| `python evals/run_all.py` | exit 0. |
| Existing modules | untouched (`git status` shows only new `metrics.py`, `evals/`, `tests/test_metrics.py`, this handoff). |

The full-suite count reflects the current shared working tree, which contains
other agents' uncommitted changes; it is not a clean-baseline comparison.

## 5. Constraints and architecture notes

- Python 3.11+ standard library only; no network or LLM calls; no new schema;
  no writes; SQLite reads go through the existing connection or
  `db.connect_readonly`, satisfying the task's stop condition. No missing
  `core.py` query helper was needed.
- Windows paths with spaces are covered by a unit test (nested temp directory)
  and by the eval's spaced temporary project; backslash separators are
  normalized in the reference selector. Execution was Windows-only.
- `AgentSync` does not expose its connection publicly, so `metrics.py` reads
  `source._conn` inside the package (the same private field the eval and core
  already use). A public read-only accessor could be added later; it would be
  a `core.py` change and was out of scope here.
- `Docs/Architecture.md`'s module table already omits several shipped modules
  (TASK-014 §1). `metrics.py` is another candidate for that table; the
  integrator owns that edit. Nothing here contradicts D3/D4/D24/D29.
- CLI/hub exposure (`agent-sync metrics --json`) is **not** implemented because
  `cli.py`/`hub.py`/`hub_web.py` were prohibited; the module is ready for that
  wiring.

## 6. Limitations and unresolved issues

1. **Scope selection is not yet implemented.** The context suite measures the
   current ID-order baseline and the intended reference ranking; it does not
   prove production scope filtering.
2. **Timeouts are not persisted.** `metrics` counts a timeout only when the
   caller supplies one (`timeouts=`). Without an external wait log, an
   unreported delegation is `unknown`, never `timeout`.
3. **Unreported delegations are invisible from events alone.** Use
   `read_lock_states`/`delegation_lock_directory` to enumerate them; lock-file
   state is an optional aid, not event history.
4. **Durations are proxies.** A delegation duration is task-start→report or
   session-start→report, not total task wall time. Sessions without `ended_at`
   are excluded from duration stats rather than estimated.
5. **Verification is self-reported**, as the event model states. The metrics
   repeat the claim and do not independently check tests.
6. **Corpus size.** This is the "small deterministic" slice: 7 context cases
   and one 9-event delegation fixture, not TASK-014 Rank 5's full ~100-query /
   20-task corpus with k≥3 trials and confidence intervals. The fixtures are
   structured so those cases can be added without changing the runners.
7. **No POSIX execution.** Windows 11 / CPython 3.13.2 only; the stdlib code is
   platform-neutral and lock probing was verified on Windows, but POSIX was
   reasoned, not run.
8. **No commit, no further delegation** (prohibited).