# TASK-047 Derived FTS5 knowledge recall index and CLI wiring

Expected handoff: Docs/Handoffs/TASK-047-knowledge-fts5-index.md

## Objective

Implement Phase 1 of `Docs/Plans/KNOWLEDGE-001-knowledge-database.md` (Architecture D34): a disposable, derived SQLite FTS5 BM25 recall index (`index.db` beside `state.db`) over active knowledge records and project Markdown documents, plus CLI commands `agent-sync index` and ranked `agent-sync knowledge search`.

1. **New module `src/agent_sync/knowledge_index.py`:**
   - Index location: `index_path(sync_or_db_path)` returns `db_path.with_name("index.db")` (beside `state.db`, so worktrees sharing `state.db` per D2 and `AGENT_SYNC_DB` overrides work automatically without touching `state.db` migrations).
   - Detect SQLite FTS5 availability cleanly (`fts5_available() -> bool`) with a deterministic fallback to substring search if FTS5 is unavailable.
   - Schema in `index.db`:
     - `indexed_docs(source_kind TEXT, source_ref TEXT, title TEXT, body TEXT, digest TEXT, status TEXT, PRIMARY KEY (source_kind, source_ref))`
     - `docs_fts` FTS5 virtual table over `source_kind`, `source_ref`, `title`, `body` (synced by `index_project`).
   - `index_project(sync: AgentSync, root: Path, *, rebuild: bool = False) -> dict`:
     - Indexes active knowledge records (`source_kind='record'`, `source_ref=record.id`, `title=record.id`, `body=statement + rationale + files + evidence`, `status=record.status`, `digest=sha256`).
     - Indexes project Markdown files (`AGENTS.md`, `README.md`, `Docs/**/*.md`, `.agent-sync/knowledge/*.md`; `source_kind='doc'`, `source_ref=<project-relative POSIX path>`, `title=<first H1 heading or filename>`, `body=<utf-8-sig text>`, `status=''`, `digest=sha256`).
     - Incremental update by digest: skips unchanged docs, updates changed docs, deletes removed docs; `rebuild=True` recreates from scratch. Returns deterministic stats (`indexed`, `updated`, `unchanged`, `removed`, `total`, `fts5`).
   - `check_index(sync: AgentSync, root: Path) -> dict`:
     - Strictly read-only (never creates or writes `index.db`). Reports `exists`, `fts5`, `stale`, `missing`, `orphaned`, `total_expected`.
   - `search_index(sync: AgentSync, root: Path, query: str, *, limit: int = 10, kind: str | None = None) -> dict`:
     - Strictly read-only (never creates or writes `index.db`).
     - If `index.db` exists and FTS5 is available, runs BM25-ranked FTS5 query (safely quoting/sanitizing user query tokens so punctuation/hyphens/special FTS5 syntax never raise `OperationalError`), applying a deterministic boost for `accepted` records and authoritative docs (`Docs/Architecture.md`, `AGENTS.md`).
     - If `index.db` does not exist or FTS5 is unavailable, falls back cleanly to deterministic substring search over records (and docs when `kind != 'record'`), setting `"mode": "fallback"` (vs `"mode": "fts5"`).
     - Returns `{"mode": ..., "query": ..., "hits": [{"source_kind", "source_ref", "title", "status", "digest", "score", "snippet"}, ...]}`.
2. **CLI wiring in `src/agent_sync/cli.py`:**
   - Add `agent-sync index [--rebuild] [--check] [--json]` subcommand.
   - Update `agent-sync knowledge search QUERY [--all-docs] [--limit N] [--json]`:
     - Default behavior preserves existing compatibility for knowledge record search (using `knowledge_index.search_index(..., kind="record")` when `index.db` exists, or `sync.search_knowledge(query)` fallback); with `--all-docs`, searches both records and indexed project Markdown docs.
   - Update `GUIDE` in `cli.py` to document `agent-sync index` and `agent-sync knowledge search --all-docs`.

## Relevant files

- `Docs/Architecture.md` (D2, D11, D12, D29, D34)
- `Docs/Plans/KNOWLEDGE-001-knowledge-database.md`
- `src/agent_sync/cli.py`
- `src/agent_sync/core.py` (read-only reference)
- `src/agent_sync/knowledge.py` (read-only reference)
- `tests/test_cli.py`

## Architectural constraints

- `Docs/Architecture.md` D2, D11, D12, D29, D34.
- Python 3.11+ stdlib only at runtime; Windows (paths with spaces, PowerShell UTF-8 BOMs, locked files) and POSIX compatible.
- `search_index` and `check_index` must NEVER create or modify `index.db` or `state.db`.
- Do not touch `delegate.py`, `context.py`, `hooks.py`, `mcp_server.py`, `Docs/Architecture.md`, or `Docs/Roadmap.md` (other agents are editing those in parallel).

## Allowed modifications

- `src/agent_sync/knowledge_index.py` (new)
- `src/agent_sync/cli.py`
- `tests/test_knowledge_index.py` (new)
- `tests/test_cli.py`
- `Docs/Handoffs/TASK-047-knowledge-fts5-index.md`

## Prohibited modifications

- All other files (do not modify `core.py`, `db.py`, `knowledge.py`, `delegate.py`, `context.py`, `hooks.py`, `mcp_server.py`, `Docs/Architecture.md`, `Docs/Roadmap.md`).
- Do not commit or delegate further.

## Acceptance criteria

1. `agent-sync index` builds `index.db` incrementally by SHA-256 digest; `agent-sync index --rebuild` matches incremental state; `agent-sync index --check` reports stale/missing/orphaned counts without creating or writing `index.db`.
2. `search_index` returns deterministic BM25-ranked results, handles punctuation/special FTS5 characters safely without error, boosts accepted records and `Docs/Architecture.md`/`AGENTS.md`, and falls back cleanly when `index.db` is missing or FTS5 is disabled (tested via monkeypatch).
3. Windows paths with spaces and UTF-8 BOM files work cleanly; `search_index` works on `AgentSync.open_readonly`.
4. All tests in `tests/test_knowledge_index.py` and `tests/test_cli.py` pass.

## Required tests

- `python -m pytest -n 0 tests/test_knowledge_index.py tests/test_cli.py`

## Stop conditions

- If an existing test in `tests/test_cli.py` relies on exact output of `knowledge search`, preserve that format when `--all-docs` is not passed.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-047-knowledge-fts5-index.md`.
