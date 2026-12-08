# TASK-025 — Empirical evaluation of knowledge graphs, agentic data structures, RAG, and embedding/decision models

**Status:** complete (read-only analysis). **Date:** 2026-12-08.
**Changed files:** none. **Tests:** none run in this session; outbound network and Python/SQLite probes were permission-denied. The last recorded baseline is TASK-014's full suite: **972 passed, 12 skipped** on the reviewed working tree (984 collected).
**Delegation:** none. **`agent-sync finish`:** reported as event 61.

The task specifies "output the full structured report directly in your final response", names no handoff file, and forbids modifying files. The report below is therefore the deliverable; no `Docs/Handoffs/TASK-025…` file was written. Section 12 records the handoff fields the delegating agent requested.

## 0. Method and evidence labels

Read in full: `Docs/Architecture.md`, `Docs/Handoffs/SEARCH-004-shared-context.md`, `Docs/Handoffs/TASK-014-roadmap-review.md`, `src/agent_sync/knowledge.py`, `context.py`, `db.py`, `scanner.py`; also `core.py`, `models.py`, `hooks.py`, `README.md`, `AgentSync_Project_Proposal.md`, `Docs/Handoffs/SEARCH-005-evaluation-and-reliability.md`, and `Docs/Handoffs/TASK-011C-web-hub-security-review.md` (F4).

Live public web research was **not possible** in this session: `WebSearch`, the Exa MCP tools, and outbound `curl` were denied by the permission mode. Evidence is therefore labelled:

- **[R]** repository-verified here by reading code, schema and docs.
- **[H]** already verified by prior handoffs in this repository with live web access (SEARCH-004 on 2026-12-07; SEARCH-005; TASK-014 on 2026-12-08).
- **[L]** canonical published literature cited from established knowledge; pages were not fetched this session. Numbers are as reported by those works and should be re-verified before being used as acceptance thresholds.
- **[I]** my inference or judgment, not a measured fact.

Caveats: no live coding-agent experiment, no AgentSync telemetry, and the checkout's knowledge store is empty (SEARCH-004 §1.3). Most AgentSync-specific gains below are **structural predictions from the code**, not observed production outcomes.

## 1. Bottom line

AgentSync is a **coordination and durable-memory layer**, not a coding agent. The coding agents it orchestrates (Claude Code, Codex, other providers) already own code search, grep, AST/LSP, file reading and, in some clients, repo maps. The valuable evolution is therefore **not a second code-understanding stack**; it is:

1. better **structured retrieval over AgentSync's own small, curated store** (scope, recency, status, explicit links), and
2. a **derived, read-only knowledge-record graph** over links the data model already stores.

Everything else — code AST/call graphs, injected repo maps, FTS5 as a hard requirement, dense embeddings, learned routers — either duplicates the client, breaks the stdlib-only/no-network/no-LLM contract, or has no measured benefit for this layer.

| # | Candidate | Verdict | Confidence |
|---|---|---|---|
| A1 | Code AST/call/dependency graph in the runtime | **Reject** | High |
| A2 | Knowledge-record graph (derived, read-only) | **Go (bounded)** | Medium-high |
| A3 | System/dependency graph from `systems.json` | **Defer** | Medium |
| B | RepoMap / injected repo overview | **Reject runtime/default**; defer only as optional out-of-band tool | High |
| C | FTS5 / BM25 for AgentSync's own store | **Defer** (conditional Go at measured scale) | Medium-high |
| D | Dense RAG / embeddings | **Reject runtime** | High |
| E | Learned decision/routing models | **Reject**; deterministic policy only | High |
| F1 | New episodic/working/semantic tiers | **Reject new storage**; document existing tiers + improve selection | High |
| F2 | Structured state machines | **Defer / Go-lite** (derived delegation lifecycle) | Medium |

The highest-value work is already identified in SEARCH-004: **scope/relevance-aware snapshot selection** and a **compaction-resistant durable card**. Those are the "retrieval" improvements that matter. They need no new dependency, no schema change and no model.

## 2. What AgentSync already has

This matters because several candidates are already implemented under another name.

| Memory tier | AgentSync mechanism | Evidence |
|---|---|---|
| Working memory | The 9,000-character `SessionStart` snapshot; 300-char items; 15-update cap. | `context.py:17–24`, `build_snapshot` at 226–388; D23 |
| Episodic memory | Append-only events with per-session cursors and `notified` bookkeeping. | D4, D6, D7, D21; `db.py:19–67`; `hooks.py:357, 390–408` |
| Semantic / durable memory | Append-only knowledge revisions; whole-record writes; stale-write rejection; user-only acceptance. | D16–D19; `db.py:99–136`; `knowledge.py` |
| Procedural memory | Task files, handoffs, skills, delegation briefs. | D25, D28; `context.format_task`; `delegate.py` |
| Coordination state | Sessions, slots, delegations, reports, reviews, change detection. | D15, D24–D29; `db.py`; `locks.py`; `review.py` |

**Existing graph edges already in the data model:** `contradicts`, `superseded_by`, `files`, `system`, `evidence`, event `invalidates`, event `changed_files` (`models.py:452–476`; `db.py:99–136`). D17 derives "disputed"; D18 derives review flags. `list_conflicts()` already pairs contradictions (`knowledge.py:460–477`), but the snapshot renders records singly (`context.py:72–89, 277–302`).

**Existing retrieval:** `list_knowledge()` orders by `knowledge_id` (`knowledge.py:49–55, 402–433`); `search_knowledge()` is a case-insensitive AND substring match over id/statement/system/rationale (`knowledge.py:436–457`); event/session history search is leading-wildcard `LIKE` (`core.py:625–632, 687–693`), flagged as F4 in TASK-011C (`TASK-011C:144–156`). There is **no FTS5, no embedding, and no source parsing**; `scanner.py` only hashes and compares (`scanner.py:1–9, 453–491, 528–563`).

**Constraints that decide the verdicts:** Python 3.11+ standard library only at runtime; no network or LLM calls in AgentSync (`README.md:3–12`; D24, D29); SQLite WAL with `BEGIN IMMEDIATE` and append-only triggers (D3–D5; `db.py:163–286`); multi-worktree shared database with per-worktree baselines (D2, D15); Windows and POSIX.

**The key distinction:** AgentSync's retrieval problem is *"which durable records and events should this session see?"*, not *"which source file implements this function?"* The latter belongs to the coding agent, which has tools for it and is already being paid to do it.

## 3. Candidate A — Knowledge / project graph

### A1. Code AST / call / dependency graph in the runtime — **Reject**

**What it would be:** parse the repository with tree-sitter or an AST, store a symbol/call/import graph, query it for localization or impact, and optionally inject a map into the session.

**Empirical evidence**

- **Aider RepoMap** is the mature example: tree-sitter parses files, a definitions/references graph is built, nodes are ranked (PageRank-style), and the map is fitted to a token budget (`aider.chat/docs/repomap.html`). It is a credible engineering design, but Aider publishes no controlled ablation isolating the repo map's effect; its public benchmark varies models and edit formats, not repo-map on/off. [V]
- **RepoGraph** (ICLR 2025, arXiv:2410.14684) builds a line-level repository graph and reports roughly a **33% relative improvement on SWE-bench** when plugged into SWE-agent. This is a **coding-agent localization gain** within a session, not a cross-session memory gain; construction uses tree-sitter and per-language parsing. [L/PR]
- **GraphCoder** (arXiv:2406.07003), **CodexGraph** (arXiv:2408.03910) and **LocAgent** (arXiv:2503.09089) similarly show graph-based code retrieval/localization can help repo-level coding. All require parsers/graph stores and target the coding agent. [L]
- **RepoBench** (ICLR 2024, arXiv:2306.03091) shows cross-file retrieval is genuinely hard; in-file context is the strongest signal, and lexical baselines are competitive. A call graph does not remove the retrieval problem; it changes its representation. [L/PR]
- **SWE-PolyBench** (arXiv:2504.08703) is a multi-language SWE-bench-style suite (Java, JavaScript, TypeScript, Python; F2P/P2P tests). A Python-only stdlib `ast` graph cannot generalize; per-language parsers are a large, permanent maintenance surface. [H]
- **SWE-bench / SWE-bench Verified** (arXiv:2310.06770; OpenAI 2024) and **SWE-Bench Pro** (1,865 tasks, 41 repositories; best public scores ~23% versus >70% on Verified) show end-to-end resolve rates are dominated by localization, editing and test feedback, not by how much repository context is preloaded. [H, SEARCH-005 §3.1]
- **Agentless** (arXiv:2407.01489) reached **27.3% on SWE-bench Lite at roughly $0.34 per issue** with a simple hierarchical grep/file/line localization pipeline. Simple lexical localization is a strong, cheap baseline. [L/PP]
- **AGENTS.md evidence** in SEARCH-004: LLM-generated context files gave **no general success gain** and **+20–23% inference cost**; developer-written files gave +2.4% (not significant); broad repository overviews were not helpful (Gloaguen et al., arXiv:2602.11988, as reported in SEARCH-004 §2.1). A generated repo map is the same artifact class. [H]
- **Context-rot / lost-in-the-middle evidence** in SEARCH-004: more input tokens can reduce effective attention, and the 9,000-character snapshot is already a scarce budget. A repo map would crowd out durable records. [H]

**Fit with AgentSync**

- **Stdlib-only:** fails for any general solution. `tree-sitter` is a native library with per-language grammars; stdlib `ast` covers Python only. No third-party parser may become a runtime dependency.
- **No network/LLM:** construction can be local, but the useful query surfaces often assume LLM-generated queries (CodexGraph) or LLM ranking. The deterministic part still needs a parser dependency.
- **Scanner purity:** `scanner.py` deliberately does not parse or import project code (`scanner.py:1–9`). Adding parsers changes the trust boundary (untrusted repository code and parser bugs) and the "pure scan" design.
- **Multi-worktree:** a code index must be per worktree and invalidated on every edit/checkout. Baselines are already per worktree (D15); a code graph adds high write amplification and stale-index risk.
- **Duplication:** delegated Claude Code and Codex sessions already have grep/glob/read and their own repo understanding. AgentSync would duplicate the client at the wrong layer.
- **Windows:** native wheels, spaces in paths, long paths, per-language grammar versions, optional-compile availability.

**Cost/complexity vs expected gain:** high complexity (parser + index + incremental updates + multi-language + tests), unproven gain for a coordination layer, high risk. **Reject for the runtime.** Defer only as an out-of-band developer tool: a **Python-only `ast` symbol index**, optional, never injected by default, only after a measured localization gap survives client tools and scoped records. Do not make it a runtime dependency.

### A2. Knowledge-record graph (derived, read-only) — **Go (bounded)**

**What it would be:** a pure projection over existing tables. Nodes: knowledge IDs, event IDs, file paths, systems. Edges: `contradicts` (symmetric), `superseded_by` (directed), record→file, record→system, event→record (`invalidates`), event→path (`changed_files`), and evidence references. No new tables, no stored truth, no LLM inference; edges come only from explicit fields.

**Empirical evidence**

- **GraphRAG** (arXiv:2404.16130) shows that an LLM-extracted entity graph plus community summaries improves *global* query-focused summarization on comprehensiveness and diversity versus vector RAG, but indexing requires many LLM calls. **LazyGraphRAG** (Microsoft Research, November 2024) defers LLM work to query time and reports indexing cost at **~0.1% of full GraphRAG**, comparable to vector RAG. The lesson is that graph retrieval is **query-type-dependent and cost-sensitive**; for a small, curated, explicitly linked store, the graph is cheap and useful. [L/V]
- **Zep/Graphiti** (arXiv:2501.13956) and **Mem0** (arXiv:2504.19413) use temporal knowledge graphs/vector stores and report gains on memory benchmarks (Zep reports DMR 94.8% vs MemGPT 93.4%; Mem0 reports ~26% relative improvement on LOCOMO, ~91% lower p95 latency, ~90% token savings). Both require LLM extraction and an external store — not portable under D24. [L/PP]
- SEARCH-004 found the concrete gaps: conflicts are shown per record, not as pairs (§1.2 #5); accepted-but-flagged records are labelled approved (#3); there is no age/provenance in the injected line (#4); scoped instructions are absent from selection (#7). D17/D18 already compute the links; the graph is a **presentation and query layer** over them. [H]
- No direct benchmark shows a graph view improves AgentSync outcomes. The case is engineering: existing edges + known comprehension gaps + low cost. Treat the expected gain as **medium**, not transformative. [I]

**Fit with AgentSync**

Excellent: pure SQL and in-memory traversal, deterministic, stdlib-only, no network/LLM, no schema change, works with the shared WAL database. **Multi-worktree caveat:** records' `files` paths are project-relative without worktree identity; render them as paths, never as content identity, and show event/session provenance where available. D18 already treats path matches as review flags, not proof.

**Cost/complexity vs expected gain**

One small module (~300–500 LOC) plus CLI/JSON and tests; no new storage; medium gain (conflict pairs, supersession chains, impact analysis for a path/system, "related records" for a task). Main risk: graph/UI creep. Keep it read-only and derived; no graph database, no automatic semantic edges.

**Verdict: Go, bounded.** Acceptance criteria:

- `knowledge graph --json` emits deterministic nodes/edges; no new tables; cycles, missing targets and inactive records are handled explicitly.
- The snapshot renders each contradiction pair once (`A ↔ B`) with both IDs and a one-line reason; a supersession chain shows `r1 → r2 → r3`; an impact query lists accepted records whose `files`/`system` match a path/system.
- A 10k-record synthetic store answers graph queries in bounded time (<100 ms target) with no duplicate IDs; every active record appears or is counted as omitted.
- Multi-worktree: two worktrees with the same relative path do not produce a false "same file" edge; provenance is shown.

### A3. System / dependency graph from `systems.json` — **Defer**

AgentSync has a `system` field and `.agent-sync/knowledge/systems.json`, which SEARCH-004 §1.3 reports as empty. A system dependency graph could help scope selection, but it requires users/agents to populate and maintain a schema, and there is no evidence yet that `system` is used. Defer until `system` is populated and a scope-selection experiment shows value. Do not parse code to infer systems.

## 4. Candidate B — RepoMap / AST

This overlaps A1; the distinct case is a token-budgeted repo map **injected into the session**, rather than a queryable graph.

**Empirical evidence**

- Aider-style repo maps use tree-sitter, a symbol/reference graph, ranking and a token budget (`aider.chat/docs/repomap.html`). [V]
- Evidence for benefit is indirect: RepoGraph and RepoBench show cross-file context matters; AGENTS.md/overview studies show broad generated context can add cost without success; Aider publishes no controlled repo-map ablation. [H/L]
- The strongest relevant evidence is that **simple grep/localization is competitive** (Agentless) and **broad repository overviews are not a free win** (SEARCH-004 §2.1). [H/L]

**Fit:** fails stdlib-only (tree-sitter), duplicates the coding agent, consumes the 9,000-character snapshot budget, goes stale on edits, and needs per-worktree indexing.

**Cost/complexity vs expected gain:** high / low-unproven for AgentSync.

**Verdict: Reject as a runtime/default injection.** Defer only as an optional, out-of-band, Python-only symbol map for debugging, never part of the snapshot. If AgentSync ever adds a coding-agent mode, revisit it as a client feature, not a memory feature.

## 5. Candidate C — FTS5 / BM25

**What it would be:** a SQLite FTS5 index over knowledge statements/rationale/IDs and event summary/details/references, with `bm25()` ranking and optionally the trigram tokenizer.

**Empirical evidence**

- SQLite FTS5 is part of SQLite when compiled with `SQLITE_ENABLE_FTS5`; Python's stdlib `sqlite3` exposes it only if the build includes it. It provides `bm25()` ranking, external-content tables, and `unicode61`/`trigram`/`porter` tokenizers (`sqlite.org/fts5.html`). [V]
- TASK-014's probe on this machine: CPython 3.13.2 / SQLite 3.45.3, FTS5 and JSON1 present, `CREATE VIRTUAL TABLE … USING fts5` succeeds; explicitly **not a guarantee** for every Python 3.11+ build (`TASK-014:83–86`). [R/H]
- Current search: `search_knowledge()` is substring AND over four fields (`knowledge.py:436–457`); event/session search is leading-wildcard `LIKE` (`core.py:625–632, 687–693`); TASK-011C F4 says the scan work is unbounded even though response size is bounded (`TASK-011C:144–156`); TASK-014 recommends FTS5 only with a feature check and LIKE fallback (`TASK-014:362–364`). [R/H]
- **Grep/AST versus dense retrieval:** **CoIR** (arXiv:2407.02883) finds BM25 a strong baseline across code retrieval tasks, with many dense models failing to beat it. **CodeRAG-Bench** (arXiv:2406.14497) finds retrieval helps code generation but models often fail to use retrieved context; retrieval quality is not the only bottleneck. **RepoBench-R** finds lexical retrieval competitive and cross-file retrieval hard. **CodeSearchNet** (arXiv:1909.09436) favored neural retrieval for docstring→code, but those queries are natural-language docstrings, not agent-style identifiers or paths. The lesson: **lexical first; do not assume embeddings win on code.** [L/PP]
- FTS5 does not understand code identifiers by default: `unicode61` splits on non-alphanumerics, so `buildSnapshot`, `build_snapshot` and `src/agent_sync` need pre-tokenization (camelCase, snake_case, path components) or trigram; trigram improves substring matching but increases index size. [V]
- Append-only tables make triggers simple (insert-only), but knowledge revisions need "current revision only" filtering; a persistent index must be updated on every write and rebuilt after import. [R]

**Fit with AgentSync**

Good **if available**, but conditional:

- Feature detection plus a LIKE fallback is mandatory; never make FTS5 a hard startup requirement.
- **Schema/environment problem:** a database created on an FTS5 build must still open and migrate on a non-FTS5 build. A virtual table in an ordered migration would fail. Options: a separate optional index database, a lazily created derived table recorded in metadata, or in-memory FTS per query (which loses the point). This is the main complexity.
- WAL: index writes add WAL traffic; keep them in the same transaction as the record/event; hub reads remain read-only snapshots (D29).
- Multi-worktree: event text is global; path fields are ambiguous across worktrees; search results should show session/event provenance, not claim a worktree.
- Windows: FTS5 build variance, Unicode/casefold tokenization, paths with spaces; tests needed.

**Cost/complexity vs expected gain:** small-to-medium implementation; low gain now (small store, bounded queries), medium at scale (>10k events, >2k records, p95 search >200 ms, or hub search complaints). Risk: environment-dependent schema and tokenizer quality.

**Verdict: Defer (conditional Go).** Trigger: a measured search-latency/scale threshold and acceptance of a best-effort index with fallback. If triggered, implement it for **hub/history and knowledge search**, not source-code search, and keep the LIKE path as the correctness fallback.

## 6. Candidate D — Dense RAG / embeddings

**Empirical evidence**

- General IR: hybrid lexical+dense is often best; dense alone is not universally better, especially for rare identifiers and entities. Code-specific evidence above (CoIR, CodeRAG-Bench, RepoBench, CodeSearchNet nuance) says **lexical is a strong baseline** and dense gains are task/model-dependent. [L]
- GraphRAG/Mem0/Zep show gains from LLM-built graphs and embeddings, but they rely on LLM extraction and external vector/graph stores. They are not evidence that a no-LLM, stdlib-only layer should ship embeddings. [L]
- Memory-tier systems (MemGPT/Letta, Mem0, Zep) require an LLM to decide what to page or extract; AgentSync forbids that at runtime. [L]
- Local embedding options: sentence-transformers/torch/onnx are native, large and platform-specific; `sqlite-vec` is a loadable C extension, not stdlib; pure-Python inference (e.g., static embeddings like model2vec) still needs bundled model weights/tokenizer, is slow without numpy, and has unproven code-retrieval quality. Model weights must be distributed (package size) or downloaded (network); both conflict with the current packaging and offline model. [V/I]
- **Security/trust:** embeddings are opaque; similarity can retrieve poisoned or stale records more effectively; D23's "injected text is data" and D10's user acceptance rely on visible provenance, which dense scores do not provide. [I]
- **Determinism/testability:** model/version drift changes rankings; index rebuilds are expensive; cross-worktree and cross-machine reproducibility is poor. [I]

**Fit with AgentSync:** poor. It violates stdlib-only (or requires a separately installed extra), introduces native dependencies and model artifacts, adds network/distribution/supply-chain surface, increases CPU/RAM and startup/index time, and weakens auditability. There is no measured AgentSync need; the store is small and structured.

**Cost/complexity vs expected gain:** high cost, unproven gain, high complexity. **Reject at runtime.** Defer only as an optional, **out-of-process**, separately installed tool that reads an exported store, is never imported by `agent_sync`, is never a default install, and only after a labelled offline evaluation shows a material recall/precision gain.

**Hybrid lexical+vector:** defer conditional on the above; not now. If embeddings ever become optional, hybrid is the right shape, but the runtime contract would already have changed.

## 7. Candidate E — Embedding or decision/routing models

### E1. Learned model routing — **Reject**

- **RouteLLM** (arXiv:2406.18665) reports **>2× cost reduction at ~95% of GPT-4 quality** using preference-trained routers; **FrugalGPT** (arXiv:2305.05176) reports up to **98% cost reduction** via cascades/ensembles. Both require training/preference data, a router model, and calls to multiple LLMs; they optimize cost/quality across models, not memory retrieval. [L/PP]
- AgentSync's model choice is explicit user configuration (`--model`, provider definitions, `max_sessions`; D24, D26, D28), with `list_models` exposing options. A learned router would need outcome labels AgentSync does not collect, a model call at runtime (forbidden), or a bundled ML model (non-stdlib). It would also reduce user control and auditability. [R/I]

**Cost/gain:** high / low for current use; risk of opaque decisions. **Reject.**

### E2. Learned relevance ranking for knowledge/context — **Reject now; defer after metrics**

SEARCH-004 recommends deterministic scope/recency/status ranking; no labels exist for a learned ranker; context selection is a small, explainable problem. A learned ranker adds a model dependency and opacity for unproven gain. Deterministic features already exist: path prefix, `system`, recency, status, review flags. **Reject now**; revisit only with a labelled corpus and a pure-Python, fixed-coefficient model if it demonstrably beats heuristics.

### E3. Deterministic routing/policy — **Go-lite / defer**

The real routing problems are admission, queue order, provider capacity, wait policy and model selection. These are rule-based: provider table, `max_sessions`, queue (TASK-013/017), wait cap (TASK-012/015). No model is needed. Implement deterministic policy and measure outcomes (TASK-014 Rank 5) before considering anything learned.

**Candidate E verdict: reject learned decision/routing models; go deterministic policy only.**

## 8. Candidate F — Other agentic data structures

### F1. Episodic / working / semantic / procedural memory tiers — **Reject new storage; go documentation + selection**

AgentSync already maps the standard tiers (Section 2). The literature supports the distinction, not a new storage layer for AgentSync:

- **MemGPT/Letta** (arXiv:2310.08560) uses OS-style paging between main context and external context; it is evaluated on document QA and multi-session chat and requires LLM function calls to manage memory. There is no coding-agent resolve-rate evidence. [L/PP]
- **Mem0/Zep** add LLM extraction plus vector/graph stores; **Generative Agents** (UIST 2023) uses recency/importance/relevance plus LLM reflections; **sleep-time compute** and **Auto-Dreamer** gains require an LLM consolidator (SEARCH-004 §2.2). [L/H]
- The gaps are selection, compaction retention, staleness and provenance (SEARCH-004 Improvements 1–3), not missing tiers.

**Verdict:** reject new tiers; document the existing mapping; implement deterministic selection and the compaction card; add an explicit promotion workflow (`knowledge put`) rather than auto-consolidation.

### F2. Structured state machines — **Defer / Go-lite (derived delegation lifecycle)**

Event sourcing is already a state machine: append-only events plus derived current state (D4, D17, D18); knowledge statuses are an enum with permissions (`models.py:465–476`; `knowledge.py:_check_permissions`).

The missing state machine is the **delegation/task lifecycle**: requested → admitted/queued → running → reported → reviewed → accepted/rejected/abandoned, with timeouts. TASK-013/017 design queue/lifecycle; TASK-014 Rank 3 proposes status/acceptance; the LIVE-QWEN/TASK-019 evidence shows stuck consoles and wait ambiguity, so explicit derived states would help observability. There is no controlled benchmark for agent state machines; this is reliability engineering, and the append-only log already gives an audit trail. Storing a second mutable state would violate the single-source-of-truth design.

**Cost/gain:** low-medium (derive from events/locks/reports/reviews; expose in hub/metrics); medium gain for reliability/debugging. **Defer** until completion status/acceptance lands, then implement derived transitions, not a new stored state machine. For knowledge statuses, keep the enum and add transition validation only if a concrete invalid transition is found.

## 9. Constraint-fit matrix

| Candidate | Stdlib-only | No network/LLM | WAL / append-only | Multi-worktree | Windows | Determinism | Verdict |
|---|---|---|---|---|---|---|---|
| Code AST/call graph | **Fails** (tree-sitter/native; stdlib `ast` Python-only) | OK locally, but graph query often LLM-driven | Extra index writes | Per-worktree index/invalidation | Native packing risk | Mostly deterministic | **Reject** |
| Knowledge-record graph | Passes (SQL/in-memory) | Passes | Read-only, no writes | Shared DB; path identity caveat | Passes | Deterministic | **Go** |
| System graph from `systems.json` | Passes | Passes | Read-only | Shared | Passes | Deterministic | **Defer** |
| RepoMap injection | **Fails** (tree-sitter) | Passes locally | N/A (context) | Per-worktree | Native packing | Deterministic but stale | **Reject runtime** |
| FTS5/BM25 | Conditional (build-dependent) | Passes | Extra index writes/triggers | Shared text; path ambiguity | Build variance | Deterministic | **Defer** |
| Dense embeddings | **Fails** (native/model deps) | **Fails** unless bundled; model distribution | Heavy index writes | Rebuild per worktree | Wheel/model packaging | Non-deterministic | **Reject** |
| Learned routing | **Fails** (ML runtime) | **Fails** (model calls) or bundled | N/A | N/A | Packaging | Opacity | **Reject** |
| Deterministic policy | Passes | Passes | Existing events | Existing | Passes | Deterministic | **Go-lite** |
| Derived state machine | Passes | Passes | Read-only derivation | Existing | Passes | Deterministic | **Defer/Go-lite** |

## 10. Cost/complexity vs expected gain

| Candidate | Evidence strength | Effort | Expected gain | Risk | Verdict / trigger |
|---|---|---|---|---|---|
| Knowledge-record graph | Medium (GraphRAG/Graphiti support graph value; no direct AgentSync benchmark) | S–M | Medium: conflict pairs, supersession, impact, related records | Graph/UI creep; path ambiguity | **Go (bounded)** |
| Code AST/call graph | Strong for coding agents (RepoGraph, RepoBench, SWE-PolyBench) but not for this layer | L | Low for AgentSync; duplicates client | Native deps, stale index, trust boundary | **Reject**; revisit only if AgentSync becomes a coding agent |
| RepoMap injection | Indirect; AGENTS.md evidence warns of cost without success | M–L | Low–unproven | Context bloat, staleness | **Reject runtime**; optional Python-only debug tool |
| FTS5/BM25 | Strong that lexical is a good baseline; FTS5 feasible but build-dependent | S–M | Low now; medium at scale | Environment-dependent schema; tokenizer tuning | **Defer**; trigger p95 >200 ms, >10k events, or hub complaints |
| Dense embeddings | Mixed; code lexical competitive; memory systems LLM-dependent | L | Unproven; likely negative for trust | Dependencies, packaging, non-determinism, opacity | **Reject runtime**; optional out-of-process only |
| Learned routing | Strong for LLM cost routing (RouteLLM/FrugalGPT), not for memory | L | Low for current user-driven model choice | No labels; model calls; opacity | **Reject**; deterministic policy first |
| New memory tiers | Strong tier distinction; LLM-managed paging | S (docs) / L (storage) | Low (already present) | Duplication | **Reject new storage**; document + select |
| State machine | Weak empirical; strong reliability rationale | S–M | Medium for delegation observability | Stored-state duplication | **Defer/Go-lite** after TASK-014 Rank 3 |
| Deterministic scope/recency selection | Strong structural gap (SEARCH-004) + retrieval evidence | M | **High**: every session; prevents starvation | Heuristic can hide global records | **Go** (SEARCH-004 Improvement 1) |

## 11. Recommended sequence and acceptance criteria

**Do first (measurement, no new data structures):**

1. **Build the missing measurement loop** (TASK-014 Rank 5): a read-only `metrics` view plus a small labelled offline corpus of 100 historical tasks/queries — which record should have been shown, which files changed, which records conflict, which search queries have expected hits. Report paired differences and confidence intervals, not a single aggregate score (SEARCH-005 §3.1). Without this, all "gain" claims are guesses.

**Then (the actual retrieval improvement):**

2. **Implement SEARCH-004 Improvement 1** — deterministic scope/relevance-aware selection using `files`, `system`, session cwd and recent tracked edits; status, recency and review flags; keep the 9,000-character cap; budget episodic updates separately from durable records; fix the notified accounting so the 15-update cap does not mark the whole revision as reviewed (`hooks.py:357`). This is the 80% of RAG value at 0% of the dependency cost.
3. **Implement SEARCH-004 Improvement 2** — a compaction-resistant durable card on `SessionStart(source="compact")`, ≤2,000 characters, containing only accepted decisions/invariants plus `constraints.md` and `open-questions.md`.
4. **Implement the derived knowledge-record graph (A2)** as a read-only projection used by conflict rendering, supersession chains, impact analysis and scope selection. No new tables, no LLM.
5. **Defer FTS5** until the measured trigger; if triggered, feature-check + LIKE fallback + identifier tokenization.
6. **Keep code graphs, repo maps, dense embeddings and learned routers out of the runtime.** Revisit only under the conditions below.
7. **When TASK-014 Rank 3 lands**, add derived delegation lifecycle states (F2).

**Acceptance tests for the Go items:**

- **Selection:** a 200-record fixture across `src/a`, `src/b` and global scope with cwd `src/a` includes every accepted global invariant, includes all relevant `src/a` accepted records that fit, excludes `src/b`-only records unless budget remains, stays ≤9,000 characters, is deterministic and has no duplicate IDs. Compare relevant-record inclusion against the current ID-order baseline.
- **Notified accounting:** 40 updates → 15 shown, and the other 25 are still returned by `get_unnotified_updates` for the same session.
- **Compaction card:** `source="compact"` yields a ≤2,000-character card containing only accepted decisions/invariants plus the two constraint files; `source="startup"` yields the full snapshot; no hypothesis/observed record appears in the card; a dropped compact output is recovered once on the next `UserPromptSubmit`.
- **Graph:** conflict pairs rendered once; supersession chain visible; impact query correct; 10k-record query bounded; multi-worktree path identity not overclaimed.
- **FTS5 (if triggered):** feature check returns a deterministic boolean; non-FTS5 builds still open the DB and use LIKE; identifier tokenization tests cover camelCase, snake_case, paths with spaces, non-ASCII and Windows separators; p95 search improves on the labelled corpus.

**Reopen conditions for Reject/Defer:**

- **Code graph/repo map:** AgentSync adds a coding-agent mode, or a stdlib/tree-sitter-free parser emerges, or a measured localization experiment shows a material resolve-rate gain with acceptable token and maintenance cost. Even then, likely a client feature.
- **Dense embeddings:** a bundled, pure-Python, deterministic, small model shows a material recall/precision gain on a labelled AgentSync corpus, with a packaging and security review; still optional and out-of-process.
- **Learned routing:** AgentSync collects outcome labels and multi-model cost becomes a demonstrated top problem; start with a rule table, not a model.
- **FTS5:** measured latency/scale threshold, and a schema strategy that does not make the database environment-dependent.
- **State machine:** completion status/acceptance (TASK-014 Rank 3) is implemented, or a concrete invalid transition is observed.

## 12. Limitations, unresolved issues and required handoff record

**Limitations**

- **No live web this session.** `WebSearch`, Exa MCP and outbound `curl` were denied. The [L] citations are canonical literature cited from established knowledge, not re-fetched pages; effect sizes and arXiv IDs should be re-verified before being used as thresholds.
- **No tests run.** Python/SQLite probes were permission-denied. The baseline is TASK-014's `972 passed, 12 skipped` (984 collected); the FTS5 probe on this machine (CPython 3.13.2 / SQLite 3.45.3) is from TASK-014, not re-run.
- **No live agent experiment and no telemetry.** The knowledge store is empty in this checkout, so selection starvation, compaction loss and graph value are structural predictions, not observed production failures.
- **Benchmark transfer is limited.** SWE-bench is Python-only; Verified is contaminated/saturating (SEARCH-005); SWE-PolyBench is multi-language but still benchmark-specific; none measures a coordination/memory layer's value.
- **Multi-worktree path identity is approximate.** Events and records do not carry a worktree column; `files` paths are project-relative. Any graph or FTS index must show provenance and must not claim cross-worktree file identity.
- **Windows-only execution.** POSIX behavior is reasoned from shared stdlib code and prior handoffs.
- **Task/handoff conflict.** The task says "output … directly in your final response" and "do NOT modify files", and names no handoff file; no `Docs/Handoffs/TASK-025…` file was written. This section is the handoff record.

**Unresolved issues for the architecture owner**

1. Should `system` be populated and given a schema (`systems.json`), or is `files`-based scope sufficient?
2. Should FTS5, if ever added, live in a separate optional index database to avoid environment-dependent schema migrations?
3. Should the delegation lifecycle be a derived projection of events/locks/reports, or a new event type (which would require D19/D25 changes)?
4. What labelled corpus and metrics should decide "retrieval is better" — record recall@budget, conflict misses, time-to-find, duplicate knowledge, delegation rework?
5. Do the clients already provide repo maps/AST tools (Aider, Claude Code, Codex) strongly enough that Candidate B is permanently redundant?
6. Is there a demonstrated search-latency problem now? No data exists; TASK-011C F4 is a bounded-response/unbounded-scan concern, not a measured user complaint.

**Changed files:** none.
**Tests:** none run this session; baseline from TASK-014.
**Delegation:** none.
**Finish:** `agent-sync finish` reported event 61.

## 13. Sources

**Repository (read this session):** `Docs/Architecture.md` (D1–D29); `src/agent_sync/{db,knowledge,context,scanner,core,models,hooks}.py`; `README.md`; `AgentSync_Project_Proposal.md:384–386, 599`; `Docs/Handoffs/SEARCH-004-shared-context.md`; `Docs/Handoffs/SEARCH-005-evaluation-and-reliability.md:150–216`; `Docs/Handoffs/TASK-014-roadmap-review.md:72–104, 362–364, 504–508`; `Docs/Handoffs/TASK-011C-web-hub-security-review.md:144–156`.

**Prior handoffs with live research:** SEARCH-004 (memory/context evidence, 2026-12-07); SEARCH-005 (SWE-bench, Verified, SWE-Bench Pro, SWE-PolyBench); TASK-014 (FTS5/JSON1 probe; no-embeddings recommendation).

**Literature cited [L] (not fetched this session):**

- Jimenez et al., *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*, ICLR 2024, arXiv:2310.06770.
- Liu et al., *RepoBench: Benchmarking Repository-Level Code Auto-Completion Systems*, ICLR 2024, arXiv:2306.03091.
- SWE-PolyBench, arXiv:2504.08703.
- Ouyang et al., *RepoGraph: Enhancing AI Software Engineering with Repository-level Code Graph*, ICLR 2025, arXiv:2410.14684.
- Edge et al., *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*, arXiv:2404.16130.
- Packer et al., *MemGPT: Towards LLMs as Operating Systems*, arXiv:2310.08560; Letta documentation.
- Chhikara et al., *Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory*, arXiv:2504.19413.
- Rasmussen et al., *Zep: A Temporal Knowledge Graph Architecture for Agent Memory*, arXiv:2501.13956.
- Xia et al., *Agentless: Demystifying LLM-based Software Engineering Agents*, arXiv:2407.01489.
- Yang et al., *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*, arXiv:2405.15793.
- *CodexGraph*, arXiv:2408.03910; *GraphCoder*, arXiv:2406.07003; *LocAgent*, arXiv:2503.09089.
- Husain et al., *CodeSearchNet Challenge*, arXiv:1909.09436.
- *CoIR: A Comprehensive Benchmark for Code Information Retrieval Models*, arXiv:2407.02883.
- *CodeRAG-Bench: Can Retrieval Augment Code Generation?*, arXiv:2406.14497.
- Ong et al., *RouteLLM: Learning to Route LLMs with Preference Data*, arXiv:2406.18665.
- Chen et al., *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance*, arXiv:2305.05176.
- Park et al., *Generative Agents: Interactive Simulacra of Human Behavior*, UIST 2023, arXiv:2304.03442.
- Liu et al., *Lost in the Middle: How Language Models Use Long Contexts*, TACL 2024, arXiv:2307.03172.
- Gloaguen et al., *Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?*, arXiv:2602.11988 (as reported in SEARCH-004).

**Vendor/specification [V]:** SQLite FTS5 documentation (`sqlite.org/fts5.html`); Aider repository-map documentation (`aider.chat/docs/repomap.html`); `sqlite-vec` (loadable C extension, not stdlib); Microsoft Research, *LazyGraphRAG* (November 2024); Claude Code hooks/memory documentation as cited in SEARCH-004/TASK-014.

---

**Final note:** the single most defensible conclusion is that AgentSync should **evolve its existing structured/lexical memory** — deterministic scope-and-recency selection, a compaction card, and a small derived knowledge graph — and **not** add a second code-understanding stack, vector database or learned router. The code and the external evidence point the same way; the runtime constraints make the decision easier, not harder.