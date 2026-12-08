# TASK-032 — Derived Read-Only Knowledge-Record Graph (P2.4)

**Status:** complete. **Date:** 2026-12-08.
**Changed files:** `src/agent_sync/knowledge_graph.py` (new, 500 lines), `tests/test_knowledge_graph.py` (new, 32 tests), this handoff.
**Delegation:** none. **Commits:** none (per task prohibition).

## What was built

A pure, derived, read-only in-memory graph over existing knowledge records
and events, implementing the bounded A2 candidate from TASK-025 §3 under
D16/D17/D18. No database access, no new tables, no stored graph truth, no
writes, no network/LLM calls, no code parsing. Stdlib only; the single
package import is `INACTIVE_KNOWLEDGE_STATUSES` from `.models` (read, not
modified). No CLI, hub or snapshot wiring — integration is separate work.

### Public API (`knowledge_graph.py`)

- `build_graph(records, events=()) -> KnowledgeGraph` — accepts
  `KnowledgeRecord` / `KnowledgeRevision` / `Event` instances (anything
  exposing `to_json()`) or plain dicts in that shape. The caller chooses
  what to project, typically `list_knowledge(conn, include_inactive=True)`
  plus the events.
- `conflict_pairs()` — active/active contradiction pairs, each pair once,
  `a < b`, sorted; matches `knowledge.list_conflicts` semantics. Both
  directed `contradicts` edges remain visible in the edge projection.
- `supersession_chains()` / `supersession_chain(record_id)` — maximal
  `r1 -> r2 -> r3` chains sorted by first id; per-record forward walk.
  Each chain reports `cycle` and `dangling_target`.
- `file_impact(path)` / `system_impact(system)` — records and events
  naming the path/system, every hit carrying its own provenance
  (record: status/active/revision/event_id/timestamp/author; event:
  event_id/type/timestamp/author incl. session_id).
- `counts()`, `to_json()` — deterministic, JSON-serializable projection:
  `nodes` (records, events, files, systems), `edges` grouped by the six
  stored kinds (`contradicts`, `superseded_by`, `files`, `system`,
  `invalidates`, `changed_files`), `conflict_pairs`,
  `supersession_chains`, `dangling`, `counts`, `path_identity` note.

### Semantics and graceful handling (acceptance 2)

- **D17:** `disputed_by` is derived from *active* sources only; an active
  source disputes even an inactive target, but a conflict *pair* requires
  two active records — identical to `knowledge.py`.
- **Inactive records** stay in the graph as nodes with `active: false`,
  remain queryable in impact results, and keep their stored edges.
- **Cycles:** chain walks use a visited set; a chain leading into a cycle
  reports `cycle: true`; pure cycle components (no head) are emitted once
  from their smallest id. A 2,000-node cycle terminates (tested).
  Self-supersession (forbidden by models, possible in raw input) is
  projected as a degenerate 1-node cycle, not silently rewritten;
  self-contradiction is skipped.
- **Dangling targets:** `contradicts`, `superseded_by` and `invalidates`
  references to unknown ids never raise; they are collected in a sorted
  `dangling` list with source provenance, and a supersession chain ends
  with `dangling_target` set. Unknown query ids/paths return empty
  results, not errors.
- **Determinism (acceptance 3):** every output list is sorted; duplicate
  record ids resolve to the highest revision (ties: lexicographically
  smallest canonical JSON), duplicate event ids to the smallest canonical
  JSON, so output is independent of input order (shuffle-tested).
  `to_json()` returns fresh copies; mutating it cannot affect the graph.

### Multi-worktree path identity

`files`/`changed_files` have no worktree column, so a file node is a
*path* node, never a content identity. Lookup normalizes separators and
case exactly like `knowledge.py` (`os.path.normcase`), so Windows case
variants and `\` separators match. Every reference keeps its own
provenance, and both `to_json()` and `file_impact()` carry
`PATH_IDENTITY_NOTE`: "project-relative path; a match is a review signal
(D18), not a cross-worktree content identity". Two sessions in different
worktrees naming the same relative path appear as two distinct
provenanced references (tested), never as a asserted same-content edge.

## Acceptance criteria — actual results

1. **Deterministic graph, pairs, chains, impact queries:** met (tests
   `TestBuild`, `TestContradictions`, `TestSupersession`, `TestImpact`).
2. **Cycles, dangling targets, inactive records:** met (see above;
   dedicated tests for each, including head-into-cycle, pure cycle,
   self-supersession, dangling in all three edge kinds).
3. **10,000-record benchmark < 100 ms:** met.
   `TestBenchmark.test_10k_records_build_under_100ms` builds 10,000
   records + 1,000 events (26,000 edges, 1,000 conflict pairs, 1,000
   supersession chains) and asserts best-of-3 build < 100 ms, plus a
   bounded query batch. Measured on this machine (CPython 3.13.2,
   Windows 11): build **~50–54 ms** best-of-3 (72–93 ms before hot-path
   optimization: clean-path `normpath` fast path, memoized `normcase`,
   dict-first `_as_dict`); `to_json()` ~17–52 ms; `json.dumps` of the
   5.71 MB document ~33–45 ms. The < 100 ms target is asserted on graph
   **build**; full serialization is additional and not time-bounded by
   the task text.

## Tests run

- `python -m pytest tests/test_knowledge_graph.py` → **32 passed**
  (0.35 s). Includes the 10k benchmark, a 2k-node cycle, determinism
  under shuffling, dataclass and dict inputs, Windows separator/case
  matching (case test auto-skips on case-sensitive platforms), and
  multi-worktree provenance.
- Full suite `python -m pytest` → **1204 passed, 14 skipped** (174.8 s)
  on the current working tree; no regressions. (The tree contains other
  tasks' uncommitted work; the new module is imported by nothing else,
  so it cannot affect them.)

## Limitations and unresolved issues

- **No integration.** CLI (`knowledge graph --json`), hub and snapshot
  rendering named in TASK-025 are explicitly out of scope here; the
  module is ready to be wired by a follow-up task.
- **Benchmark margin.** ~50 ms here leaves 2× headroom, but a machine
  ~2× slower could approach 100 ms; the test uses best-of-3 to absorb
  scheduler noise. If CI flakes, the threshold or the synthetic edge
  density is the knob — not correctness.
- **Platform-dependent case matching.** `os.path.normcase` mirrors
  `knowledge.py`/D18: case-insensitive on Windows, case-sensitive on
  POSIX. Case-variant inputs can therefore project differently across
  platforms; this is consistent with the existing review-flag behavior,
  not a new divergence.
- **Worktree identity is provenance-only.** With no worktree column in
  records/events, the graph cannot distinguish two worktrees beyond
  author/session provenance; it deliberately does not try (D18 treats
  path matches as review signals). A true per-worktree file identity
  would need a schema change — architecture decision, not taken here.
- **Current revisions only.** The graph projects whatever records the
  caller passes; revision history is not walked (D16 history stays in
  `knowledge_history`).
- **Module-level memo.** `_normcase` uses a bounded `lru_cache`
  (16,384 entries) — a pure-function memo with no observable state;
  noted for reviewers who read "pure" strictly.
- **No architecture changes were needed**; D16–D18 are followed as
  written. Nothing in the task suggested the architecture is wrong.

## Prohibited-modification check

`db.py`, `knowledge.py`, `context.py`, `cli.py`, `Docs/Architecture.md`
untouched. Only the three allowed files were created/modified. No
commits, no further delegation.
