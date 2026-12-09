# TASK-048: Read-only MCP knowledge/context tools, skills sync, retrieval eval baseline, and unified roadmap

Date: 2026-12-09. Task: `Docs/Tasks/TASK-048-mcp-knowledge-evals-roadmap.md`.
No commit and no further delegation were made.

## 1. Summary

Four disjoint changes were implemented:

1. **Read-only MCP tools (D35).** `src/agent_sync/mcp_server.py` now exposes
   `knowledge_search`, `knowledge_get` and `context`, all annotated
   `readOnlyHint: True` and `openWorldHint: False`. Every tool opens the
   project with `AgentSync.open_readonly`, refuses a missing database instead
   of creating one, checks the schema version before querying, and never
   writes `state.db`, `index.db` or any project file. `knowledge_search`
   delegates to `agent_sync.knowledge_index.search_index` when that module is
   importable (lazy `importlib` import, `ImportError` falls back) and
   otherwise returns `sync.search_knowledge(query)` results. `knowledge_get`
   returns the record with derived disputes/review flags. `context` renders the
   bounded D23 snapshot with `context.build_snapshot` from the current
   revision, active records and `.agent-sync/knowledge/{project,constraints,
   open-questions}.md`. `INSTRUCTIONS` now names all three tools and repeats
   the D23 data framing.
2. **Skills.** Both `delegate_skill.md` and `codex_skill.md` gained a compact
   T1-T4 route-tier table, "`opus`, if available" wording (the `opus-t3` route
   is disabled by default), and a "Project knowledge" section pointing at
   `knowledge_search` / `agent-sync knowledge search` before assuming.
   `.agents/skills/agent-sync-delegate/SKILL.md` was regenerated from
   `codex_skill.md`; the two files are byte-identical and start with `---`
   (no UTF-8 BOM).
3. **Phase 0 retrieval eval.** New `evals/knowledge_retrieval/` package with
   `corpus.json` (20 fixed questions), `runner.py` and `__init__.py`, wired
   into `evals/run_all.py`. The baseline ranks a fixed set of eight project
   documents by plain case-insensitive substring counts and scores "answer
   document in the top 3". It also measures `knowledge_index.search_index`
   under `optional_index` when the module is importable; that block is
   advisory and never affects `ok`.
4. **Roadmap.** `Docs/Roadmap.md` was rewritten as one status-tagged table
   set (`done`, `in progress`, `planned`, `deferred`, `dropped`). It removes
   the stale commit header (`81f1ec6`), states the hub's source/elapsed/token
   display once (the old contradiction is gone), records the AUDIT-001 items
   as closed non-issues, lists KNOWLEDGE-001 Phases 0-5, the three known
   bugs, the open user decisions, deferred/dropped work, and the headless
   `agy` runner in the planned order from KNOWLEDGE-001 §5.

## 2. Actual results

### Required tests

| Command | Result |
| --- | --- |
| `python -m pytest -n 0 tests/test_mcp.py` | **196 passed** in 31.36 s. |
| `python -m evals.run_all` | **Exit 0**, `ok: true`. `knowledge_retrieval` reports 20 questions, `top3_hits: 14`, `top3_accuracy: 0.70`, misses: `whole-record-writes`, `assigned-work`, `python-runtime`, `session-limit`, `handoff-declaration`, `knowledge-empty-store`. |

### Additional checks (outside the required set)

| Command | Result |
| --- | --- |
| `python -m pytest -n 0 tests/test_delegate.py::TestSkillAndTemplateSync tests/test_delegate.py::TestSkillUnits` | 10 passed. The byte-identity test and the shared skill-text assertions still hold after the skill edits. |
| `python -m pytest -n 0 tests/test_cli.py -k "mcp or skill or guide"` | 2 passed, 49 deselected. |
| `cmp src/agent_sync/data/codex_skill.md .agents/skills/agent-sync-delegate/SKILL.md` | Identical; first bytes are `---`, not a BOM. |
| Programmatic check of `mcp_server.TOOLS` | Six tools; the three new ones have exactly `{"readOnlyHint": True, "openWorldHint": False}` and `additionalProperties: false`. |
| Corpus check | `schema_version: 1`, exactly 20 unique questions, every declared answer exists and contains its `must_contain` ground truth. |

### Retrieval baseline detail

The 14 hits and 6 misses are the intended Phase 0 measurement: plain
substring counting is dominated by the two large audit/plan documents
(`AUDIT-002`, `PLAN-004`), so short authoritative documents (`AGENTS.md`,
`TEMPLATE.md`) and several README/Architecture facts fall out of the top 3.
Phase 1 must beat 0.70 on the same 20 questions. The optional index block was
measured in `fallback` mode (no `index.db` built) at 7/20; it is reported only
for context and does not gate the suite.

## 3. Changed files

- `src/agent_sync/mcp_server.py` — three read-only tools, handlers, schema
  check, lazy `knowledge_index` import, `INSTRUCTIONS` update.
- `tests/test_mcp.py` — tool-set/annotation updates, invalid-argument cases,
  new `TestKnowledgeTools` coverage (search/get/context, read-only no-write,
  missing DB not created, optional index delegation, real module when present).
- `src/agent_sync/data/delegate_skill.md` — tier table, `opus` caveat,
  project-knowledge section.
- `src/agent_sync/data/codex_skill.md` — same, MCP-specific wording.
- `.agents/skills/agent-sync-delegate/SKILL.md` — byte-identical copy of
  `codex_skill.md`.
- `evals/knowledge_retrieval/__init__.py` (new)
- `evals/knowledge_retrieval/corpus.json` (new)
- `evals/knowledge_retrieval/runner.py` (new)
- `evals/run_all.py` — imports and reports `knowledge_retrieval`; `ok`
  includes it.
- `Docs/Roadmap.md` — rewritten as described above.
- `Docs/Handoffs/TASK-048-mcp-knowledge-evals-roadmap.md` (this file, new).

No prohibited file was edited. `src/agent_sync/cli.py`, `context.py`,
`delegate.py`, `Docs/Architecture.md`, `tests/test_cli.py` and
`knowledge_index.py` changed in the working tree from parallel work, not from
this task.

## 4. Limitations and unresolved issues

- **README is now stale about the MCP tool list.** It still says the tools are
  `list_models`, `delegate` and `wait` (README "Codex and other local agents").
  README is outside this task's allowed files, so it was not edited; it should
  be updated to mention `knowledge_search`, `knowledge_get` and `context`.
  Architecture D28 still says "only" the original three, but D35 explicitly
  extends it, so `Docs/Architecture.md` is not contradictory.
- **SQLite sidecars.** A read-only open of a WAL database may create empty
  `state.db-shm`/`state.db-wal` sidecar files; this is documented SQLite
  reader behavior (`db.connect_readonly`). The tests assert that `state.db`
  bytes are unchanged and that no `index.db` is created. The database itself
  is never written or migrated.
- **Optional index dependency.** `knowledge_index.py` landed in this working
  tree while the task was running (TASK-047). The MCP tool passes
  `kind="record"` by default and `kind=None` with `all_docs: true`; this
  matches the landed `search_index(sync, root, query, *, limit, kind)`
  contract. If a future revision changes that signature, the lazy import will
  still succeed but the call may fail; the task only required the guarded
  import.
- **`all_docs` without the index.** When `knowledge_index` is unavailable,
  the fallback searches records only and reports `docs_searched: false`; it
  cannot search project Markdown without an index (as the task specified).
- **Eval corpus dependencies.** The fixed document set includes
  `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` and
  `Docs/Handoffs/AUDIT-002-agent-prompts.md`, which are untracked in this
  working tree. The eval treats a missing answer document as a hard corpus
  failure rather than silently scoring it; both files are part of the task
  context. `Docs/Plans/PLAN-004-agy-headless.md`, `Docs/Tasks/TEMPLATE.md`,
  `AGENTS.md`, `README.md`, `Docs/Architecture.md` and `Docs/Roadmap.md` are
  tracked.
- **Baseline pass condition.** `ok` means the corpus is well formed, every
  ground truth exists, and the ranking is deterministic; it is not an
  accuracy floor. The 0.70 score is the recorded baseline that Phase 1 must
  beat (KNOWLEDGE-001 §4). An accuracy floor would make Phase 0 fail by
  design.
- **`context` is stateless.** It passes no session cursor or updates, so the
  snapshot shows current records and the three hand-written knowledge files,
  not a session's unseen events. That matches a non-hook MCP client pulling
  context on demand.
- **Optional index results vary by machine.** `optional_index` reads the
  project's `index.db` if present and is explicitly excluded from `ok`, so
  the core report stays reproducible while the derived-index measurement can
  improve as Phase 1 builds the index.
- **Untested in a live client.** The new tool descriptions and the Codex
  skill wording were not exercised against a real Codex or Antigravity
  session; only the stdio protocol and in-process handlers were tested.

## 5. Acceptance criteria check

| Criterion | Result | Evidence |
| --- | --- | --- |
| 1. `knowledge_search`, `knowledge_get`, `context` exposed with `readOnlyHint: True`, on `AgentSync.open_readonly`, never create/write a DB, all `tests/test_mcp.py` pass | **Pass** | Six tools checked programmatically; handlers call `_readonly_sync` (`open_readonly` + schema check); missing-DB test asserts `.agent-sync` is not created; read-only test asserts `state.db` bytes unchanged and no `index.db`; 196 tests pass. |
| 2. Both skills have the tier table, "opus if available", knowledge guidance; installed copy byte-identical without BOM | **Pass** | Sections present in both files; `cmp` identical; first bytes `---`; skill tests in `test_delegate.py` pass. |
| 3. `python -m evals.run_all` exits 0 and includes `knowledge_retrieval` with 20 fixed questions | **Pass** | Exit 0, `ok: true`, 20 questions, 14/20 top-3 (0.70). |
| 4. `Docs/Roadmap.md` unified, non-stale, free of contradictions | **Pass** | One status table per area, no commit ID, one hub-display statement, AUDIT-001 non-issues recorded, KNOWLEDGE-001 Phases 0-5, three known bugs, user decisions, deferred/dropped, headless `agy`. |
| Stop condition: tests outside `tests/test_mcp.py` that might be affected are noted | **Pass** | The skill-text assertions in `test_delegate.py` and the CLI MCP/skill/guide tests were run and pass; no prohibited file was edited. |