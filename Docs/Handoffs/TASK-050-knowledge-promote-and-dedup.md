# TASK-050 Handoff — Handoff-to-draft knowledge promotion and dedup (KNOWLEDGE-001 Phase 2, D36)

## Result

Complete. `agent-sync knowledge promote PATH` now deterministically extracts
candidate records from a handoff's `## Knowledge to record` section, flags
exact normalized duplicates against active records, attaches similar records
from the derived index (D34), and — only with `--apply` — creates
non-duplicate drafts as `status="proposed"` with the handoff as evidence.
Dry run is strictly read-only; apply is create-only and idempotent. No LLM
calls, no network, stdlib only.

## Changed files

- `src/agent_sync/knowledge_promote.py` (new): `normalize_statement`,
  `statement_fingerprint`, `extract_candidates`, `propose_promotions`,
  `apply_promotions`.
- `src/agent_sync/cli.py`: `knowledge promote` subparser
  (`PATH`, `--apply`, `--max N` default 10, `--json`, `--session`),
  `_dispatch_promote` (dry run via `AgentSync.open_readonly` + schema-version
  check that never migrates; apply via `AgentSync.open`), dispatch hook before
  the writable-open block, GUIDE section 3 documents the command.
- `tests/test_knowledge_promote.py` (new): 46 tests.
- `tests/test_cli.py`: `TestKnowledgePromote`, 19 tests (subprocess CLI).

No other files touched; no commit, no further delegation.

## Design notes

- **Normalization**: lowercase, collapse whitespace, strip surrounding ASCII
  + common Unicode punctuation; fingerprint = SHA-256 hex of the normalized
  UTF-8 statement.
- **Parsing** (deterministic, `utf-8-sig` per D12): case-insensitive H2
  `## Knowledge to record`; ``` / ~~~ fences ignored everywhere; section ends
  at the next H1/H2. Column-0 `-`/`*` bullets start candidates; indented
  lines continue them. Inline `[prefix]` categories map to stored categories
  (`fact→finding`, `constraint→invariant`, `architecture→decision`,
  `convention→specification`; real category names pass; default `finding`).
  `id:`/`category:`/`files:`/`statement:`/`rationale:` fields come from
  sub-bullets, or inline when the bullet starts with a recognized `key:`
  marker (values may span continuation lines; trailing prose commas stripped).
  Generated ids: `<handoff-stem-slug>.<index>` (1-based item position, stable
  under caps and skipped items). No section → 0 candidates, not an error.
- **propose_promotions**: read-only; works on `open_readonly`; one
  `search_index(..., limit=3, kind="record")` per candidate (FTS5 when the
  index exists, deterministic substring fallback otherwise; never creates
  `index.db`). Returns `{handoff, candidates, duplicates, actionable,
  truncated}`; candidates carry `duplicate_of` and `similar: [{id, score}]`.
- **apply_promotions**: create-only (`expected_revision=0`). Skips
  `duplicate_of` matches, repeated statements within the run, and **any
  already-existing id** — `skip_reason="protected"` for
  accepted/superseded/invalidated (D10), `"exists"` for other active statuses.
  This is a deliberate superset of the card's protected-only skip rule: with
  `expected_revision=0` an existing proposed id would raise `StaleWriteError`,
  and the plan forbids automatic merge, so existing ids are surfaced, never
  overwritten. Authorship follows `put_knowledge` (registered `session_id` or
  `author_kind="user"`); the CLI resolves `--session`/`AGENT_SYNC_SESSION`
  exactly like `knowledge put`. Returns the proposal dict plus `written` and
  per-candidate `written`/`skip_reason`.

## Tests (actual results)

- Required: `python -m pytest -n 0 tests/test_knowledge_promote.py tests/test_cli.py`
  → **111 passed** (46 promote + 65 CLI), 58.95s.
- Full suite `python -m pytest` (parallel default): **1707 passed, 17 skipped,
  3 failed** — all three are elapsed-time benchmarks in untouched modules:
  `test_installer.py::TestStartupSetup::test_cache_hit_is_fast_and_inert`,
  `test_hooks.py::test_hook_timings_with_5000_files`,
  `test_knowledge_graph.py::TestBenchmark::test_10k_records_build_under_100ms`.
  Re-run serially (`-n 0`): the installer and hooks benchmarks **pass**; the
  knowledge-graph benchmark still fails (318ms best-of-3 vs the 100ms
  assertion) — a pre-existing machine-speed issue in `knowledge_graph.py`,
  which this task did not modify (README already documents the
  timing-benchmark caveat).
- End-to-end smoke (temp project, real CLI): dry run wrote nothing; `--apply`
  wrote 2 proposed drafts with evidence; re-`--apply` wrote 0 (duplicates=2).

## Acceptance criteria check

1. **Pass** — extraction ignores fences, BOM-safe; exact normalized duplicates
   flagged (`duplicate_of`); similar records attached in both FTS5 and
   fallback modes; `test_never_writes` confirms no revision change and no
   `index.db` creation on a read-only open.
2. **Pass** — apply writes only non-duplicates as `proposed` with
   `evidence=[handoff rel]`; accepted/superseded/invalidated records untouched
   (revision and content asserted); `max_drafts` respected; second run writes
   0 records.
3. **Pass** — dry run by default (read-only open, schema check, never
   migrates); writes only with `--apply`; `--json` emits exactly one clean JSON
   document (subprocess tests parse it).
4. **Pass** — all 111 tests in the two required files pass.

## Limitations / unresolved issues

- The substring fallback in `knowledge_index` ANDs raw whitespace tokens, so
  a statement ending in `.` may not match the same sentence without it when
  no index exists; the card mandates querying with `candidate["statement"]`
  verbatim, so this was left as is (FTS5 mode tokenizes punctuation and is
  unaffected). Building the index (`agent-sync index`) gives the best recall.
- Inline `key:` parsing only triggers when the bullet *starts* with a
  recognized marker; a plain statement merely containing `id:` mid-sentence
  is never split. Field values from sub-bullets are single-line (a `files:`
  list spanning continuation lines is not merged).
- `files` values split on commas when present, otherwise whitespace;
  wrapping backticks/quotes and trailing `.,;` are stripped; absolute paths
  and `..` segments are dropped (never fatal).
- Statements are capped at the 4000-character storage limit; invalid explicit
  ids fall back to the generated slug id; unknown categories fall back to
  `finding`. All deterministic, all surfaced in the proposal for review.
- Pre-existing, out of scope: the `knowledge_graph` 10k-record build benchmark
  fails on this machine (see Tests). No architecture changes were needed;
  D36 as written matched the implementation.

## Knowledge to record

- id: `knowledge.promote.d36`, category: `decision`, statement:
  "TASK-050: knowledge promote is create-only and idempotent — apply skips
  exact normalized duplicates, repeated statements within a run, and every
  already-existing id (protected for accepted/superseded/invalidated, exists
  otherwise), so expected_revision=0 can never raise StaleWriteError or
  overwrite a record.", files: `src/agent_sync/knowledge_promote.py`.
- id: `knowledge.promote.parsing`, category: `specification`, statement:
  "TASK-050: handoff promotion parses the case-insensitive H2 'Knowledge to
  record' section ignoring code fences, reads utf-8-sig, maps prefix aliases
  fact/constraint/architecture/convention to finding/invariant/decision/
  specification, and generates ids as <handoff-stem-slug>.<1-based item
  position> stable under caps.", files: `src/agent_sync/knowledge_promote.py`.
