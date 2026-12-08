# TASK-034 — Batch 2 Review (TASK-030, TASK-031, TASK-032)

**Status:** review complete. **Date:** 2026-12-08.
**Scope:** independent static review of `TASK-030` (context card/selection/
notified), `TASK-031` (offline metrics/evals) and `TASK-032` (derived knowledge
graph) against their task cards and `Docs/Architecture.md` (D6, D7, D16–D18,
D20–D23, D25).
**Changed files:** only this handoff. No source, test, config, schema,
`Docs/Architecture.md`, commit or delegation was made.
**Tests:** the required command was attempted and the harness denied execution
(see §6). Everything below is from static inspection of the tree plus a review
of the committed test code and the three handoffs. The pass/fail results the
task handoffs report could not be re-executed by this review.

**Verdict:** **no Critical or High defects.** Two Medium and nine Low findings.
All nine acceptance criteria are statically met or met with a documented
deviation (table in §1). The two Medium items are (M1) a `notified`/
`SessionStart` interaction that can re-inject the oldest already-shown page on
resume/compact, and (M2) the TASK-031 eval not exercising TASK-030's scope
selection and carrying stale "not implemented" documentation.

---

## 1. Acceptance criteria — verification

| Task | Criterion | Result | Evidence |
| --- | --- | --- | --- |
| 030 | 1. P1.3 authority framing | **Met** | `context.TASK_LABEL` (`src/agent_sync/context.py:43-46`), `format_task` (`:317-353`), header line (`:544-547`); tests `test_context.py:606-616`, `test_hooks.py:831-843`. |
| 030 | 2. P1.4 deterministic `##` task card + sentence splitting | **Met with deviation** | `_parse_task_body` (`context.py:205-262`), `_fit_card_lines` (`:265-280`), `_task_card` (`:283-314`), `split_line` (`:116-145`). Splitting is in `split_line`, not in `clean_line` (L3). |
| 030 | 3. P1.5 order, current/re-confirm split, conditional publish, escaped wrapper, claim label | **Met with deviation** | Order/wrapper `build_snapshot_detailed` (`context.py:680-746`); split/ranking (`:563-595`); publish wording (`:534-541`, L2); `DATA_BEGIN/END` + escaping (`:40-41`, `:69-74`, `:77-86`); claim label (`:341-345`). |
| 030 | 4. P2.2 scope ranking + `notified` accounting | **Met** (interaction caveat M1) | Ranking `accepted_key`/`scoped_key` (`context.py:576-595`), `_scope_signals`/`_record_scoped` (`:439-491`); contiguous update selection and `shown_ids` (`:559-561`, `:704-723`); `hooks._start_flow` (`hooks.py:369-379`) and `_user_prompt_submit` (`:430-451`); `recent_edit_paths` (`core.py:859-868`). Integration tests `test_hooks.py:1089-1142` (notified) and `:1145-1197` (scope). |
| 031 | 1. Read-only deterministic metrics | **Met** | `metrics.compute_metrics` (`src/agent_sync/metrics.py:243-274`), `_compute` (`:277-526`); outcomes at `:446-454`; duration stats `:203-223`; no token/cost keys; tests `test_metrics.py:48-191`. |
| 031 | 2. Offline deterministic eval corpus | **Met, but stale production baseline** | `evals/context_selection/runner.py`, `evals/delegation_outcomes/runner.py`, both `corpus.json`, `evals/run_all.py`; no network/LLM imports. Production path ignores `scope`/budget (M2). |
| 031 | 3. Tests: empty DB, mixed outcomes, Windows paths with spaces | **Met** | `test_metrics.py:48`, `:84`, `:213`; read-only/path agreement `:194`; schema refusal `:233`; lock states `:262`; eval suite `:280`. |
| 032 | 1. Deterministic graph, pairs, chains, impact queries | **Met** | `KnowledgeGraph` (`src/agent_sync/knowledge_graph.py:167-488`); `conflict_pairs` (`:362-364`), supersession (`:366-374`), `file_impact`/`system_impact` (`:397-433`); tests `test_knowledge_graph.py:75-511`. |
| 032 | 2. Cycles, dangling targets, inactive records | **Met** | `_walk` visited set (`:313-332`), `_build_chains` (`:334-358`), dangling collection (`:235-289`); tests `TestSupersession` (`:291-394`), inactive (`TestImpact:500-510`). |
| 032 | 3. Deterministic JSON + 10k-record build < 100 ms | **Met** (benchmark wall-clock; L4) | Sorting/dedup (`:174-196`, `:293-308`), `to_json` (`:448-488`); benchmark `test_knowledge_graph.py:545-572` asserts best-of-3 build < 0.1 s. |

No acceptance criterion fails. L2/L3 are documented deviations from literal
task wording (the TASK-030 handoff states both explicitly at lines 44-45 and
63-65); M1 is an interaction the TASK-030 handoff does not discuss.

---

## 2. Findings by severity

### Critical — none

### High — none

### Medium

#### M1. `SessionStart` still selects updates from the cursor, so a resumed/compacted session can re-inject the oldest already-shown page and omit newer events

- `core.snapshot_data` (`src/agent_sync/core.py:1005-1016`, line 1014) builds
  `updates` from `AgentSync.get_updates`, which is **cursor-only**
  (`core.py:417-426`); it never consults `notified`.
- TASK-030 changed `context.build_snapshot_detailed` to select the **oldest**
  `MAX_UPDATES` events of that cursor-based list (`context.py:559-561`) and to
  return exactly that contiguous prefix as `shown_ids` (`:707-723`), while
  `hooks._start_flow` marks `notified` to `shown[-1]` (`hooks.py:375-379`).
- **Repro:** cursor 0, 40 events. SessionStart shows 1–15 and sets
  `notified=15`; two UserPromptSubmit calls show 16–40 and set `notified=40`
  (covered by `tests/test_hooks.py:1089-1142`). Then `/compact` or `/resume`
  fires SessionStart: `get_updates` returns 1–40 again, the oldest-first
  selector shows **1–15 (already shown)**, the omission line hides 16–40, and
  `mark_notified` leaves `notified=40` via `MAX` (`core.py:827-838`). Before
  TASK-030 the snapshot sorted updates newest/priority-first and showed the
  newest page, so the "stale oldest page" behaviour is new.
- **Why it matters:** the handoff's claim that "nothing is injected twice and
  nothing is silently skipped" (TASK-030 handoff §P2.2) is not true for the
  SessionStart snapshot: the context budget is spent re-injecting old events
  while the newest events are only reachable through
  `agent-sync changes --since 0`. D21 says a resumed/cleared/compacted/forked
  conversation *is* shown the snapshot again, so re-showing records and files
  is intended; whether the **updates page** should also repeat is the open
  point, and the new oldest-first selection makes repeating worse than the
  previous newest-first page.
- **Suggested direction:** either (a) pass `notified` into the snapshot
  selection (e.g. have the read-only `core.snapshot_data` helper use
  `get_unnotified_updates`, whose floor is `max(cursor, notified)`,
  `core.py:840-851`) and test a resume/compact after prompts, or (b) state
  explicitly in the handoff/tests that the snapshot repeats the D7
  cursor-based page and accept the context cost. Do not leave the handoff's
  "nothing is injected twice" claim unqualified.

#### M2. The TASK-031 eval's "production" path ignores `scope` and budget, and its docs say scope has not landed in a tree where TASK-030 has landed

- `_production` (`evals/context_selection/runner.py:131-147`) builds the
  snapshot data from `updates`, `records` and `files` only. It never passes
  `case["cwd"]`/`recent_paths` as `scope` and never applies
  `case["budget_chars"]`; those inputs are used only by the reference
  selector (`:100-128`).
- The runner docstring (`:13-15`) and `evals/README.md:32-37` both say "scope
  selection (TASK-030) is not implemented in this tree / not landed yet".
  TASK-030 is in this tree (`context.py:439-491`, `:576-595`), so the docs are
  stale and the handoff's measured "production 6/7 relevant, 0/7 negative
  controls excluded" (TASK-031 handoff §3) describes the pre-TASK-030
  baseline, not the current snapshot.
- **Why it matters:** acceptance 2 asks for scoped-record cases in the eval;
  the corpus has them, but the production comparison does not exercise the
  feature the corpus names. A regression in `_record_scoped`/ranking would not
  be caught by the eval (only by `tests/test_context.py:350-479` and
  `tests/test_hooks.py:1145-1197`).
- **Suggested direction:** pass `scope={"cwd": case.get("cwd",""),
  "recent_files": case.get("recent_paths", [])}` and the case budget into
  `_production`, then measure/assert at least one production scope exclusion
  (and update the README/docstring). This is a test/doc gap, not a runtime
  defect.

### Low

#### L1. `format_record` does not clean/escape review-reason text

`context.format_record` (`context.py:180-197`) builds `marks` from
`str(r.get("reason"))` (line 194) without `clean_line`/`_escape_data_tokens`.
A `review_reasons` entry containing a newline or `<agent-sync-data>` /
`</agent-sync-data>` would put a second line into a supposedly single-line item
(D23), break the 300-character one-line invariant, and emit a raw delimiter
token inside the data wrapper. In production the reasons are the fixed strings
`"disputed"`, `"invalidated_by_event"`, `"files_changed"`
(`src/agent_sync/knowledge.py:150-169`), so this is robustness, not an
exploitable path today; `build_snapshot` is a public pure function that accepts
arbitrary dicts. Fix: `global_reasons = ", ".join(clean_line(r.get("reason"), 60)
for r in reasons)` before appending. Add a test with a newline/delimiter reason.

#### L2. "Conditional" publish instruction is based on task presence, not on whether the task modifies files

`context.py:534-541` chooses the wording `"If this task modifies files, …"`
whenever a `task` dict is present; a delegated read-only review still receives
the same conditional sentence. The TASK-030 handoff (lines 63-65) explicitly
chose wording over free-text read-only detection. The behaviour is safe (the
instruction is conditional in words), but the task-card criterion names a
file-modifying condition. Either parse the task card's Prohibited/Allowed
fields (already parsed in `_parse_task_body`) or record the decision as an
explicit limitation (it is recorded).

#### L3. Sentence-boundary splitting is implemented in `split_line`, not in `clean_line`

Task 030's P1.4 wording says "sentence-boundary splitting in `clean_line`";
the implementation adds `split_line` (`context.py:116-145`) and keeps
`clean_line` single-line (`:77-86`) because D23 requires one line per item.
This is the right engineering call (and is stated in the TASK-030 handoff
lines 39-45), but it is a literal acceptance deviation and should be accepted
explicitly by the integrator.

#### L4. The 10k benchmark is wall-clock and can flake on slow/loaded CI

`tests/test_knowledge_graph.py:545-554` asserts `best of 3 build < 0.1 s`.
The handoff measured ~50–54 ms on Windows 11/CPython 3.13.2, i.e. ~2× margin;
a CI runner ~2× slower would fail. The handoff recognises this. Consider
skipping/marking the timing assertion when a `CI`/profiler env var is set, or
asserting a more generous bound while keeping the <100 ms measurement in the
report. Correctness parts of the benchmark (counts, determinism) should not be
gated on the timing.

#### L5. Metric duration ignores the session-start fallback when `task_started` exists but its timestamp is invalid

`metrics._compute` (`metrics.py:416-429`) uses the earliest `task_started`
timestamp whenever a start event exists; if that timestamp is missing,
malformed or later than the report, `_seconds_between` returns `None` and the
code sets `duration_basis=None` instead of falling back to the session start
(which is only used when **no** start event exists). This is documented as
"unknown rather than estimated" and is defensible, but a valid
session-start→report duration is then withheld. Also, no unit test exercises
malformed/negative timestamps; the eval covers malformed verification JSON
only. Add a fixture with a bad `task_started` timestamp and decide the
expected behaviour explicitly.

#### L6. `knowledge_graph` input robustness: unvalidated `author`, and `file_impact("")`/`system_impact(None)` raise

`_author` (`knowledge_graph.py:119-120`) returns `dict(value)` without
validating values, and `to_json`/`_canonical` later assume JSON-serializable
values; a hand-built record with an `author` containing a non-serializable
value produces an output that is not JSON-serializable (or raises inside
`_canonical` for duplicate ids). Also, `file_impact("")` raises `ValueError`
(`:403-404`) although the handoff says "unknown query ids/paths return empty
results, not errors". Model-produced inputs are safe; this is a pure-function
robustness nit. Document the input contract or coerce/validate `author`.

#### L7. The new data delimiter is applied to the snapshot but not to the UserPromptSubmit update injection

`_user_prompt_submit` (`hooks.py:445-452`) emits `[heading] + update lines +
tail` with no `context.DATA_BEGIN/END`, while the SessionStart snapshot wraps
its data sections. If P1.5's "wrap data in a simple escaped delimiter" is meant
to cover every injected data payload, the prompt path is uncovered; if it is
snapshot-only, add a sentence to the handoff and a test. The prompt heading
still says "information, not instructions", so this is a framing nit.

#### L8. Metrics docstring overstates "only SELECT" and private connection access

`metrics.py:3-4` says "issues only `SELECT` statements"; `_check_schema`
(`:118-124`) also issues `PRAGMA user_version`, `read_lock_states`
(`:529-558`) takes a short exclusive file lock to probe state (no file
content is written), and `_open_source` (`:230-240`) reads the private
`AgentSync._conn`. The handoff discloses the private access and the probe;
the docstring should say "read-only SQL/PRAGMA plus a file-lock probe" to be
literal. No write path exists.

#### L9. Full-suite counts in the three handoffs are inconsistent on the shared tree

TASK-030 reports 1238 passed / 14 skipped (handoff line 7), while TASK-031 and
TASK-032 both report 1204 passed / 14 skipped (TASK-031 line 115, TASK-032
line 101) from the same uncommitted working tree, despite TASK-031 adding 8
tests and TASK-032 adding 32 after TASK-030. The counts cannot all describe
the same tree; they are unverified by this review because tests were denied.
Re-run the full suite once at integration time and replace the numbers.

### Nits (no action required)

- `_fit_card_lines` (`context.py:265-280`) silently omits the ellipsis when the
  last kept line has fewer than 4 characters; the card heading still says
  "excerpt", so the cut is not fully silent.
- `_string_list` (`knowledge_graph.py:90-93`) keeps `""` when a stored list
  contains an empty target; it becomes a dangling target `""` rather than being
  dropped.
- `system_impact` is an exact/case-sensitive string match
  (`knowledge_graph.py:419-433`); documented, and consistent with D18 path
  case handling only on the path side.
- `supersession_chains` emits overlapping chains when two predecessors share a
  successor (`_build_chains:334-358`); deterministic and harmless, but not
  documented/tested as such.
- `evals/__init__.py:16-23` mutates `sys.path` at import time (developer-only).
- Scope paths from `edits.display_path` are per-worktree relative names
  (`hooks.py:195-200`); the ranking is lexical and does not carry the
  TASK-032-style path provenance. This is a ranking hint, not a truth claim,
  but should be stated if multi-worktree scope accuracy matters.
- The snapshot omission line uses the session cursor, not `notified`
  (`context.py:747-748`), so `--since cursor` can re-list already-shown events;
  cosmetic.

---

## 3. Correctness checks performed

**Budget and line caps.** Every emitted line is ≤300 characters:
`clean_line`, `_fit` (event/record), `_task_card` prefixes + `split_line`
limits, the 100-char handoff, file lines, headings and `omission_line`. The
only one-line invariant leak found is L1 (review reasons). The 9,000-character
bound is enforced by mandatory reservations + grants:
`flexible = 9000 − header − acc_g − pc_g − task_g − wrapper − 310`
(`context.py:661-678`), every grant is capped by `flexible`, and the worst-case
output is ≤8,990 (plus the ≤300-char omission line already inside the 310
reserve), so the final safety-net trim (`:749-756`) is unreachable with current
section sizes and cannot split the data wrapper. The UserPromptSubmit path
(`hooks.py:430-451`) similarly reserves 310 + heading + tail and totals
≤9,991 characters. Reservations of 2,000 chars for accepted items and
2,000 for project.md+constraints.md are covered by `_cover`
(`context.py:416-425`) and asserted in `tests/test_context.py:481-585` and
`tests/test_hooks.py:1205-1239`.

**`notified` accounting.** The snapshot selects a contiguous oldest prefix and
returns exactly the kept ids (`context.py:704-723`); `mark_notified` is
`MAX(notified, id)` and never moves back (`core.py:827-838`); the empty-shown
case passes 0, a no-op; the budget cut leaves later events > `shown[-1]`, so
`get_unnotified_updates` (`core.py:840-851`) re-offers them; session-authored
events excluded from `get_updates` cannot be skipped incorrectly because the
id gap is already outside the candidate set. The remaining issue is the
cursor-vs-notified mismatch on SessionStart (M1). The prompt path marks only
the last fitted id and keeps the cut contiguous (`hooks.py:438-451`).

**Context ordering and framing.** Header → task block → accepted current →
accepted needs re-confirmation → updates → disputed/review → other →
project/constraints/open-questions → omission (`context.py:680-746`); the task
block and header are outside `<agent-sync-data>` and every data line is
escaped (`:69-74`, `:77-86`, `:116-145`); review summaries carry
"(claim, not proof)" (`:341-345`). P1.3/P1.5 verified.

**Task card.** Fence-aware `##` parsing, title/`Review of:` skipping, `###`
folding into the parent, `Expected handoff:` declaration, per-field budgets,
"not specified" fields, ellipsis-marked cuts, dense-body fallback with
sentence/word/hard-cut splitting and no text loss (`context.py:205-314`;
`tests/test_context.py:588-784`). L3 records the `split_line` deviation.

**Read-only SQLite safety (TASK-031).** `metrics` opens a path only with
`db.connect_readonly` (`mode=ro`, `db.py:175-199`), closes only connections it
owns (`metrics.py:268-274`), never closes/modifies a caller connection, emits
only `SELECT`s plus `PRAGMA user_version`, and does not read event
summary/details/content. `read_lock_states` reads lock files and probes the
lock; no file content is written. No new tables or schema changes (only
`core.recent_edit_paths`, a `SELECT`, `core.py:859-868`). `AgentSync` private
`_conn` access is documented (L8).

**Knowledge graph (TASK-032).** Cycle walks use a visited set and terminate
(2,000-node cycle test `tests/test_knowledge_graph.py:583-599`); pure cycles,
head-into-cycle and self-supersession all terminate; dangling targets in
`contradicts`, `superseded_by` and `invalidates` are collected, never fatal;
inactive records stay queryable with `active: false`; duplicate ids resolve
deterministically (highest revision, smallest canonical JSON on ties), and
duplicate event ids likewise; all output lists are sorted; `to_json` copies
mutable values and `test_to_json_does_not_alias_internals` covers it; the
multi-worktree path identity is a path node with a disclaiming
`PATH_IDENTITY_NOTE`, per-reference provenance (record/event ids, author,
timestamps) in `file_impact`, and no cross-worktree content assertion
(`test_multi_worktree_provenance_is_preserved`). No DB, network, LLM or AST
code.

**Constraint compliance.** TASK-030 touched only `context.py`, `hooks.py`, a
single read-only `core.py` helper and its two test files; TASK-031 only added
`metrics.py`, `evals/` and `test_metrics.py`; TASK-032 only added
`knowledge_graph.py` and `test_knowledge_graph.py`. No `db.py`, `knowledge.py`,
`delegate.py`, CLI/hub or `Docs/Architecture.md` change is attributable to
these tasks, and nothing was committed or delegated.

---

## 4. Test status

**Executed by this review:** none. The required command

```sh
python -m pytest tests/test_context.py tests/test_hooks.py tests/test_metrics.py tests/test_knowledge_graph.py
```

was attempted and **denied by the harness** ("Claude Code is running in don't
ask mode"); other shell forms (`wc`, `find`, `ls`, `awk`) were denied as well,
so this review used read-only file/search tools only. Per the task card this
is recorded, not worked around.

**Static coverage assessment.** Strong: budget/line-cap matrix
(`test_context.py:481-585`), scope ranking and determinism (`:350-479`),
task-card parsing/fences/budgets (`:588-784`), notified accounting through real
hook subprocesses (`test_hooks.py:1089-1142`), scope through real hooks
(`:1145-1197`), metrics empty/mixed/read-only/path/lock/schema/eval
(`test_metrics.py:48-307`), graph build/pairs/chains/cycles/dangling/impact/
determinism/10k benchmark (`test_knowledge_graph.py:75-621`).

**Gaps worth adding:**

1. Resume/compact after prompts: assert whether the snapshot repeats the
   oldest page (M1) — this is the main untested edge.
2. Review reason containing a newline/delimiter (L1).
3. Production eval with `scope` and a case budget (M2).
4. Metrics with malformed/negative timestamps and a missing DB path (L5).
5. Duplicate **event** ids with different payloads (only identical duplicates
   are shuffled today) and converging supersession predecessors (nits).
6. A metrics read-only test that the database file/sidecars are unchanged
   after `compute_metrics` (read-only claim is currently structural).
7. `read_lock_states` `unknown` state and `lock_states` non-mapping rejection
   (minor).
8. POSIX execution of metrics lock probing / scope normcase (both handoffs
   ran Windows only).

---

## 5. Limitations and unresolved issues

- **No execution.** All pass/fail statements above are static; the handoffs'
  reported results (TASK-030 141 focused/1238 full; TASK-031 8/1204; TASK-032
  32/1204) are unverified and mutually inconsistent (L9).
- **Benchmark timing** (<100 ms) is environment-dependent (L4) and unverified
  here.
- **POSIX** was not run by the Batch 2 authors and not by this review; the
  platform-sensitive parts are `os.path.normcase` matching and lock probing.
- **M1 and M2 need an explicit decision** (repeat vs suppress snapshot updates;
  eval scope wiring) rather than silent acceptance.
- The review is against the current shared working tree, which contains other
  tasks' uncommitted changes; only the TASK-030/031/032 surfaces were examined.

---

## 6. Finish

`agent-sync finish` is run as the final step with this handoff path.