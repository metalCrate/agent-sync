# TASK-047 handoff: derived FTS5 knowledge recall index and CLI wiring

Status: complete. Phase 1 of `Docs/Plans/KNOWLEDGE-001-knowledge-database.md`
(Architecture D34) implemented and tested. No commit made (per task). No
further delegation.

Date: 2026-12-09.

## What was built

A disposable, derived SQLite FTS5 BM25 recall index (`index.db` beside
`state.db`) over active knowledge records and project Markdown, plus CLI
commands `agent-sync index` and ranked `agent-sync knowledge search
--all-docs`. The index never touches the `state.db` schema or migration
chain; read-only callers never create or write it and fall back to a
deterministic substring search when the index or FTS5 is unavailable.

### Changed files (only the allowed set)

- `src/agent_sync/knowledge_index.py` (new, ~430 lines): the index module.
- `src/agent_sync/cli.py`: `index` subcommand (`--rebuild`, `--check`,
  `--json`); `knowledge search` gains `--all-docs` and `--limit`; GUIDE text
  documents both. Default record-search output shape preserved.
- `tests/test_knowledge_index.py` (new): 40 tests.
- `tests/test_cli.py`: added `TestIndexCommand` and `TestKnowledgeSearchIndex`
  (16 tests) plus two imports.

No other file was modified by this task. The many other modified files in the
working tree (`delegate.py`, `context.py`, `hooks.py`, `mcp_server.py`,
`Docs/Architecture.md`, `Docs/Roadmap.md`, etc.) are parallel agents' work
(TASK-046 / TASK-048 / FIX-001) and were left untouched. `core.py`, `db.py`,
`knowledge.py` were read-only references and are unmodified.

## Design notes

- `index_path(sync_or_db_path)` returns `db_path.with_name("index.db")`.
  Accepts an `AgentSync` (uses `.db_path`) or a db path. Because it is a sibling
  of `state.db`, worktrees sharing one database (D2) and `AGENT_SYNC_DB`
  overrides move the index automatically.
- `fts5_available()` probes an in-memory `CREATE VIRTUAL TABLE ... USING fts5`.
  Deterministic; monkeypatchable. All callers reference the module-level name
  so tests can disable it.
- Schema: `indexed_docs(source_kind, source_ref, title, body, digest, status,
  PRIMARY KEY(source_kind, source_ref))` plus a standalone FTS5 mirror
  `docs_fts(source_kind, source_ref, title, body)`. The mirror's rowid is
  aligned to `indexed_docs.rowid` so incremental delete/update is O(1). A
  row-count guard realigns the mirror if FTS5 availability ever flips between
  runs.
- Digest = SHA-256 over `title \x00 body \x00 status`, so a status change
  (e.g. accepted) also re-indexes. Record body = statement + rationale +
  files + evidence; title = record id. Doc body = `utf-8-sig` text (D12,
  PowerShell BOMs); title = first ATX H1 or filename; `source_ref` =
  project-relative POSIX path (D11). Docs covered: `AGENTS.md`, `README.md`,
  `Docs/**/*.md`, `.agent-sync/knowledge/*.md`.
- `index_project` updates incrementally by digest (skip unchanged, update
  changed, delete removed); `rebuild=True` drops and recreates both tables.
  Returns `{indexed, updated, unchanged, removed, total, fts5}`.
- `check_index` and `search_index` open `index.db` with `mode=ro` (URI,
  `as_uri()` percent-encodes spaces/non-ASCII) only after an `is_file()`
  check, so they never create the file. `index.db` uses a rollback journal
  (not WAL) so read-only callers create no `-wal`/`-shm` sidecars.
- Ranking: `bm25(docs_fts)` (negative, more negative = better) multiplied by a
  deterministic CASE boost — accepted records ×2.0, `Docs/Architecture.md` and
  `AGENTS.md` ×1.5 — then `ORDER BY score, source_kind, source_ref`.
- Query sanitization: `\w+` tokens (≤64), each quoted as an FTS5 phrase with
  internal `"` doubled, joined by implicit AND. FTS5 operators/punctuation
  (NEAR, AND, OR, NOT, `*`, `^`, `:`, parentheses, hyphens) become literal
  text and never raise `OperationalError`. A query with no usable token
  returns no hits.
- Fallback (`mode="fallback"`): case-insensitive AND substring over the same
  indexed text of live active records (and docs when `kind != "record"`),
  scored by negative total term frequency, sorted deterministically.
- `search_index(..., limit: int | None = 10, kind=None)`: `limit=None` means
  unlimited (lets the CLI keep "all records" default); `kind` filters
  `record`/`doc`. A locked/corrupt index falls back rather than erroring.

### CLI compatibility

Default `knowledge search` (no `--all-docs`) still emits `{"records": [...]}`
/ `N record(s)` + `_knowledge_line`. When `index.db` exists and FTS5 is on it
uses `search_index(kind="record")` for BM25-ranked active record ids, mapped
back to full current records; with `--all` (the active-only index cannot serve
inactive records) or no index it uses the live `sync.search_knowledge`. The
existing `tests/test_knowledge.py::...::test_search_unicode_and_all` (which
builds no index) passes unchanged. `--all-docs` emits the hits document
(`mode`, `query`, `hits[]`).

## Acceptance criteria

1. Incremental build by digest; `--rebuild` matches incremental state;
   `--check` reports stale/missing/orphaned without creating/writing
   `index.db`. **PASS** — `TestIndexProject` (stats, second-run unchanged,
   update/remove, rebuild==incremental rows, active-only, status re-index),
   `TestCheckIndex` (no-index never creates, stale/missing/orphaned counts,
   read-only open), `TestIndexCommand` (build/incremental/rebuild/check JSON,
   check-without-index creates nothing, human output, exit 3 uninitialized).
2. Deterministic BM25 ranking; safe punctuation/special FTS5 characters;
   boosts accepted + Architecture/AGENTS; clean fallback when index missing or
   FTS5 disabled (monkeypatch). **PASS** — `TestSearchIndex`
   (deterministic_ranking, boost_accepted_and_authoritative, hit_fields,
   18 parametrized special-character queries, kind_filter, limit,
   fallback_when_no_index, fallback_when_fts5_disabled, fallback_kind_record).
3. Windows paths with spaces and UTF-8 BOM files; `search_index` on
   `AgentSync.open_readonly`. **PASS** — `TestWindowsAndBom`
   (path_with_spaces, bom_document_indexed, unicode_record_and_search),
   `test_readonly_search_never_writes` (bytes + mtime unchanged, no sidecars),
   `TestCheckIndex.test_readonly_open`.
4. All tests in `tests/test_knowledge_index.py` and `tests/test_cli.py` pass.
   **PASS** — 96 passed.

## Tests run (actual results)

- Required: `python -m pytest -n 0 tests/test_knowledge_index.py tests/test_cli.py`
  → **96 passed** (~44 s).
- Compatibility: `python -m pytest -n 0 tests/test_knowledge.py tests/test_installer.py tests/test_fix001_cli_completion_edges.py tests/test_completion.py`
  → **370 passed, 5 skipped**. (Confirms the GUIDE-parse invariant in
  `test_installer.py` and the existing knowledge-search output test still hold.)
- Full suite: `python -m pytest` (parallel default) → **1632 passed, 17
  skipped, 1 failed**. The single failure is
  `tests/test_knowledge_graph.py::TestBenchmark::test_10k_records_build_under_100ms`
  (build ~105–180 ms vs a 100 ms threshold). It is a pre-existing,
  machine-speed-sensitive timing benchmark in `knowledge_graph.py`, a module
  this task never touched; it fails even with `-n 0` on this machine and is
  unrelated to TASK-047.

## Limitations and unresolved issues

- **ß/casefold difference:** FTS5 `unicode61` simple case folding does not map
  `ß`→`ss`, while the substring fallback's `str.casefold()` does. So `strasse`
  matches `Straße` in fallback mode but not in FTS mode. The existing
  knowledge-search test exercises the fallback (no index) and passes. Not
  addressed here (would need a custom tokenizer or `remove_diacritics`/fold
  tuning); flagged for the Phase 0 retrieval eval.
- **Shared index across worktrees (D2):** `index.db` is beside the shared
  `state.db`, and `source_ref` is project-relative. Different worktrees with
  different file content share one index, so entries reflect whichever
  worktree last ran `index`. This is the plan's stated "index drift / worktree"
  risk; D34 chose the shared sibling location deliberately. Not solved here.
- **Derived-index drift:** default record search backed by a stale index can
  miss records added/changed since the last `index` run until re-indexed.
  `index --check` reports stale/missing/orphaned; `--all` and the no-index path
  always read live data. Acceptable for a disposable derived index (plan §6).
- **Unreadable docs:** files that cannot be read or are not valid UTF-8 are
  skipped during indexing (not carried over like the D14 scanner); they show
  as `missing` in `--check`. Keeps indexing non-fatal on Windows locked files.
- **Scope:** Phase 0 retrieval eval, MCP `knowledge_search` wiring (D35 /
  TASK-048), and hub index reads are out of scope for this task and not done.
  `limit` was widened to `int | None` (spec default 10 preserved) so the CLI
  can keep its unlimited record-search default.

## Verification of read-only guarantees

`check_index`/`search_index` were asserted to leave `index.db` bytes and
mtime unchanged, create no `index.db-*` sidecars, and never create `index.db`
when absent — on both read-write and `AgentSync.open_readonly` instances.
