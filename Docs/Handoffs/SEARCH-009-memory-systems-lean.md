# SEARCH-009 handoff: Knowledge maintenance — agent memory systems, consolidation, and the lean alternative

Task: `Docs/Tasks/SEARCH-009-memory-systems-lean.md`
Date: 2026-12-09
Status: complete (research only)
Changed files: `Docs/Handoffs/SEARCH-009-memory-systems-lean.md` (new). No source,
test, configuration, architecture, task, README, or other existing file was
modified.
Tests: none required by the task. Read-only checks and their actual results are
in section 7.
Web access: Exa MCP search and fetch worked throughout; no permission denials
and no failed lookups. Pages with no visible publication date are marked with
the access date (2026-12-09).

Source labels used below:

- **[PR]** peer-reviewed paper or conference proceedings.
- **[PP]** arXiv/preprint, not yet known to be peer-reviewed, or a vendor-authored
  paper. Treat effect sizes as provisional.
- **[V]** vendor documentation or vendor engineering guidance.
- **[O]** observational/industry report or benchmark report without peer review.
- **[C]** community convention/specification or project documentation.
- **[Opinion]** my judgment, inference, or design preference — not a source
  claim.
- **[Proposal]** a design I am proposing, not something that exists.

## Executive summary

1. **Every surveyed agent-memory system consolidates at write time, and almost
   all of them use an LLM to do it.** MemGPT/Letta self-edit context blocks and
   recursively summarize evicted messages; Letta's sleep-time agents rewrite
   memory in the background; Mem0 extracts facts and, in its 2025 design, asks an
   LLM to ADD/UPDATE/DELETE/NOOP each candidate; A-MEM asks an LLM to write
   notes, links and evolutions; Cognee asks an LLM to extract a graph and
   optionally reviews conflicts; Zep asks an LLM to invalidate contradicting
   graph edges; Generative Agents ask an LLM for importance scores and
   reflections. The deterministic exceptions are narrow: Mem0's 2026 docs use
   hash-based exact dedup before embedding, and Cognee derives entity IDs from
   normalized names (UUID5) or declared identity fields. AgentSync's "no
   outbound network or LLM calls" rule therefore rules out copying the main
   mechanism. The deterministic analogue is explicit links plus human
   adjudication, which is the direction this report pushes.

2. **The empirical case for elaborate memory is weaker than the marketing.**
   On MemoryAgentBench (ICLR 2026), a plain BM25 retrieval agent beat every
   commercial memory system on most tasks and built its "memory" orders of
   magnitude faster; every system, including BM25, scored at most 6% on
   multi-hop conflict resolution [S27]. Mem0's own LoCoMo table shows
   full-context answering scoring higher than Mem0 (72.90 vs 66.88 LLM-judge
   points), so Mem0's headline 26% is relative to OpenAI's memory, not to full
   context [S6]. Zep's re-run of Deep Memory Retrieval found full conversation
   at 94.4% and MemGPT at 93.4% — the benchmark is saturated by a 60-message
   history that fits in context [S30]. Memory systems buy token and latency
   savings at scale, not accuracy on small histories.

3. **Human-written, specific context files are the only context-file
   intervention with a positive signal.** Across four studies, developer-written
   AGENTS.md/CLAUDE.md files improved task resolution by about 2.4% (not
   statistically significant, p=0.21) and beat LLM-generated files
   (p=0.038), while LLM-generated files added over 20% inference cost with no
   general success gain; repository overviews were specifically unhelpful
   [S22]. A 15,549-PR observational study found 27.7% of projects improved
   merge rate by at least 20% and 26.35% worsened by at least 20% [S24]. A
   paired efficiency study found 28.6% lower median runtime and 16.6% fewer
   output tokens with AGENTS.md, but did not measure correctness [S21]. The
   practical rule is: promote a few specific, verified, scoped, human-approved
   facts; do not auto-generate broad overviews.

4. **AgentSync's current problem is the write and read paths, not the record
   schema.** On 2026-12-09 this checkout's database contained **0 knowledge
   records, 0 revisions and 67 events**, while `Docs/` contained **70 handoffs
   and 75 task files**. The project's durable memory is being written as
   Markdown files that `knowledge search` cannot see. In addition,
   `search_knowledge` is an unranked Python substring scan over four fields
   (`knowledge.py:436-457`), the SessionStart snapshot injects
   `list_knowledge()` rather than a query result (`core.py:1005-1016`), there
   is no cross-record dedup or merge, and there is no forgetting except the
   9,000-character snapshot budget (`context.py:30`).

5. **The lean design that captures most of the benefit is: one SQLite FTS5
   index, a small human-promoted core card, and a review queue for
   duplicate/merge proposals.** Ranked proposals below: (1) FTS5 recall over
   records and project Markdown, with BM25 ranking and a deterministic query
   recipe for the snapshot; (2) handoff-to-draft promotion plus deterministic
   fingerprints and user-applied merge proposals; (3) a curated `CORE.md` card
   with age/change demotion — "forget by not injecting, never delete". Each
   proposal has schema, migration and deterministic tests.

6. **Do not copy the memory systems' consolidation machinery.** No runtime LLM
   or embedding calls, no vector database, no graph database, no
   auto-generated repository overviews, no silent deletion, and no
   LLM-mediated contradiction resolution. The evidence says these do not pay
   for themselves at AgentSync's scale and cannot be audited under its
   constraints. The rest of this report states where that claim is strong and
   where it is only an inference.

## 1. How the current AgentSync design fails on staleness and collisions

This section is grounded in the working tree at `07a2865` plus the uncommitted
task cards, read on 2026-12-09. Line numbers are from the files as read. The
architecture references are to `Docs/Architecture.md` (D1-D33).

### 1.1 Measured starting point

A read-only query of `.agent-sync/runtime/state.db` returned:

| Table | Count |
| --- | --- |
| distinct `knowledge_id` in `knowledge_revisions` | 0 |
| rows in `knowledge_revisions` | 0 |
| rows in `events` | 67 |

The filesystem contained:

| Location | Count |
| --- | --- |
| `Docs/Handoffs/` | 70 files |
| `Docs/Tasks/` | 75 files |
| `Docs/Plans/` | 2 files |
| `.agent-sync/knowledge/` | 4 files (`project.md`, `constraints.md`, `open-questions.md`, `systems.json`) |

[Evidence: O — my own read-only measurement, 2026-12-09.] The database may have
been recreated at some point, so this is a snapshot, not a longitudinal study.
But it is the state a new session sees: the dedicated knowledge layer is empty
while the project's real durable memory is in files the knowledge layer never
reads. That is a write-path failure, not a schema failure.

### 1.2 No consolidation and no cross-record dedup

`put_knowledge` writes one whole record as a new revision and checks only the
`expected_revision` of *that same* `knowledge_id` (`knowledge.py:242-378`; the
stale check is at `knowledge.py:300-310`). It never compares the new statement
with any other record. Record IDs are supplied by the caller and validated only
for shape — lowercase dotted segments of `[a-z0-9_-]+`
(`models.py:498-509`) — so two agents describing the same fact under
`arch.parser` and `parser.architecture` create two unrelated records forever.

There is no merge operation. `superseded_by` is a one-way pointer
(`models.py:600-613`): the superseding record must restate the content, and the
old record's evidence, rationale and files are not carried forward
automatically. `_check_references` only verifies that the target exists and is
active (`knowledge.py:225-239`); it does not check semantic equivalence or
overlap. `search_knowledge` is the only similarity-adjacent function, and it is
a substring scan, not a duplicate detector
(`knowledge.py:436-457`).

[Evidence: code reading.] [Opinion: at 70 handoffs and 0 records the immediate
problem is that nobody writes records, but once agents do write them, the
absence of a merge path guarantees parallel near-duplicates. The two failures
compound: the cheapest way to "fix" a bad record is to create another one.]

### 1.3 Contradiction is declared, never detected

`disputed` is derived from the stored `contradicts` list of an active record
(`knowledge.py:125-170`). `_check_references` validates that each named target
exists (`knowledge.py:225-239`). Nothing inspects the *statement* of a record to
find a contradiction with another statement. If an agent creates a record that
conflicts with an existing one but does not know the other record's ID, no
conflict exists as far as AgentSync is concerned. `list_conflicts` returns only
explicit pairs (`knowledge.py:460-477`).

This is a deliberate trust choice (D17: disagreement must not strip an accepted
decision), and it works as designed. The gap is that the *detection* half is
manual. The snapshot can show both records only if both fit the 9,000-character
budget; otherwise one may be omitted with only an aggregate omission count
(`context.py:360-364`). An agent can therefore see a record and its unmarked
contradiction in the same store while being shown only one of them.

[Evidence: code reading; D17.] [Opinion: for a cooperative local system, the
right fix is not semantic contradiction detection by an LLM. It is a cheap
"possible duplicate / possible conflict" candidate list that a human or the
contradicting agent can act on. Proposal 2 sketches that.]

### 1.4 Retrieval is unranked and is not used for injection

`search_knowledge` (`knowledge.py:436-457`) does the following:

1. loads every current revision (`_current_rows`, `knowledge.py:101-103`);
2. casefolds the query and splits on whitespace;
3. checks `term in haystack` over only `knowledge_id`, `statement`, `system`
   and `rationale`;
4. returns matches in `knowledge_id` order.

It does not search `evidence`, `files` or `contradicts`. It has no stemming, no
phrase or prefix matching, no field weighting, no BM25, no index and no limit.
The CLI exposes it as `agent-sync knowledge search` with an optional `--all`
but no `--limit` (`cli.py:338-345`). On a large store a broad query prints
hundreds of lines in alphabetical order; the record that matters can be last.

More importantly, the SessionStart snapshot does not use search at all.
`snapshot_data` builds `records` from `list_knowledge()` — all active records —
and passes them to `context.build_snapshot` (`core.py:1005-1016`). The formatter
then spends a fixed 9,000-character budget (`context.py:30`) on that list,
ordering accepted records by global scope, then scope match, then recency
(`context.py:570-608`), and ordering the remaining active records by scope and
recency. Records beyond the budget are dropped, and the only fallback is one
line saying N items were omitted and to run `agent-sync knowledge list --all`
(`context.py:360-364`). The effective memory is therefore a budgeted subset of
the whole store, not a retrieval result for the current task.

There is no FTS table anywhere in the schema; `db.py:99-136` defines
`knowledge_revisions` with a composite primary key, two append-only triggers and
one index on `event_id`. Nothing else indexes text.

[Evidence: code reading.] [Opinion: this is the highest-value, lowest-risk fix.
It does not change record semantics, and it directly addresses the observed
0-records/70-handoffs gap by letting agents search what already exists.]

### 1.5 No forgetting, only a character budget

The only statuses that leave the active set are `superseded` and `invalidated`
(`models.py:475`). `list_knowledge` returns every active record
(`knowledge.py:402-433`). There is no TTL, no last-confirmed time, no access
count, no age-based demotion and no confidence decay. A year-old accepted
framework decision competes on equal terms with yesterday's implementation note.

The event log is append-only (D4) and has no retention or compaction. Every
knowledge read recomputes `_Derived`, which scans events newer than the oldest
current revision for `invalidates` and `changed_files`
(`knowledge.py:138-148`). With 67 events this is trivial; with 10^5 it is the
dominant cost of every `get`, `list` and `search`.

[Evidence: code reading; D4.] [Opinion: AgentSync should never delete knowledge,
but it should stop injecting most of it. "Forgetting" should mean lowering
injection priority and raising a review flag, not destroying provenance. The
one system in the survey that deletes by default (Cognee's `forget()`) has an
explicit destructive warning; the systems with the best retention stories
(Mem0 2026, Zep) keep history and invalidate rather than delete.]

### 1.6 Agents cannot consolidate, so they create more records

`_PROTECTED_STATUSES` is `{accepted, superseded, invalidated}` and
`_check_permissions` rejects any non-user write to a record currently in one of
those statuses (`knowledge.py:39`, `knowledge.py:187-223`). Agents also cannot
set `accepted` or create a record as `verified` outside the self-verification
rules. That is correct for trust (D10).

But an agent *can* supersede or invalidate a non-protected record: the status
rules in `validate_knowledge` allow `superseded` with an active
`superseded_by` target and `invalidated` with a rationale
(`models.py:600-622`), and `_check_permissions` does not block those statuses
when the current record is not protected. So the exact failure is narrower than
"agents cannot consolidate": **agents cannot revise or merge the accepted
layer**, which is the layer that matters most. The workaround is to create a new
record, which is precisely how duplicate records are born. There is no
proposal object, no merge request and no "I think this accepted record is stale"
command; the closest available action is to create a contradictory hypothesis
record, which D17 then shows as `disputed` but cannot resolve.

[Evidence: code reading; D10, D17.] [Opinion: the user-only rule is right. What
is missing is a low-friction, reviewable proposal so agents can do the work of
noticing and drafting without doing the act of accepting.]

### 1.7 Handoffs and plans drift from records

`agent-sync finish` publishes `task_completed` with an optional
`handoff:<relative path>` reference (D25). The handoff content is not indexed,
not extracted and not linked to records; it is a file on disk and a path string
on an event. The snapshot injects only `project.md`, `constraints.md` and
`open-questions.md` from `.agent-sync/knowledge/`
(`hooks.py:195-200`; `context.py:631-634`). Handoffs under `Docs/Handoffs/` and
plans under `Docs/Plans/` are never injected and never searchable through
`agent-sync knowledge search`.

With 70 handoffs already in the tree, this is the main lost-knowledge mechanism:
a later agent receives the new task card and the active records, not the prior
findings that were written down in a handoff. It can rediscover the same facts,
or contradict them without knowing they exist. The export file
`.agent-sync/export/records.json` does not help: it is explicitly not read
automatically (D16), and with 0 records it exports nothing.

[Evidence: code reading; D16, D25.] [Opinion: the handoff is already the
project's de facto durable memory format. A design that does not index it is
fighting the workflow instead of using it.]

### 1.8 Multi-worktree path identity

All worktrees share one database (D2), so a record created in branch A is
immediately visible in branch B. But a record's `files` are project-relative
paths with no worktree or content-hash column. `knowledge_graph.py:16-19`
states the consequence explicitly: a path node is a path identity, not a
content identity, and a path match is a review signal, not proof that the same
content changed. D18 then marks a record `files_changed` when any event in *any*
worktree changes a matching path (`knowledge.py:136-148`, `162-167`). A
formatting-only edit in branch A can flag an accepted record in branch B; a
semantic change in a file not listed in `files` does not flag it at all. The
flag is both noisy and incomplete.

[Evidence: code reading; D2, D15, D18; `knowledge_graph.py:16-19`.]
[Opinion: cross-worktree knowledge is the hardest case in this repository. The
lean answer is to keep path matching as a heuristic and make the human review
step explicit, not to pretend a path is a content identity.]

### 1.9 Failure summary

| Failure | Code | Effect |
| --- | --- | --- |
| No cross-record dedup | `knowledge.py:242-378` | Duplicate statements under different IDs accumulate |
| No merge | `knowledge.py:225-239`; `models.py:600-613` | Consolidation requires restating the whole record; evidence is not carried forward |
| Contradiction only explicit | `knowledge.py:125-170`, `460-477` | Undeclared conflicts are invisible; `disputed` depends on authorship memory |
| Search unranked and partial | `knowledge.py:436-457` | No index, no ranking, does not search evidence/files, returns ID order |
| Snapshot not retrieval-driven | `core.py:1005-1016`; `context.py:507-769` | 9,000-character arbitrary subset; omissions are aggregate |
| No forgetting/demotion | `models.py:475`; `knowledge.py:402-433` | Old and new records compete equally; only the budget removes anything |
| Agents blocked from accepted layer | `knowledge.py:39`, `187-223` | No agent-side consolidation path; create-another-record is the workaround |
| Handoffs unindexed | `hooks.py:195-200`; D25 | 70 handoffs invisible to search and snapshot |
| Path identity vs content | `knowledge_graph.py:16-19`; D18 | Cross-worktree flags are noisy and incomplete |
| Free-text `system` | `models.py:575-579`; `core.py:53` | `.agent-sync/knowledge/systems.json` is created but no code in `src/agent_sync` reads it, so vocabulary drifts |

## 2. What the memory-systems evidence shows

### 2.1 Consolidation, forgetting, dedup and contradiction: the systems compared

| System | Consolidation mechanism | Forgetting | Dedup | Contradiction | Runtime dependency |
| --- | --- | --- | --- | --- | --- |
| MemGPT / Letta | LLM self-edits a fixed-size working-context block; FIFO eviction with recursive summarization; sleep-time agents rewrite blocks asynchronously [S1][S2][S3][S4] | Eviction + summary; recall and archival storage retain history [S1] | LLM edits blocks; no content hash or shingle comparison [S1][S2] | No explicit mechanism; agent judgment [S1] | LLM function calling; specialized GPT-4 was needed for reasonable performance [S1] |
| Mem0 (2025 paper) | LLM extracts facts; update phase retrieves top-10 similar and asks an LLM to ADD/UPDATE/DELETE/NOOP [S6] | DELETE on contradiction; no TTL [S6] | Vector similarity + LLM decision [S6] | LLM chooses DELETE or UPDATE [S6] | LLM + vector database [S6] |
| Mem0 (2026 docs) | ADD-only extraction; hash-based exact dedup; temporal metadata; graph on the managed platform [S7][S9] | Nothing overwritten or deleted by default; explicit update/delete only [S7] | Hash-based exact dedup, then embedding [S7] | Old and new facts survive; the docs call knowledge update the hardest category [S8] | LLM + vector database; managed platform numbers use proprietary optimizations [S8][S9] |
| A-MEM | LLM writes keywords, tags and context for each note; top-k embedding links; LLM evolves neighbours [S10] | None described [S10] | None explicit; links are semantic, not dedup [S10] | None described [S10] | LLM + embeddings [S10] |
| Generative Agents | Importance-scored observations; periodic reflection trees when importance sum exceeds 150 [S11] | None; the memory stream grows; retrieval recency decays at 0.995 [S11] | None | None | LLM + embeddings [S11] |
| Cognee | ECL: LLM extracts entities/relations, chunks, summaries; three stores (relational, vector, graph) [S12][S13] | `forget()` deletes nodes by document ownership; entity dedup is explicitly destructive [S13][S14] | Name-derived UUID5 or declared identity fields; optional destructive `consolidate_entities` [S14][S15] | `review_conflicts` stage of `improve`, opt-in in 1.6.5 and earlier, default later [S12] | LLM + graph + vector + relational stores [S13] |
| Zep / Graphiti | LLM extracts entities and edges; bi-temporal edges; new edges invalidate contradicting old edges [S30] | Edges are invalidated, not deleted; episodes are kept [S30] | Entity resolution during extraction [S30] | LLM compares new edges with related existing edges; invalidates on temporal overlap [S30] | LLM + graph database [S30] |
| Claude Code memory / AGENTS.md | Humans or agents write Markdown; CLAUDE.md hierarchy and imports; auto memory keeps a MEMORY.md index plus topic files; root CLAUDE.md is re-read after compaction [S16][S17][S20] | Humans/agents edit; the index is pruned to 200 lines or 25 KB; no automatic deletion [S16] | Humans/agents; closest file wins [S16][S20] | Humans/agents; no detector [S16][S20] | None beyond the harness reading files [S16] |

Three patterns are consistent across the table:

- **Consolidation is an LLM operation at write time.** The systems do not have a
  deterministic consolidation rule that a stdlib-only project could copy.
  MemGPT/Letta and Mem0 even moved *toward* background LLM work (sleep-time
  agents) or *away* from LLM deletion (Mem0 2026 ADD-only), not toward a simple
  deterministic algorithm.
- **Forgetting is rare, and deletion is rarer.** MemGPT keeps recall/archival;
  Mem0 2026 keeps both old and new; Zep invalidates but keeps; Claude Code
  prunes the injected index. Cognee's `forget()` is the exception and is
  explicitly destructive. "Stop injecting" is the common mechanism.
- **Dedup has a deterministic half.** Mem0 hashes; Cognee derives UUID5 from
  normalized names or declared identity fields. Neither claims that the
  deterministic half solves semantic duplication; both add embeddings or an LLM
  for that. This is the part AgentSync can adopt without violating its
  constraints.

[Evidence: the sources cited in each row.] [Opinion: the closest architectural
analogue for AgentSync is not MemGPT or Mem0; it is Claude Code's file-based
memory plus a search index — a small always-loaded layer and a larger
on-demand layer, with humans deciding what gets promoted.]

### 2.2 Empirical evaluations

**LongMemEval (ICLR 2025) [PR].** 500 curated questions embedded in histories of
about 115k tokens (LongMemEval-S) or 500 sessions / about 1.5M tokens
(LongMemEval-M), covering information extraction, multi-session reasoning,
knowledge updates, temporal reasoning and abstention. Long-context LLMs showed a
30-60% performance drop on LongMemEval-S compared with an oracle that sees only
the evidence sessions. In a 97-question human evaluation, ChatGPT with GPT-4o
scored 0.577 and Coze with GPT-4o 0.330, versus 0.918 for offline reading of
the same history; the paper reports that ChatGPT tended to overwrite crucial
information as sessions accumulated, while Coze often failed to record
indirectly provided information. The LLM judge agreed with human experts more
than 97% of the time. Caveats: synthetic histories, QA accuracy only, no cost
or latency measurement [S25].

**LoCoMo and Mem0 (2025) [PP, vendor authors].** LoCoMo has 10 long
conversations of about 600 dialogues / 26k tokens each and about 200 questions
per conversation. Mem0 reports an LLM-judge score of 66.88 versus 52.90 for
OpenAI's memory (the source of the "26% relative improvement" headline), with
91% lower p95 latency and more than 90% token savings versus full context. But
the same table shows full-context answering at **72.90**, Mem0 with graph
memory at 68.44 and A-MEM at 48.38. Mem0 wins on cost and latency, not on
accuracy against simply reading the 26k-token conversation. The paper runs the
judge 10 times and reports ±1 standard deviation; the authors are Mem0
employees [S6].

**MemoryAgentBench (ICLR 2026) [PR].** The benchmark defines four competencies
— accurate retrieval, test-time learning, long-range understanding and conflict
resolution — and evaluates long-context agents, RAG agents (including a simple
BM25 agent) and agentic memory agents. Its FactConsolidation split has 100
single-hop and 100 multi-hop questions over 32K, 64K and 262K-token histories
built from counterfactual edit pairs. Selected results from Table 2
(GPT-4o-mini backbone for all RAG and commercial memory agents):

| Agent | RULER-QA | NIAH-MQ | LongMemEval-S* | FactCon-SH | FactCon-MH |
| --- | --- | --- | --- | --- | --- |
| BM25 (simple RAG) | 61.0 | 100.0 | 45.3 | 56.0 | 3.0 |
| Mem0 | 28.0 | 4.8 | 36.0 | 18.0 | 2.0 |
| Cognee | 33.5 | 4.0 | 29.3 | 28.0 | 3.0 |
| MemGPT | 39.5 | 8.8 | 32.0 | 28.0 | 3.0 |
| GraphRAG | 47.0 | 38.3 | 35.0 | 14.0 | 2.0 |
| HippoRAG-v2 | 71.0 | 67.5 | 50.7 | 54.0 | 5.0 |
| GPT-4o-mini (long context) | 53.5 | 22.8 | 30.7 | 45.0 | 5.0 |

The paper's own summary: all methods fail on multi-hop conflict resolution
(at most 6% accuracy); only long-context agents do reasonably on single-hop
conflict. Commercial memory agents are weak on dense informational content
because extraction discards too much, and they are weak on global understanding
because retrieval returns only part of the history. Memory construction latency
in the appendix is 0.11 s for BM25, 8,309 s for Cognee and 14,644 s for Mem0 at
the 512-token chunk setting — the commercial systems are paying for LLM calls
[PR: the benchmark; the latency table is in the same paper]. Caveats: the tasks
are deliberately dense and retrieval-heavy, the backbone is one model, and
Mem0's strength on LoCoMo's lower-density conversations is real. The result is
"match the retrieval method to the data", not "BM25 always wins" [S27].

**Zep / Deep Memory Retrieval (2025) [PP, vendor authors].** DMR has 500
multi-session conversations of five sessions and up to 12 messages each — 60
messages, which fits in a modern context window. Zep reports 94.8% (GPT-4
Turbo) and 98.2% (GPT-4o-mini), versus MemGPT's 93.4% and a full-conversation
baseline of 94.4% (GPT-4 Turbo) / 98.0% (GPT-4o-mini). On LongMemEval-S, Zep
reports 71.2% versus 60.2% for full context with GPT-4o, while reading 1.6k
tokens instead of 115k and answering in 2.58 s instead of 28.9 s. These are
real advantages at long horizons, but the DMR comparison is saturated and the
authors say so [S30].

**MemoryBank (AAAI 2024) [PR].** The clearest explicit forgetting model in the
survey: retention `R = exp(-t/S)`, where memory strength `S` increases by 1 and
`t` resets when an item is recalled, inspired by Ebbinghaus. The paper calls it
"an exploratory and highly simplified memory updating model". Evaluation is 10
days of ChatGPT-simulated conversations with 15 virtual users and 194
hand-written probing questions; there are no statistical tests against
alternative mechanisms. It is a good idea sketch, not evidence that decay
improves real task performance [S29].

**Generative Agents (CHI 2023) [PR].** The memory stream stores observations
with timestamps; retrieval scores recency (exponential decay 0.995),
importance (LLM rating 1-10) and relevance (embedding cosine), all normalized
and summed; reflections are generated when the importance sum exceeds 150.
The full architecture was rated more believable than ablations (mean 29.89 vs
26.88 without reflection and 21.21 without memory/planning/reflection; Cohen's
d=8.16 versus the no-memory condition). The evaluation measures believability,
not factual correctness, and the paper documents retrieval failures where an
agent recalled a plan but not the event that made the plan relevant [S11].

**A-MEM (NeurIPS 2025) [PR].** Each memory note is an LLM-written structure
(content, timestamp, keywords, tags, contextual description, links) with an
embedding; new notes link to top-k similar notes and an LLM evolves the
neighbours' context. On LoCoMo, A-MEM reports F1 27.02 multi-hop, 45.85
temporal, 12.14 open-domain, 44.65 single-hop and 50.03 adversarial, at 2,520
tokens per answer, versus MemGPT's 26.65 / 25.52 / 9.15 / 41.04 / 43.29 at
16,977 tokens. The ablation drops multi-hop F1 to 9.65 without link generation
and evolution. Caveats: the main table uses F1/BLEU rather than an LLM judge;
every note, link and evolution is an LLM call; the paper does not evaluate
hallucinated links, forgetting, duplicates or contradictions [S10].

**Sleep-time compute (2025) [PP].** Letta's paper has a background model
pre-process a context before queries arrive. It reports about 5x less test-time
compute for the same accuracy on Stateful GSM-Symbolic and Stateful AIME, up to
13% and 18% accuracy gains when scaling sleep-time compute, and a 2.5x average
cost reduction when amortized across related queries; on a SWE-Features case
study it reports up to about 1.5x fewer test-time tokens at low budgets. The
paper's own limitation is decisive for AgentSync: the technique works when the
user's queries are predictable from the context, and it requires an LLM to do
the offline reasoning [S4][S5].

**LongMemEval-V2 (2026) [PP].** The benchmark moved from user chat history to
agent experience in web environments: 451 questions over up to 500 trajectories
and 115M tokens, with five abilities (static state recall, dynamic state
tracking, workflow knowledge, environment gotchas, premise awareness). The
best method, a coding agent that stores trajectories as files and searches them
in a sandbox, reached 72.5% versus 48.5% for the strongest RAG baseline and
69.3% for an off-the-shelf coding agent, but at 108-140 s latency. This is
evidence for file-based, agent-driven retrieval at very large scale; it is not
a coding-repository knowledge benchmark, and its latency is far outside
AgentSync's hook budget [S26].

**Synthesis.** Three results recur:

- On histories that fit in context, full-context answering is competitive or
  better than a memory system (Mem0's own LoCoMo table; Zep's DMR full-context
  baseline). Memory systems win on tokens and latency, and on histories that do
  not fit.
- On dense, identifier-heavy retrieval, lexical BM25 is a strong baseline and
  often beats extraction-based memory (MemoryAgentBench; BEIR's out-of-domain
  results [S31]).
- On contradiction, every surveyed system is weak. The systems either ask an
  LLM to delete/invalidate at write time (Mem0 2025, Zep, Cognee's optional
  stage) or keep both facts and rely on retrieval (Mem0 2026). MemoryAgentBench
  measures at most 6% multi-hop accuracy. A separate 2026 preprint re-reads
  MemoryAgentBench's conflict split and reports that a frozen deterministic
  "newest statement about a fact wins" rule answers 80.25% of the 800 questions
  (74.5% on held-out lists), better than the memory agents' published
  aggregates on the items the rule solves [PP: single analysis, not
  peer-reviewed; treat as a strong signal, not settled evidence] [S28]. For
  AgentSync this is the most important result: explicit last-write/human
  adjudication is not a compromise; it is competitive with the elaborate
  alternatives on the one competency they all fail.

### 2.3 Claude Code memory and AGENTS.md practice

Claude Code is the closest existing implementation of the lean design:

- **CLAUDE.md is a hierarchy, not a database.** Managed policy, user,
  project and local files are concatenated; files in parent directories load at
  launch, subdirectory files load on demand when Claude reads or edits a file
  there; imports resolve recursively to four hops. Content is ordered from the
  highest directory down, so the closest instructions are read last [S16].
- **Auto memory is an index plus topic files.** `MEMORY.md` is loaded up to 200
  lines or 25 KB; individual topic files are read on demand. Claude Code
  reminds the model to keep the index short, move detail into topic files, and
  "merge or drop stale entries". The index is machine-local [S16].
- **Compaction behavior is explicit.** Project-root CLAUDE.md and auto memory
  are re-injected from disk after compaction; nested CLAUDE.md files and
  path-scoped rules reload on demand; context that hooks added earlier is
  summarized with the conversation. A SessionStart hook matching `compact` can
  add output to the compacted context [S17].
- **The Anthropic memory tool is a file directory.** Claude requests file
  operations in `/memories`; the application executes them against storage it
  controls. The guidance is to cap file sizes, cap `view` output, page through
  with `view_range`, and periodically delete memory files that have not been
  accessed in a long time [S19]. Anthropic's context-engineering guidance is
  the same principle: find the smallest set of high-signal tokens, prefer
  just-in-time retrieval of file paths and queries over pre-loading everything,
  and use structured note-taking outside the context window [S18].

AGENTS.md is the cross-vendor version of the same practice: standard Markdown,
no required fields, the closest file to the edited file wins, and explicit user
prompts override everything. The site claims adoption by over 60k open-source
projects [C] [S20].

The empirical evidence is mixed and worth stating precisely:

| Study | Design | Result | Caveat |
| --- | --- | --- | --- |
| Lulla et al., 2026 [PP] | 10 repositories, 124 PRs, paired with/without AGENTS.md | Median runtime -28.64%, output tokens -16.58%, comparable completion behavior | Efficiency only; no correctness measure |
| Gloaguen et al., 2026 [PP] | 300 SWE-bench Lite tasks, 138 CTXbench instances, 4 models/agents | No general success gain; LLM-generated files +20-23% cost; developer-written +2.4% (p=0.21), beating LLM-generated (p=0.038); repository overviews not helpful | CTXbench is 12 repositories; developer files vary in quality |
| Khatri, REALM 2026 [PR] | 17 tasks, 3 repositories, 2 agents, 288 evaluated runs | No strategy effect on correctness; bounds <10-15pp; manipulation check found the real AGENTS.md never converted a near-miss to a pass | Minimum detectable effect >30pp; small sample |
| Arabat and Sayagh, 2026 [PR] | 15,549 agentic PRs, 148 projects, before/after instruction files | 27.7% of projects improved merge rate by at least 20%; 26.35% worsened by at least 20%; longer, well-structured files correlate with improvement | Observational; confounders |

The consistent reading: agents follow specific instructions, but a broad
repository overview is not a memory system. Human-written files are better than
LLM-generated ones, and the benefit is at most modest. This directly supports
"promote a few specific, verified facts" and argues against auto-generating
summaries of everything the agents did.

[Evidence: the table's sources.] [Opinion: the evidence is strong enough to
reject auto-generated overviews, but not strong enough to promise that a
knowledge database will improve task success. The honest goal is a cheaper,
more reliable retrieval layer, measured with a local eval.]

### 2.4 When a knowledge graph or vector database is not worth it

The case against adding a graph or vector store at AgentSync's scale has five
independent supports.

**Cost of graph construction.** GraphRAG's paper indexed two corpora of about
1M tokens; the podcast corpus took 281 minutes on a 16 GB VM using GPT-4 Turbo,
producing 8,564 nodes and 20,691 edges, and the paper's own limitations section
says the graph-free global summarization approach "performed competitively" and
that the decision depends on compute budget and expected lifetime queries
[S37]. Microsoft's own cost note gives the scale: embedding the entire text of
*The Wizard of Oz* for vector RAG cost about $0.0056, negligible compared with
building the graph [S39]. LazyGraphRAG reports indexing costs identical to
vector RAG and 0.1% of full GraphRAG, which is a useful order-of-magnitude
statement about how much of GraphRAG's cost is the LLM extraction, not the
retrieval [S38].

**Operational complexity.** Cognee's own architecture is three stores
(relational, vector, graph) plus pipelines; its entity dedup guide warns that
`consolidate_entities` is destructive, deletes duplicate nodes and their
embeddings, and should be run with `dry_run=True` first; its name-derived ID
rule has a documented migration caveat where re-running `cognify` over
pre-existing data can create a second node [S13][S14][S15]. This is a lot of
machinery to operate for a store with 70 handoffs and 0 records.

**Marginal accuracy.** MemoryAgentBench's Table 2 is the clearest direct
comparison: BM25 beats GraphRAG on RULER-QA (61.0 vs 47.0), NIAH-MQ (100.0 vs
38.3), LongMemEval-S* (45.3 vs 35.0), FactCon-SH (56.0 vs 14.0) and FactCon-MH
(3.0 vs 2.0); HippoRAG-v2 beats BM25 on RULER-QA and LongMemEval-S* but loses
on NIAH-MQ, FactCon-SH and FactCon-MH. The graph variants are not a free
accuracy win, and they are orders of magnitude slower to build [S27].

**Context length itself hurts.** Chroma's Context Rot report evaluated 18
models over 194,480 calls and found performance degrades as input length grows
even on simple tasks; on a LongMemEval subset of 306 knowledge-update, temporal
and multi-session prompts, focused prompts averaging about 300 tokens beat full
prompts averaging about 113k tokens across all models [S35]. Lost in the Middle
found a U-shaped position curve, with GPT-3.5-Turbo's multi-document QA
dropping by more than 20% in the worst 20- and 30-document settings, and using
more than 20 retrieved documents only marginally improved reader accuracy
(about 1.5% for GPT-3.5-Turbo and 1% for Claude-1.3) [S36]. A 9,000-character
snapshot is already near the top of the useful range; making it larger is not a
fix.

**Scale.** A project knowledge store with 10^4 records of a few hundred bytes
each is a few megabytes. SQLite FTS5 handles that comfortably on a laptop; a
graph database adds a process, a schema, a backup story and a failure mode.
AgentSync's current store is 0 records; the 70 handoffs are the realistic
corpus. The break-even for a graph is not "a lot of text"; it is "a lot of
multi-hop, semantic, entity-centric queries against a large, evolving corpus",
which is not the shape of this project's knowledge.

[Evidence: the sources above.] [Opinion: the decision rule is: use files +
SQLite FTS5 when the corpus is under about 10^5 records, queries are
identifier-heavy or lexical, writers are cooperative, and a human reviews
promotions; consider embeddings or a graph when queries are paraphrase-heavy or
multi-hop across entities, and when the team can operate the extra stores and
pay for re-indexing. AgentSync is firmly in the first category.]

### 2.5 What transfers to AgentSync under its constraints

1. **Exact dedup is deterministic and vendor-endorsed.** Mem0 hashes normalized
   memory text; Cognee derives UUID5 from normalized names or declared identity
   fields. AgentSync can compute a SHA-256 of a normalized statement and a
   token-shingle similarity for near-duplicates with the standard library.
2. **Semantic dedup and contradiction are not.** Every system that claims them
   uses an LLM or embeddings. AgentSync cannot. The deterministic substitute is
   explicit links + a candidate list + human adjudication.
3. **Forgetting should be injection policy, not deletion.** Mem0 2026 keeps
   old and new; Zep invalidates and keeps; Claude Code prunes the injected
   index. AgentSync's append-only revisions already preserve history; what is
   missing is a rule for what not to inject.
4. **Core vs archival is the right split.** MemGPT/Letta's working context vs
   recall/archival, and Claude Code's CLAUDE.md vs auto-memory topic files, both
   map onto a small `CORE.md` card plus a larger searchable record store.
5. **Files as source of truth already exists here.** `.agent-sync/knowledge/`
   Markdown is read by the hooks and injected; D13 already places it in
   `.agent-sync/knowledge/`. The lean design extends that, not replaces it.
6. **No auto-generated overviews.** The AGENTS.md evidence is the closest
   available test of "write a summary of the repo for the agent", and it does
   not show a general success gain; it shows a cost increase. Do not build a
   summarizer.
7. **The file-first shape already exists in the wild.** Basic Memory stores
   Markdown as the source of truth with a SQLite index, observations/relations
   and MCP tools; it reports 4,883 stars [S40][S41]. A 2026 zero-dependency
   project uses Markdown + Git + SQLite FTS5 + MCP + hooks with a strict
   11.5 KB startup cap [S42]. These are existence proofs, not effectiveness
   evidence: neither reports a controlled evaluation. They are useful as
   implementation references for proposal 1's scanner and proposal 3's
   startup budget.

### 2.6 Evidence quality and limits

- The memory benchmarks are conversational or web-agent benchmarks. None
  measures a project knowledge database for coding agents. LongMemEval-V2 is
  web environments, not repositories. The AGENTS.md studies measure task
  success with context files, not a knowledge store. The transfer to AgentSync
  is an inference, not a direct measurement.
- Mem0's LoCoMo numbers are vendor-authored, use an LLM judge run 10 times, and
  the current docs say managed-platform scores include proprietary
  optimizations not in the open-source SDK [S6][S8][S9]. Treat the vendor
  numbers as upper bounds and the relative ordering as more reliable than the
  absolute values.
- MemoryAgentBench's tasks reward exact retrieval and punish extraction loss;
  Mem0's LoCoMo results reward conversational extraction. Both are true. The
  right conclusion is data-dependent method choice, not a universal winner.
- The 2026 conflict-resolver preprint [S28] is a single non-peer-reviewed
  analysis; its 80.25% last-write result is a strong signal that the benchmark's
  conflict split may be more bookkeeping than semantic conflict resolution, but
  it is not settled.
- The 0-records observation is a single-checkout snapshot and the database may
  have been recreated. It is still the state a new session sees, and it is
  consistent with the handoff-heavy workflow in `Docs/Handoffs/`.
- I did not run the full `pytest` suite because no code changed and the task
  requires no tests. The read-only checks are in section 7.

## 3. Three ranked design proposals

### 3.0 Ranking rationale

Ranked by expected value divided by implementation risk, under the constraints
in `AGENTS.md` (Python 3.11+ standard library only, local-first, no outbound
network or LLM calls, Windows and POSIX, concurrent worktrees):

1. **FTS5 recall layer** — additive, no change to record semantics, directly
   fixes the unranked search and the unindexed handoff corpus. This is the
   smallest change that addresses "lost knowledge".
2. **Promotion and consolidation ledger** — addresses "colliding knowledge"
   and the 0-records write-path failure. It needs new tables, a handoff
   convention and a user review step, so it is larger than proposal 1.
3. **Curated core card and demotion** — addresses "stale knowledge" and context
   bloat. It overlaps SEARCH-007's staleness angle deliberately; my version is
   the smallest one that needs no LLM and no new record fields.

All three are compatible and can ship in order 1, 2, 3. None requires a graph
database, a vector database, an embedding model or a runtime LLM call.

### Proposal 1 (rank 1): One FTS5 recall layer over records and project Markdown

#### Goal

Replace the unranked `search_knowledge` scan with BM25-ranked retrieval over
(a) every knowledge revision and (b) the Markdown files agents already write
(handoffs, tasks, plans, root `AGENTS.md`/`README.md`, and the
`.agent-sync/knowledge/*.md` files). Use the same index to select the
non-accepted part of the SessionStart snapshot and to add a small "related
documents" section. Do not change record semantics, authorship or acceptance.

#### Schema and data model

Add one ordered migration (D3, `PRAGMA user_version`). The FTS tables are
derived state and can be rebuilt from the append-only revisions and from the
files, so a failed or lost index is recoverable without data loss.

```sql
-- 1. Knowledge index. Content-bearing FTS5, not an external-content table:
-- knowledge_revisions is append-only, so there are no UPDATE/DELETE sync
-- triggers to write, and a content-bearing table avoids the rowid/VACUUM
-- caveat of external content tables. Duplicating the text costs a few MB at
-- this scale and makes the index independent of the source table.
CREATE VIRTUAL TABLE knowledge_fts USING fts5(
    knowledge_id,
    statement,
    system,
    rationale,
    evidence,
    files,
    revision UNINDEXED,
    tokenize = 'porter unicode61 remove_diacritics 2',
    prefix = '2 3'
);

CREATE TRIGGER knowledge_fts_ai AFTER INSERT ON knowledge_revisions BEGIN
    INSERT INTO knowledge_fts(
        knowledge_id, statement, system, rationale, evidence, files, revision
    ) VALUES (
        new.knowledge_id, new.statement, new.system, new.rationale,
        new.evidence, new.files, new.revision
    );
END;

-- 2. Project-document index. One row per heading-scoped chunk, keyed by
-- worktree because the database is shared across worktrees (D2) and the same
-- path can have different content in each checkout.
CREATE TABLE doc_index (
    worktree     TEXT NOT NULL,
    path         TEXT NOT NULL,
    content_hash TEXT NOT NULL,
    size         INTEGER NOT NULL,
    mtime_ns     INTEGER NOT NULL,
    indexed_at   TEXT NOT NULL,
    PRIMARY KEY (worktree, path)
);

CREATE VIRTUAL TABLE docs_fts USING fts5(
    worktree UNINDEXED,
    path UNINDEXED,
    heading,
    body,
    ordinal UNINDEXED,
    tokenize = 'porter unicode61 remove_diacritics 2',
    prefix = '2 3'
);

-- 3. Capability marker. The migration checks PRAGMA compile_options for
-- ENABLE_FTS5 before creating the virtual tables; the row lets a later open
-- explain why ranked search is unavailable.
CREATE TABLE schema_capabilities (
    name  TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
```

Rationale for the choices:

- **Content-bearing, not external content.** An external-content FTS5 table
  over `knowledge_revisions` would be smaller, but the composite primary key
  leaves an implicit rowid that SQLite may change on `VACUUM`; the FTS index
  would then point at the wrong rows. Content-bearing duplicates the text and
  has no such coupling. [Opinion: at a few MB, the simplicity is worth more
  than the space.]
- **All revisions are indexed, current revisions are selected at query time.**
  The revisions table is append-only, so the FTS insert trigger only ever
  inserts. The query joins `knowledge_fts` to the current revision per
  `knowledge_id`. Old revisions remain searchable with
  `include_inactive=True` or a future `--history` flag.
- **One FTS row per Markdown heading chunk.** A 30-50 KB handoff with one FTS
  row returns a poor snippet; heading chunks of at most 4,000 characters give a
  useful `snippet()` and better ranking. `ordinal` preserves document order.
- **Worktree-scoped documents, global records.** Records are deliberately
  global (D2). Documents are not: the same `Docs/Plans/PLAN.md` path can differ
  per branch. Keying `doc_index` by `(worktree, path)` prevents one worktree
  from overwriting another's index. `worktree` is `os.path.normcase` of the
  absolute worktree root; results show the display path only.

#### Query, ranking and API

Add to `knowledge.py` (or a new `retrieval.py` that keeps the database-free
ranking helpers pure):

```python
def fts_query(text: str) -> str:
    """Turn arbitrary user text into a safe FTS5 MATCH expression.

    Each identifier is split on '_', '.', '-', '/', ':' and whitespace; each
    part of two or more characters becomes a quoted prefix term. FTS operators
    (AND, OR, NOT, NEAR) are dropped as terms. The result is OR-joined so a
    query with several words has recall; ranking does the precision.
    """

def search_knowledge_ranked(
    conn, query: str, *, limit: int = 20, include_inactive: bool = False
) -> list[tuple[dict, float]]:
    """BM25-ranked current records, best first, tie-broken by knowledge_id."""

def search_documents(
    conn, query: str, *, worktree: str, limit: int = 20
) -> list[dict]:
    """BM25-ranked document chunks with path, heading, snippet and mtime."""

def search_all(
    conn, query: str, *, worktree: str, limit: int = 20
) -> list[dict]:
    """Reciprocal-rank-fusion merge of record and document hits."""
```

The record query:

```sql
WITH current AS (
    SELECT knowledge_id, MAX(revision) AS revision
    FROM knowledge_revisions
    GROUP BY knowledge_id
)
SELECT f.knowledge_id, f.revision,
       bm25(knowledge_fts, 4.0, 6.0, 3.0, 1.0, 1.0, 2.0) AS score
FROM knowledge_fts AS f
JOIN current AS c
  ON c.knowledge_id = f.knowledge_id AND c.revision = f.revision
JOIN knowledge_revisions AS r
  ON r.knowledge_id = f.knowledge_id AND r.revision = f.revision
WHERE knowledge_fts MATCH ?
  AND (? OR r.status NOT IN ('superseded', 'invalidated'))
ORDER BY score, f.knowledge_id
LIMIT ?;
```

The weights, one per indexed column, are `knowledge_id=4`, `statement=6`,
`system=3`, `rationale=1`, `evidence=1`, `files=2`. The trailing
`revision UNINDEXED` column takes the default weight and is not searched. The
weights are a [Proposal]; they should be validated by the local eval in section
5, not treated as universal.

`fts_query` rules:

1. Split the input with `re.findall(r"[^\W_]+(?:[_.:/-][^\W_]+)*", text,
   re.UNICODE)`.
2. For each token, also emit its `[_.:/-]`-separated parts, so
   `put_knowledge` matches `put` and `knowledge`, and
   `src/agent_sync/knowledge.py` matches `src`, `agent`, `sync`, `knowledge`
   and `py`.
3. Drop a part shorter than 2 characters and drop the FTS keywords
   `AND OR NOT NEAR`.
4. Escape `"` by doubling it, wrap each part in double quotes and append `*`
   for a prefix match.
5. OR-join. If no terms remain, return `None` and let the caller fall back to
   the current substring scan or to an empty result.

This makes `foo OR bar`, `"`, `*`, `NEAR(...)`, `-` and `:` literal inputs, not
FTS syntax. It is deterministic and testable without a database.

Scope ranking stays pure and reuses the existing tested logic:
`context._scope_signals` and `context._record_scoped`
(`context.py:443-495`) compute whether a record's `files`/`system` match the
session cwd and recent tracked edits. The ranked result is sorted by:

```python
key = (0 if scoped else 1, bm25_score, record_id)
```

This keeps the current P2.2 behavior (global first for accepted records only;
scope then recency for the rest) and adds BM25 as the relevance signal inside
the group. [Opinion: changing accepted-record ordering more aggressively than
this would risk hiding a user-approved constraint behind a keyword match; the
accepted layer should stay global-first.]

#### Document indexing

New CLI:

```text
agent-sync docs index [--root PATH] [--all-worktrees]
agent-sync docs status
agent-sync search QUERY [--docs] [--limit N] [--json]
```

Scan rules (deterministic):

- Include `Docs/**/*.md`, `*.md` at the project root (`AGENTS.md`, `README.md`,
  `CLAUDE.md` if present), and `.agent-sync/knowledge/*.md`.
- Exclude `.git`, `.agent-sync/runtime`, `.agent-sync/export`, `node_modules`,
  `.venv`, `__pycache__`, `.pytest_cache`, `build`, `dist`; exclude files larger
  than 1 MiB (log a warning); exclude files whose first 4 KiB contain a NUL
  byte.
- Decode as `utf-8-sig` (D12); normalize CRLF in the index only, never in the
  source.
- Chunk by ATX headings (`^#{1,6} `). The heading path is the joined ancestor
  headings (`Docs > Handoffs > SEARCH-009`). A section longer than 4,000
  characters is split at the last newline before the cap; the next chunk
  inherits the heading path and `ordinal`.
- Refresh: stat first. If `(size, mtime_ns)` match `doc_index`, skip without
  reading. Otherwise hash the bytes and compare with `content_hash`; if
  unchanged, update `mtime_ns` only. If changed, delete the path's rows from
  `docs_fts`, insert the new chunks, update `doc_index`. For a removed file,
  delete both. For an unreadable/locked file, keep the last known index entry
  and log a warning (the same philosophy as D14).
- Refresh points: `agent-sync init`, `agent-sync finish` (after the handoff is
  written), and an explicit `agent-sync docs index`. Do not scan inside a
  `SessionStart` hook: 70 files is fast now, but hook latency is a hard budget
  and a large monorepo would make it unbounded. `agent-sync docs status`
  prints the last scan time and a warning when a known file's mtime is newer
  than `indexed_at`.

Search result shape:

```json
{
  "kind": "record",
  "id": "arch.decoder",
  "revision": 3,
  "status": "accepted",
  "score": 8.21,
  "snippet": "the decoder is table-driven ...",
  "scope_match": true
}
```

```json
{
  "kind": "document",
  "path": "Docs/Handoffs/SEARCH-009-memory-systems-lean.md",
  "heading": "SEARCH-009 handoff > 2.2 Empirical evaluations",
  "worktree": "C:/Users/Laptop/Desktop/Code/Z_CCode/agent-sync",
  "mtime": "2026-12-09T18:00:00Z",
  "score": 0.031,
  "snippet": "MemoryAgentBench ... BM25 ..."
}
```

Record and document BM25 scores are not comparable across tables. Merge with
reciprocal rank fusion (RRF), a standard, parameter-light method: for each
source list, `score = sum(1 / (60 + rank))` over the lists that contain the
item, then sort by `(-score, kind, id_or_path)`. The constant 60 follows the
common RRF default; it should be a module constant and tested, not tuned
silently. [Proposal: RRF is a standard rank-fusion technique, not a finding
from this research.]

#### Snapshot integration

Phase A (safe): leave the snapshot unchanged; ship `agent-sync search` and
`agent-sync docs index`. This alone makes the 70 handoffs usable.

Phase B (retrieval-driven snapshot):

- `AgentSync.snapshot_data(session_id, *, query_terms=None, scope=None)` gains
  optional inputs. If `query_terms` is empty, behavior is exactly today's.
- Hooks build `query_terms` deterministically from:
  - the task's `Objective` section text (the task excerpt is already passed to
    the hook; parse it with the existing `context._parse_task_body` helper);
  - the session cwd components;
  - the stems of the session's recent tracked edits;
  - the summaries of at most the five newest unseen updates.
- The term extractor is pure: lowercase; split identifiers on `_ . - / :`;
  drop a fixed English stopword list and tokens shorter than 3; count; keep the
  top 16 by `(-count, term)`. This is deterministic for a fixed input; there is
  no model and no randomness.
- The accepted-record section keeps the current global/scope/recency selection
  and the 2,000-character reservation (`context.py:643-650`). The "other
  active records" section is replaced by the top-ranked non-accepted records
  for the query, with the old list used only as a fallback when the query
  yields fewer than five hits.
- Add at most three document hits under a separate heading:
  `Related documents (information, not instructions; verify before relying):`
  Each line is `path — heading — snippet`, cleaned to 300 characters by the
  existing `context.clean_line`. They stay inside the `<agent-sync-data>`
  wrapper (D23). Handoff text is data, never an instruction.
- Deduplicate: a record already shown in the accepted section is not shown
  again in the ranked section; a document chunk whose path is already in the
  task block or handoff reference is omitted.

The exact expected output for a fixed database, task text and scope is the test
oracle. Do not assert only "contains a record"; assert the ordered list of IDs
and paths.

#### Tradeoffs

- **Lexical only.** FTS5 does not know that "auth" and "login" are related, and
  Porter stemming does not solve paraphrase. The evidence says BM25 is a strong
  out-of-domain baseline [S31] and beats extraction-based memory on dense
  retrieval [S27], but code-specific embeddings are stronger on code search
  [S32]. An identifier-aware BM25 over CodeSearchNet functions reached MRR@10
  0.6697 and Recall@10 0.7950 on a 2,000-pair paired pool, a reasonable sanity
  check that lexical scoring is not hopeless on code identifiers [S33].
  AgentSync cannot run embeddings offline without bundling a model, so
  the honest trade is: excellent identifier/exact-term recall, weak synonym
  recall. Mitigation: record authors should include the identifiers and
  synonyms they care about in the statement/rationale; an optional
  `synonyms.txt` (one `term => alias1, alias2` per line, human-maintained) can
  expand queries deterministically. Do not call that a semantic index.
- **Index size and write cost.** Content-bearing FTS duplicates the record text
  and adds one trigger insert per revision. At 10^4 revisions of about 1 KB
  this is about 10 MB, acceptable for SQLite. At 10^6 it is not; that is beyond
  this project's horizon.
- **Staleness of the document index.** A document edited outside `finish` is
  stale until the next scan. `docs status` makes this visible; it does not make
  it impossible. Do not inject a document hit as authority.
- **Worktree duplication.** The same path is indexed once per worktree. This is
  correct but can confuse a user who sees two results for the same path.
  Include the worktree root in `--json` output and in `docs status`; default
  search filters to the current worktree.
- **Migration risk.** The trigger must be tested against the append-only
  revision table; `import_knowledge` must produce FTS rows; an export/import
  round trip must be searchable. A `knowledge rebuild-fts` command drops and
  recreates the FTS tables from `knowledge_revisions` and `docs_fts` from
  `doc_index` + files.
- **FTS5 availability.** CPython's official Windows/macOS builds include FTS5
  (this environment: SQLite 3.50.4, `ENABLE_FTS5` true), but a source-built or
  minimal Python may not. The migration checks `PRAGMA compile_options`; if
  FTS5 is absent, it records `fts5=0`, skips the virtual tables, and
  `search_knowledge` falls back to the current scan. Ranked search prints a
  clear warning. Do not fail the whole database open.

#### Migration path from the existing records

1. Bump `PRAGMA user_version` by one; the migration is atomic (D3).
2. Create `knowledge_fts`, the insert trigger, `doc_index`, `docs_fts` and
   `schema_capabilities`. If FTS5 is unavailable, create only the marker and
   the ordinary tables.
3. Backfill in one statement:
   `INSERT INTO knowledge_fts(...) SELECT ... FROM knowledge_revisions;`
   This works on an empty store and on an existing store; the only cost is the
   text duplication.
4. Run `agent-sync docs index` once. This creates `Docs/` rows; it is optional
   for the record search.
5. Existing records, revisions, events, export format and import behavior are
   unchanged. `export_knowledge` still exports records only; FTS is derived.
   An old binary opening the new database fails closed as it already does (D3).
6. Rebuild is always possible: `agent-sync knowledge rebuild-fts` deletes all
   FTS rows and re-inserts from `knowledge_revisions`; `agent-sync docs index
   --rebuild` does the same for documents.

#### Deterministic tests

Create `tests/test_knowledge_fts.py` and `tests/test_docs_index.py`; use a
fixed clock and a temporary project root.

1. `test_migration_backfills_empty_and_nonempty_store`: build a vN-1 database
   with 0 and with 3 revisions, migrate, assert 0 and 3 FTS rows and identical
   current-record results.
2. `test_bm25_weights_statement_over_rationale`: record A has "decoder" in
   `statement`, B only in `rationale`; query "decoder"; A precedes B.
3. `test_porter_matches_plural`: query "decoders" matches a statement with
   "decoder"; query "caching" matches "cache" (assert the actual Porter cases
   chosen; do not assume every pair).
4. `test_identifier_prefix`: query "put_know" matches `put_knowledge`; query
   "knowledge.py" matches a record whose `files` contains
   `src/agent_sync/knowledge.py`.
5. `test_operators_are_literal`: `foo OR bar`, `"`, `*`, `NEAR/x`, `a:b` do
   not raise and return a deterministic list; the literal token "OR" does not
   turn into an FTS operator.
6. `test_inactive_filter`: a superseded record is absent by default and
   present with `include_inactive=True`; its older revisions are not returned
   as current.
7. `test_docs_incremental_refresh`: first index inserts N chunks; a second
   run with unchanged files reads no file bodies (assert via a counting
   `open` wrapper); editing one file replaces only its chunks; deleting a file
   removes them.
8. `test_docs_bom_crlf_and_spaces`: write a file as `utf-8-sig` with CRLF under
   a directory whose name contains a space; assert title/heading/body and
   search hit.
9. `test_docs_locked_file_keeps_last_index`: monkeypatch `read_bytes` to raise
   `PermissionError` for one path; assert its previous chunks remain, the scan
   returns success, and a warning is logged.
10. `test_docs_worktree_isolation`: two worktree roots with the same relative
    path and different bodies; search in each root returns only its own hit;
    `--all-worktrees` returns both with distinct worktree labels.
11. `test_rrf_is_stable`: fixed record ranks and document ranks produce the
    exact expected merged order; ties break by `(kind, id/path)`.
12. `test_snapshot_query_matches_expected_ids`: fixed records, task objective,
    cwd and recent edits; assert the exact ordered accepted IDs, ranked IDs and
    document paths in the snapshot text.
13. `test_export_import_is_searchable`: export 2 records, import into an empty
    store, assert the FTS trigger fired and both are found; export again and
    compare bytes (the existing byte-identity guarantee must not change).
14. `test_fts5_unavailable_fallback`: monkeypatch the compile-option check;
    migration succeeds with `fts5=0`; `search_knowledge` still returns the old
    substring results; ranked search raises a clear, actionable error or
    prints a warning and falls back (choose one and test it).
15. `test_rebuild_fts_is_idempotent`: rebuild twice; search results and row
    counts are identical.

#### Acceptance checks

- `python -m pytest tests/test_knowledge_fts.py tests/test_docs_index.py -q`
  passes.
- `python -m pytest tests/test_context.py tests/test_knowledge.py -q` still
  passes (no behavior change when `query_terms` is absent).
- Manual on this repo: `agent-sync docs index` then
  `agent-sync search "lean memory consolidation"` returns this handoff and at
  least one knowledge record once records exist; `agent-sync search
  "put_knowledge stale write"` returns `src/agent_sync/knowledge.py` as a
  document hit.
- `agent-sync docs status` reports the scan time and no unreadable files.
- A store with 1,000 records answers a 5-term query in under 100 ms on the
  development laptop. [Proposal: this is a target, not a measured result; the
  test should record the number rather than fail on it.]

### Proposal 2 (rank 2): Promotion and consolidation ledger

#### Goal

Close the write-path gap: agents already produce handoffs, so make a handoff
able to carry a small, structured knowledge block that becomes a **draft**, not
an accepted record. Add deterministic duplicate detection and a user-applied
merge proposal. The user stays the only acceptor (D10); agents do the noticing
and drafting.

This is the proposal that addresses the measured 0-records/70-handoffs gap
directly. Proposal 1 makes the handoffs searchable; proposal 2 makes the good
parts of them promotable.

#### Schema and data model

```sql
CREATE TABLE knowledge_drafts (
    draft_id      TEXT PRIMARY KEY,       -- sha256 of canonical content
    source_path   TEXT NOT NULL,          -- project-relative handoff/task path
    source_ref    TEXT,                   -- heading or line range
    category      TEXT NOT NULL,
    statement     TEXT NOT NULL,
    status        TEXT NOT NULL
                  CHECK (status IN ('observed', 'hypothesis')),
    system        TEXT,
    rationale     TEXT,
    evidence      TEXT NOT NULL,          -- JSON list
    files         TEXT NOT NULL,          -- JSON list
    author_session_id TEXT,
    created_at    TEXT NOT NULL,
    state         TEXT NOT NULL DEFAULT 'pending'
                  CHECK (state IN ('pending', 'promoted', 'rejected'))
);

CREATE TABLE knowledge_fingerprints (
    knowledge_id TEXT NOT NULL,
    revision     INTEGER NOT NULL,
    fingerprint  TEXT NOT NULL,           -- sha256 of normalized statement
    shingles     TEXT NOT NULL,           -- sorted 64-bit 3-gram hashes, JSON
    PRIMARY KEY (knowledge_id, revision)
);
CREATE INDEX knowledge_fingerprints_fp
    ON knowledge_fingerprints(fingerprint);

CREATE TABLE applied_proposals (
    proposal_id     TEXT PRIMARY KEY,
    content_hash    TEXT NOT NULL,
    applied_event_id INTEGER NOT NULL,
    applied_at      TEXT NOT NULL
);
```

`knowledge_drafts` is deliberately not `knowledge_revisions`: a draft has no
revision number, no author kind and no acceptance. It is short-term memory.
Promotion is an explicit user write through the existing `put_knowledge` path,
so every existing permission and provenance rule applies unchanged.

#### Handoff block format

Agents may append one fenced block to a handoff. The content is one JSON object
per line, validated with the existing `validate_knowledge` plus the draft-only
status rule. Strict JSON avoids a YAML dependency and is unambiguous:

````markdown
```agent-sync-knowledge
{"category":"finding","status":"observed","statement":"The snapshot is capped at 9,000 characters in context.py.","evidence":["src/agent_sync/context.py:30"],"files":["src/agent_sync/context.py"]}
{"category":"implementation","status":"hypothesis","statement":"FTS5 BM25 will retrieve identifier-heavy records better than the substring scan.","evidence":["Docs/Handoffs/SEARCH-009-memory-systems-lean.md"],"files":["src/agent_sync/knowledge.py"]}
```
````

Rules:

- At most 20 objects and 32 KiB per block; a larger block is rejected with a
  warning, never a crash.
- `category` must be in `KNOWLEDGE_CATEGORIES`; `status` must be `observed` or
  `hypothesis`; `statement` must be non-blank and at most 4,000 characters;
  `evidence` and `files` follow the existing validators.
- `accepted`, `verified`, `superseded` and `invalidated` are rejected in a
  draft. Acceptance is a separate user action.
- The block is parsed only from the declared handoff path, never from arbitrary
  file content injected by another agent. A fenced block nested inside another
  code fence is ignored.

`agent-sync finish --handoff PATH` scans the file for the block and inserts
drafts in one transaction. A malformed line is logged and skipped; `finish`
still succeeds because D25's report is a claim, not a proof, and a knowledge
block must never break a session (D20's spirit). `agent-sync knowledge drafts`
lists pending drafts; `promote-draft ID --as-user --id TARGET` writes a real
record; `promote-draft ID --as-user --merge-into TARGET` writes a new revision
of an existing record; `reject-draft ID --as-user --reason TEXT` marks it
rejected. Drafts are local state and are not exported.

[Opinion: do not have `finish` write accepted records or auto-promote. The
whole point of D10 and the AGENTS.md evidence is that a human-approved,
specific statement is worth more than a machine-generated one. Drafts are the
cheapest way to get the agent's finding in front of the user without silently
polluting the accepted layer.]

#### Deterministic duplicate detection

At draft creation and at every direct `put_knowledge`, compute:

1. **Exact fingerprint.** `normalize_statement`: Unicode NFKC, casefold,
   collapse whitespace, strip everything except letters, digits, `_` and
   spaces; `sha256` of the UTF-8 bytes. Exact matches are duplicates regardless
   of category or system.
2. **Near-duplicate shingles.** Tokenize the normalized statement on
   whitespace; build the set of 3-token shingles; hash each shingle to 64 bits;
   store the sorted unique hashes (bounded to 2,048 per statement, which is far
   more than a 4,000-character statement can produce). Jaccard similarity of
   two sets is `|A ∩ B| / |A ∪ B|`.
3. **Candidate retrieval.** Do not compare against every record. Use the FTS5
   index from proposal 1: build a query from the statement's 8 rarest tokens
   (by document frequency, or simply the first 8 non-stopword tokens for a
   deterministic first version), take the top 50, then compute the exact
   Jaccard on those. If FTS is unavailable, fall back to the exact fingerprint
   only and say so.
4. **Classification.** `exact_duplicate` for a fingerprint match;
   `near_duplicate` for Jaccard >= 0.70; `possible_duplicate` for the same
   `(category, system)` and a `files` Jaccard >= 0.50, or Jaccard between 0.50
   and 0.70. Thresholds are [Proposal] constants and must be tested with fixed
   examples; they are not research findings.
5. **Behavior.** Non-blocking by default. `KnowledgeResult` gains
   `duplicate_candidates: list[dict]`; the CLI prints a warning. A
   `--reject-duplicates` flag on `promote-draft` refuses a draft with an exact
   duplicate and points at the existing record. A `--warn-duplicates` flag on
   `knowledge put` is the default behavior, not a separate code path.

#### Merge proposal and application

A merge is the only operation that needs to write several records atomically.
Represent it as a JSON file under `.agent-sync/knowledge/proposals/`, named by
its SHA-256, so it is git-visible, human-editable and content-addressed:

```json
{
  "schema_version": 1,
  "proposal_id": "sha256:<hex>",
  "action": "merge",
  "canonical": "arch.parser",
  "sources": ["arch.parser", "arch.parsing"],
  "expected_revisions": {"arch.parser": 3, "arch.parsing": 1},
  "record": {
    "category": "implementation",
    "statement": "The parser is a Pratt parser; precedence lives in one table.",
    "status": "accepted",
    "system": "parser",
    "rationale": "Merged from arch.parser r3 and arch.parsing r1.",
    "evidence": ["src/agent_sync/parser.py"],
    "files": ["src/agent_sync/parser.py"]
  },
  "created_at": "2026-12-09T18:00:00Z",
  "author_session_id": "<uuid>"
}
```

An agent creates it with
`agent-sync knowledge propose-merge --file PATH` (or flags that generate the
file); the user lists it with `agent-sync knowledge merges` and applies it with
`agent-sync knowledge apply-merge ID --as-user`. Application runs in one
`BEGIN IMMEDIATE` transaction:

1. Load and validate the JSON; reject unknown fields; the file's content hash
   must equal `proposal_id` and the filename.
2. Verify every source is a current active record and every
   `expected_revisions` value matches; otherwise raise `StaleWriteError` and
   write nothing.
3. The canonical ID must be in `sources`; the canonical record must not be
   `superseded` or `invalidated`.
4. Write a new revision of the canonical with the merged `record` fields. The
   author is the user (`--as-user`); status `accepted` is allowed only through
   this user path.
5. For every other source, write a new revision preserving its current fields
   but with `status='superseded'` and `superseded_by=canonical`. This is a
   user write, so `_check_permissions` allows it even though the source may be
   accepted.
6. Insert one `knowledge_merged` event with `priority='high'`, details
   `{proposal_id, canonical, sources, expected_revisions}`, and the user as
   author. **This is a new reserved event type and requires an amendment to
   D19; flag it to the architecture owner rather than adding it silently.** If
   the owner rejects the new type, the fallback is one existing
   `knowledge_updated`/`decision_*` event per record (the normal
   `put_knowledge` behavior) and no single merge event; the transaction still
   works, but the merge is less visible in `changes`.
7. Insert `applied_proposals` with the proposal ID, content hash and event ID.

Idempotency: re-applying a proposal whose `applied_proposals` row exists and
whose content hash matches returns the recorded result with `created=False`;
a content-hash mismatch is an error. Re-applying a proposal whose expected
revisions are now stale fails closed, which is correct: the records changed
after the user reviewed the proposal.

#### Tradeoffs

- **Deterministic near-duplicates are lexical.** "The parser uses Pratt" and
  "Precedence climbing is used by the parser" may be about the same thing and
  score low. The candidate list is advisory; the human decides. False
  positives cost a review click; false negatives leave a duplicate, which is
  the status quo anyway.
- **Merging is lossy in presentation, not in storage.** The source records
  become inactive but remain in history. The canonical statement must be
  written by the user or accepted by the user; do not auto-generate it.
- **The handoff block is a new convention.** Agents must be told about it. Add
  one line to the task card (`context.format_task`) and one line to the guide:
  "If you learned durable facts, append a single `agent-sync-knowledge` JSON
  block to the handoff." Keep it optional; a task with no block produces no
  drafts.
- **Cross-worktree proposals.** The database is shared, so drafts and proposals
  are global; the proposal file lives in one worktree's `.agent-sync/knowledge`
  directory. If two worktrees propose conflicting merges for the same records,
  the first application wins and the second fails the expected-revision check.
  That is the correct failure mode; do not auto-retry.
- **A new event type is an architecture change.** The proposal cannot ship
  without a D19 decision. The rest (drafts, fingerprints, proposal files,
  application) can ship without the new event type.

#### Migration path from the existing records

1. Create `knowledge_drafts`, `knowledge_fingerprints`,
   `applied_proposals`; create `.agent-sync/knowledge/proposals/`.
2. Backfill `knowledge_fingerprints` for every existing revision
   (deterministic, idempotent). This is a derived table; a rebuild command can
   drop and recompute it.
3. No existing record changes. No existing event changes. Export/import remains
   records-only; drafts and proposals are local working state. `import` into an
   empty store inserts revisions and the fingerprint backfill runs after it.
4. Add the optional handoff block line to the task card and the guide. This is
   a documentation/context change, not a schema change.
5. If D19 rejects `knowledge_merged`, use the per-record events fallback; the
   rest of the proposal is unaffected.

#### Deterministic tests

Create `tests/test_knowledge_drafts.py` and `tests/test_knowledge_merge.py`.

1. `test_extract_valid_and_malformed`: a handoff with 2 valid objects and 1
   malformed line produces 2 drafts and 1 warning; `finish` still succeeds.
2. `test_block_size_and_count_limits`: 21 objects and a 33 KiB block are
   rejected with a warning, no partial writes.
3. `test_draft_status_rules`: `accepted` and `verified` in a block are
   rejected; `observed` and `hypothesis` are accepted.
4. `test_draft_idempotent`: importing the same handoff twice creates no
   duplicate `draft_id`.
5. `test_fingerprint_normalization`: case, whitespace, punctuation and NFKC
   variants of one statement produce one fingerprint; a changed number produces
   a different one.
6. `test_exact_duplicate_candidates`: two records with the same normalized
   statement; `put_knowledge` returns both candidates in `(kind, id)` order and
   still writes the new record.
7. `test_near_duplicate_thresholds`: fixed statement pairs at Jaccard 0.9,
   0.7, 0.6 and 0.4 produce `near_duplicate`, `near_duplicate`,
   `possible_duplicate` and no candidate respectively (choose the exact
   threshold behavior and assert it).
8. `test_merge_applies_atomically`: two sources, one canonical; after apply,
   canonical revision +1, both sources superseded with `superseded_by`, history
   length 3 and 2, one merge event, `list_conflicts()` empty.
9. `test_merge_stale_expected_revision`: advance one source before applying;
   assert `StaleWriteError`, no revision written, no event, no
   `applied_proposals` row.
10. `test_merge_requires_user`: applying without `--as-user` fails and writes
    nothing.
11. `test_merge_idempotent`: apply twice; second call returns the recorded
    result, no new revision or event; a changed proposal file with the same ID
    is rejected.
12. `test_merge_rejects_inactive_source`: a source already superseded or
    invalidated fails closed.
13. `test_export_import_unaffected`: export/import a store with a merged chain;
    revisions and supersession survive; byte-identical export after re-import.
14. `test_windows_bom_crlf_spaces`: a proposal and handoff written with BOM,
    CRLF and a directory name containing spaces parse correctly.

#### Acceptance checks

- `python -m pytest tests/test_knowledge_drafts.py tests/test_knowledge_merge.py
  -q` passes.
- `python -m pytest tests/test_knowledge.py tests/test_completion.py -q` still
  passes; `finish` behavior without a knowledge block is byte-for-byte
  unchanged.
- Manual: write a handoff with one block; run `agent-sync finish --handoff`;
  `agent-sync knowledge drafts` shows one pending draft; promote it as the
  user; `agent-sync knowledge get` shows the new record with the user author.
- Manual: create two near-duplicate records; `agent-sync knowledge merges`
  shows the proposal; apply; both sources are inactive and the canonical is
  one record.

### Proposal 3 (rank 3): Curated `CORE.md` and demotion by age and change

#### Goal

Make the always-injected layer small and human-approved, and make stale records
leave the injected set without being deleted. This is the "consolidation"
AgentSync can do without an LLM: promote a few distilled lines, demote by age
or file change, keep everything searchable.

This proposal intentionally overlaps SEARCH-007 (staleness) and SEARCH-004
(compaction). My contribution is the smallest version that fits the file-based
angle: no new record fields, no LLM, no TTL deletion, and a generated view
whose source of truth remains the record.

#### Data model

New file `.agent-sync/knowledge/CORE.md` (D13 already places knowledge files
there). It is a normal Markdown file with one managed block:

```markdown
# Core knowledge (human-promoted)

<!-- agent-sync:core begin -->
- arch.decoder r3 [accepted] The decoder is table-driven; do not add per-token branches. <!-- promoted 2026-12-09; review 2027-12-09 -->
- constraint.no-network r2 [accepted] No outbound network calls in AgentSync. <!-- promoted 2026-12-09; review 2027-12-09 -->
<!-- agent-sync:core end -->
```

Rules:

- Only lines between the two markers are parsed. Text outside the block is
  human prose and is not injected.
- A line must match
  `^- (?P<id>[a-z0-9_.-]+) r(?P<rev>[0-9]+) \[(?P<status>[a-z]+)\] (?P<text>.+?)(?: <!-- (?P<meta>.*?) -->)?$`.
  Unknown lines are ignored with a warning; they do not fail the hook.
- The record ID must exist and be current at the named revision; a stale
  revision is marked `[expired]` and moved to the re-confirmation group.
- The block content is capped at 2,000 characters by default
  (`knowledge.core_limit` in `.agent-sync/config.json`), matching the
  `RESERVED_ACCEPTED` budget in `context.py:33`. Promotion refuses to exceed
  the cap; the snapshot truncates at line boundaries with a visible omission
  marker.
- Duplicate IDs are rejected. A line is one line of at most 300 characters
  after `context.clean_line`.

CLI:

```text
agent-sync knowledge promote ID --as-user [--review-days N]
agent-sync knowledge demote ID --as-user
agent-sync knowledge confirm ID --as-user
agent-sync knowledge core
```

- `promote` requires the record to be `accepted` (D10), reads its current
  revision, appends a generated line inside the block, and writes the file
  atomically (temp file + `os.replace`, UTF-8, LF; preserve a BOM if the file
  already has one). It never promotes an inactive record.
- `demote` removes only that ID's line.
- `confirm` calls `put_knowledge` with the record's current content and
  `expected_revision=current`; the existing "identical content at the current
  revision is a confirmation" path (`knowledge.py:255-257`) writes a new
  revision, clears D18 event flags, and resets the age clock. It then updates
  the line's revision and review date.
- `core` prints the parsed block and any errors; it is read-only.

#### Demotion without deletion

Add a derived review reason `aged` to `_Derived.record` (D18 extension). It is
computed, never stored:

```python
_REVIEW_DAYS = {
    "decision": 365, "preference": 365, "invariant": 365,
    "specification": 365, "objective": 365, "rejected_approach": 365,
    "implementation": 180, "defect": 180, "observed": 180,
    "verified": 180, "finding": 180,
    "hypothesis": 90, "experiment": 90, "question": 90,
}

def review_reasons(row, *, now):
    reasons = []
    # existing disputed / invalidated_by_event / files_changed ...
    days = _REVIEW_DAYS.get(row["category"])
    if (
        days is not None
        and row["status"] in ("accepted", "verified")
        and json.loads(row["files"])          # code-anchored only
        and age_days(row["timestamp"], now) >= days
    ):
        reasons.append({"reason": "aged", "days": days})
    return reasons
```

Why only code-anchored records: a global architectural decision does not become
false because it is old, while an implementation note tied to a file is much
more likely to drift. The category table is a [Proposal] heuristic, not a
finding. A project can override it in `config.json` under
`knowledge.review_days`; a per-record override would need a schema field and is
out of scope for the smallest version.

`list_knowledge`, `get_knowledge` and `search_knowledge` accept an optional
`now` for tests; production passes `models.utc_now()`. The snapshot:

- Puts the parsed `CORE.md` block first, under
  `Accepted, current (approved by the user):`, because every line is a
  user-approved record. It counts toward `RESERVED_ACCEPTED`.
- Omits from the "other accepted" list any record already represented in the
  core block, so promotion actually reduces duplication in the snapshot.
- Moves a core line whose revision is stale, or whose record has `aged` or
  other D18 flags, to `Accepted, needs re-confirmation:` and marks the line
  `[expired]`. It is not deleted and remains searchable.
- Shows the omission count with the existing `omission_line`, extended to
  mention `agent-sync search` (proposal 1) when available.

No record is deleted. No revision is removed. `demote` removes a view line, not
knowledge. This is the deliberate difference from MemoryBank's decay and
Cognee's `forget()`; it follows the retention behavior of Mem0 2026 and Zep.

#### Tradeoffs

- **Human bottleneck.** The core card only stays good if the user promotes and
  confirms. That is the point: the evidence says human-written, specific
  context is the only context-file intervention with a positive signal
  [S22]. The cost is real; measure promotions per week and review time.
- **Category TTLs are heuristics.** A 180-day-old implementation note may
  still be true; a 400-day-old decision may be false. The flag is a review
  prompt, not a verdict. The user clears it with one `confirm`.
- **Duplication between the card and records.** The card is a generated view;
  the record remains the source of truth. The parser checks the revision and
  the snapshot deduplicates. A user who hand-edits the block can create a line
  that disagrees with the record; `agent-sync knowledge core` should warn and
  the snapshot should prefer the record's statement after a `confirm`.
- **Compaction.** The core file is re-read from disk by the SessionStart hook,
  which runs on `compact` (the hook has no matcher; see SEARCH-004's finding).
  That makes the card survive compaction in a way hook-added text does not.
  Verify this in the hook tests; do not assume it.
- **A new D18 reason.** `aged` is an architecture-visible change; add it to
  `KNOWLEDGE_REVIEW_REASONS` and document it in D18. It does not change the
  record or the event log.

#### Migration path from the existing records

1. Create an empty `CORE.md` in `init` (like the other knowledge files). An
   existing project gets the file on the next `init`/upgrade; no existing
   `project.md`/`constraints.md` is modified.
2. No record changes. `knowledge_revisions` gains no columns; `aged` is derived.
   Existing DBs migrate by creating the file and registering the new review
   reason in code. There is no schema migration unless the config key is added
   to `config.json` (optional; defaults are in code).
3. Existing accepted records are not automatically promoted. The user promotes
   the small set that should be always-on. Everything else remains searchable
   through proposal 1.
4. `export`/`import` are unchanged: `CORE.md` is a local view; it is not part
   of the record export. If a project wants the card versioned, it is already a
   normal file in git.
5. If the core file is missing or malformed, the hook injects the old
   `project.md`/`constraints.md` behavior and logs a warning; it never fails
   the session (D20).

#### Deterministic tests

Create `tests/test_core_card.py` and extend `tests/test_knowledge.py` for the
new reason.

1. `test_promote_requires_accepted_and_user`: an agent session fails; the user
   succeeds; an inactive record fails.
2. `test_promote_idempotent`: promoting the same ID twice leaves one line and
   returns the existing line.
3. `test_core_budget`: a line that would exceed 2,000 characters is refused;
   the exact boundary (equal to the cap) is accepted; a 2,001-character block
   is refused.
4. `test_demote_removes_only_its_line`: other lines and prose outside the block
   are unchanged.
5. `test_parse_ignores_unknown_lines_and_reports_them`: a malformed line is
   skipped with a warning; valid lines still load.
6. `test_aged_reason_fixed_clock`: an accepted `implementation` record with
   `files` and a timestamp 181 days old has `aged`; 179 days does not; a
   `decision` at 181 days does not; a record with no `files` never ages.
7. `test_confirm_clears_aged_and_files_changed`: `confirm` with identical
   content writes a new revision, resets the timestamp/revision, and removes
   both flags; history length increases by one.
8. `test_snapshot_core_first_and_dedup`: the core line appears first, its
   record does not appear again in the other accepted list, and an expired line
   moves to the re-confirmation section.
9. `test_core_survives_compaction_snapshot`: building the snapshot twice from
   the same file and records produces byte-identical text; a hook run with
   source `compact` includes the core block.
10. `test_crlf_bom_and_spaces`: a PowerShell-written `CORE.md` with BOM and
    CRLF, in a path with spaces, parses; `promote` preserves the BOM.
11. `test_no_record_deleted`: demote and expiry leave the revision and event
    counts unchanged.

#### Acceptance checks

- `python -m pytest tests/test_core_card.py tests/test_knowledge.py
  tests/test_context.py -q` passes.
- Manual: promote one accepted record; start a session; the line appears in
  the snapshot before other accepted records; demote it; it disappears and the
  record is still returned by `agent-sync knowledge get`.
- Manual: set a record's timestamp 200 days back with a test fixture; `list`
  shows `needs review: aged`; `confirm` clears it.

### 3.4 What not to build

- **No runtime LLM or embedding calls.** The constraint is architectural, not
  temporary. A local embedding model would add a binary dependency and a
  model-distribution problem; a remote call violates `AGENTS.md`.
- **No auto-generated summaries of handoffs or tool actions.** The AGENTS.md
  evidence is the closest test and shows no general success gain plus a >20%
  cost increase for LLM-generated context [S22]. The 0-record problem is a
  write-path problem, not a summarization problem.
- **No silent deletion or TTL delete.** Demote the injection, keep the record.
  MemoryBank's decay is exploratory; Cognee's `forget()` is destructive by its
  own documentation [S29][S13].
- **No graph or vector database at this scale.** GraphRAG's index cost and its
  own "graph-free is competitive" caveat, LazyGraphRAG's 0.1% cost, Cognee's
  three-store operation, and MemoryAgentBench's BM25 results all point the same
  way [S37][S38][S13][S27].
- **No LLM-mediated contradiction resolution.** It fails on multi-hop conflict
  in the only benchmark that isolates it, and it is unauditable. Explicit
  `contradicts`, a duplicate/merge candidate list, and user adjudication are
  the deterministic substitute.
- **No blocking dedup on every write.** It would turn a cooperative
  multi-agent workflow into a retry storm and punish legitimate parallel
  variants. Advisory by default, opt-in rejection for drafts.
- **No indexing of secrets.** The document scanner must exclude
  `.agent-sync/runtime`, `.agent-sync/export`, `.env*`, key files, and any path
  the user lists in `knowledge.exclude`. A handoff can contain sensitive text
  even though D24 keeps provider keys out of files.

## 4. The single most surprising finding

**The memory layer buys far less accuracy than its complexity suggests, and a
plain lexical retriever can beat it on the data shape AgentSync actually has.**

In MemoryAgentBench's Table 2, a simple BM25 RAG agent scored 61.0 on RULER-QA,
100.0 on NIAH-MQ, 45.3 on LongMemEval-S*, 56.0 on single-hop
FactConsolidation and 3.0 on multi-hop FactConsolidation. Mem0 scored 28.0,
4.8, 36.0, 18.0 and 2.0; Cognee scored 33.5, 4.0, 29.3, 28.0 and 3.0; MemGPT
scored 39.5, 8.8, 32.0, 28.0 and 3.0; GraphRAG scored 47.0, 38.3, 35.0, 14.0
and 2.0. BM25 beat every one of them on most rows. The appendix's memory
construction times were 0.11 s for BM25, 8,309 s for Cognee and 14,644 s for
Mem0 at the 512-token chunk setting [S27].

The second half of the surprise is that **no system solves contradiction**:
every method, including BM25, scored at most 6% on multi-hop conflict
resolution, and only long-context models did reasonably on single-hop. A
separate 2026 analysis reports that a frozen "newest statement wins" rule
answers 80.25% of the benchmark's 800 conflict questions, which suggests the
benchmark's conflict split is largely a bookkeeping test that the memory
systems overcomplicate [S28].

The caveat matters: MemoryAgentBench's tasks are dense, retrieval-heavy and
adversarial to extraction-based memory. Mem0's LoCoMo result — 66.88 versus
52.90 for OpenAI's memory, with 91% lower p95 latency — is a real win for
low-density conversational memory [S6]. The finding is not "memory systems are
useless". It is that **the advantage is task-dependent, and AgentSync's data is
dense, identifier-heavy project knowledge, which is the case where the lean
lexical design is strongest.** That is why proposal 1 puts FTS5 first and why
none of the proposals needs a graph or a vector store.

## 5. Unresolved issues and what I would test next

### 5.1 Issues I could not settle from the evidence

1. **There is no benchmark for a coding-agent project knowledge base.** Every
   memory benchmark in this report is conversational (LongMemEval, LoCoMo,
   MemoryAgentBench) or web-agent (LongMemEval-V2). The AGENTS.md studies
   measure instruction files, not a database. The transfer to AgentSync is an
   inference. The closest local evidence is the 0-records/70-handoffs
   measurement, which is a snapshot.
2. **The write path may remain unused even after proposal 2.** Drafts lower
   friction, but delegated agents may ignore the block, and users may not
   review the queue. The honest metric is drafts per handoff and promotions per
   week, not the existence of the feature.
3. **FTS5 portability.** This environment has SQLite 3.50.4 with
   `ENABLE_FTS5`. A source-built or embedded Python may not. The fallback is
   specified, but it should be tested on the actual target machines, including
   Windows PowerShell 5.1 and a minimal Linux container.
4. **Multi-worktree semantics.** Proposals are global (shared DB), documents
   are per-worktree, and records are global with worktree-relative file paths.
   This asymmetry is the hardest design issue in the repository. I have
   specified `(worktree, path)` for documents and expected-revision checks for
   merges, but I have not proven that the cross-worktree review experience is
   usable.
5. **Sensitive content in handoffs.** Handoffs can contain anything the agent
   saw. Indexing them makes that searchable locally. The scanner must exclude
   runtime/export/env/key paths, but a handoff can still contain a secret in
   prose. This is a data-handling decision for the owner, not a technical
   detail.
6. **Event log growth.** None of the proposals compacts the event log.
   `_Derived` scans from the oldest current revision
   (`knowledge.py:138-148`); at 10^5 events this will dominate. The fix is a
   separate retention/archive design, which overlaps SEARCH-007.
7. **Architecture amendments.** Proposal 2 needs a D19 decision for
   `knowledge_merged`; proposal 3 needs a D18 decision for `aged`. Both can be
   dropped or replaced with existing event types/flags, but the owner should
   decide before implementation, not during it.
8. **The core card is a human bottleneck.** The evidence supports human-curated
   context, but it does not say how much curation a solo developer will
   tolerate. This is a product risk, not a research gap.

### 5.2 A deterministic evaluation I would run before shipping

Do not ship proposal 1 on the strength of the literature alone. Build a small,
offline, deterministic eval in the existing `metrics.py` spirit:

- `tests/eval/knowledge_retrieval.jsonl` with 50 hand-written queries about
  this repository. Each line has `query`, `expected_record_ids`,
  `expected_doc_paths`, and a short note on why.
- Metrics with no LLM judge: recall@5, MRR@10 for records; recall@5 for
  documents; and "snapshot hit" — whether the expected accepted record is
  present in the 9,000-character snapshot for a fixed task/scope.
- Run it twice: current substring search versus FTS5 BM25. Report the actual
  numbers. A plausible target is recall@5 >= 0.80 on the 50 queries, but the
  number should be measured, not asserted. [Proposal: the target is a
  hypothesis; the test is the deliverable.]
- Add the promotion eval: with and without `CORE.md`, count how many of the 10
  hand-picked "must always be known" facts appear in the snapshot.
- Add the write-path eval: over 20 delegated tasks, count handoffs, blocks,
  drafts, promotions and rejections. If drafts are never reviewed, proposal 2
  is not working regardless of its unit tests.

### 5.3 What would falsify the lean thesis

- If a 50-query eval shows lexical recall below about 0.60 and the failures are
  paraphrase/synonym failures rather than identifier failures, a local
  embedding layer would be worth revisiting (but it still needs a binary/model
  dependency and an owner decision).
- If the store grows beyond about 10^5 records or the dominant queries become
  multi-hop entity questions, a graph projection or a different index may be
  justified. `knowledge_graph.py` already gives the explicit-edge projection;
  a SQLite recursive CTE should be tried before a graph database.
- If FTS5 query latency exceeds 100 ms at 10^4 records on the target hardware,
  the index or the query recipe is wrong; measure before adding infrastructure.
- If agents produce many drafts but users reject most of them, the extraction
  format is wrong; simplify the block or stop generating drafts.

## 6. Sources

All URLs were opened or returned by the search/fetch tools on 2026-12-09 unless
a different access date is noted. Dates are the publication or submission dates
shown by the source. A page marked "undated" had no visible date; the access
date is the only date I can honestly give.

### 6.1 Agent memory systems

- **[S1]** Packer et al., "MemGPT: Towards LLMs as Operating Systems",
  arXiv:2310.08560, submitted 2023-10-12, v2 2024-02-12.
  https://arxiv.org/abs/2310.08560 (HTML v2:
  https://arxiv.org/html/2310.08560v2). [PP]
- **[S2]** Letta, "Memory Blocks: The Key to Agentic Context Management",
  2025-05-14. https://www.letta.com/blog/memory-blocks/. [V]
- **[S3]** Letta, "Agent Memory: How to Build Agents That Learn and Remember",
  2025-07-07. https://www.letta.com/blog/agent-memory/. [V]
- **[S4]** Letta, "Sleep-time Compute", 2025-04-21.
  https://www.letta.com/blog/sleep-time-compute/. [V]
- **[S5]** Lin et al., "Sleep-time Compute: Beyond Inference Scaling at
  Test-time", arXiv:2504.13171, 2025-04-17.
  https://arxiv.org/abs/2504.13171. [PP]
- **[S6]** Chhikara et al., "Mem0: Building Production-Ready AI Agents with
  Scalable Long-Term Memory", arXiv:2504.19413, 2025-04-28.
  https://arxiv.org/abs/2504.19413. [PP, vendor authors]
- **[S7]** Mem0 docs, "How Mem0 Works", undated; accessed 2026-12-09.
  https://docs.mem0.ai/core-concepts/how-it-works. [V]
- **[S8]** Mem0 docs, "Memory Evaluation", undated; accessed 2026-12-09.
  https://docs.mem0.ai/core-concepts/memory-evaluation. [V]
- **[S9]** Mem0 README, "New Memory Algorithm (April 2026)", undated beyond
  that label; accessed 2026-12-09.
  https://github.com/mem0ai/mem0/blob/main/README.md. [V]
- **[S10]** Xu et al., "A-MEM: Agentic Memory for LLM Agents",
  arXiv:2502.12110, 2025-02-17, v11 2025-10-08; NeurIPS 2025.
  https://arxiv.org/abs/2502.12110. [PR]
- **[S11]** Park et al., "Generative Agents: Interactive Simulacra of Human
  Behavior", arXiv:2304.03442, 2023-04-07; CHI 2023,
  https://doi.org/10.1145/3586183.3606763, 2023-10-20.
  https://arxiv.org/abs/2304.03442. [PR]
- **[S12]** Cognee docs, "Cognify", undated; accessed 2026-12-09.
  https://docs.cognee.ai/core-concepts/main-operations/legacy-operations/cognify.
  [V]
- **[S13]** Cognee docs, "Architecture", undated; accessed 2026-12-09.
  https://docs.cognee.ai/core-concepts/architecture. [V]
- **[S14]** Cognee docs, "Entity Deduplication", undated; accessed 2026-12-09.
  https://docs.cognee.ai/guides/memify-entity-deduplication. [V]
- **[S15]** Cognee docs, "DataPoints", undated; accessed 2026-12-09.
  https://docs.cognee.ai/core-concepts/building-blocks/datapoints. [V]
- **[S16]** Claude Code docs, "How Claude remembers your project", undated;
  accessed 2026-12-09. https://code.claude.com/docs/en/memory. [V]
- **[S17]** Claude Code docs, "Explore the context window", undated; accessed
  2026-12-09. https://code.claude.com/docs/en/context-window. [V]
- **[S18]** Anthropic, "Effective context engineering for AI agents",
  2025-09-29.
  https://www.anthropic.com/research/effective-context-engineering-for-ai-agents.
  [V]
- **[S19]** Anthropic, "Memory tool", undated; accessed 2026-12-09.
  https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool. [V]
- **[S20]** AGENTS.md, "A simple, open format for guiding coding agents",
  undated; accessed 2026-12-09. https://agents.md/. [C]
- **[S30]** Rasmussen et al., "Zep: A Temporal Knowledge Graph Architecture for
  Agent Memory", arXiv:2501.13956, 2025-01-20.
  https://arxiv.org/abs/2501.13956. [PP, vendor authors]
- **[S29]** Zhong et al., "MemoryBank: Enhancing Large Language Models with
  Long-Term Memory", arXiv:2305.10250, 2023-05-17; AAAI 2024,
  https://doi.org/10.1609/aaai.v38i17.29946, 2024-03-24.
  https://arxiv.org/abs/2305.10250. [PR]

### 6.2 Evaluations and benchmarks

- **[S25]** Wu et al., "LongMemEval: Benchmarking Chat Assistants on Long-Term
  Interactive Memory", arXiv:2410.10813, 2024-10-14; ICLR 2025.
  https://arxiv.org/abs/2410.10813. [PR]
- **[S26]** Ji et al., "LongMemEval-V2: Evaluating Long-Term Agent Memory
  Toward Experienced Colleagues", arXiv:2605.12493, 2026-05-12.
  https://arxiv.org/abs/2605.12493. [PP]
- **[S27]** Hu, Wang and McAuley, "Evaluating Memory in LLM Agents via
  Incremental Multi-Turn Interactions", arXiv:2507.05257, 2025-07-07; ICLR
  2026.
  https://arxiv.org/abs/2507.05257. [PR]
- **[S28]** "Bookkeeping, Composition, or Unreachable Gold? Reading
  MemoryAgentBench's Conflict-Resolution Scores Against a Frozen Last-Write
  Resolver", arXiv:2610.09193, 2026-10-06.
  https://arxiv.org/html/2610.09193. [PP, single analysis]
- **[S31]** Thakur et al., "BEIR: A Heterogeneous Benchmark for Zero-shot
  Evaluation of Information Retrieval Models", arXiv:2104.08663, 2021-04-17;
  NeurIPS 2021. https://arxiv.org/abs/2104.08663. [PR]
- **[S32]** Li et al., "CoIR: A Comprehensive Benchmark for Code Information
  Retrieval Models", ACL 2025.
  https://aclanthology.org/2025.acl-long.1072/. [PR]
- **[S33]** Li, "Findable then Explainable: Retrieval-Summary Integration for
  Code Intelligence on a Lightweight CodeSearchNet Subset",
  https://doi.org/10.69987/jacs.2024.40706, 2024-07-19. [O: small journal,
  paired-pool protocol, supplementary]
- **[S35]** Hong, Troynikov and Huber, "Context Rot: How Increasing Input
  Tokens Impacts LLM Performance", Chroma, 2025-07-14.
  https://www.trychroma.com/research/context-rot. [O]
- **[S36]** Liu et al., "Lost in the Middle: How Language Models Use Long
  Contexts", arXiv:2307.03172, 2023-07-06; TACL 2024,
  https://doi.org/10.1162/tacl_a_00638.
  https://arxiv.org/abs/2307.03172. [PR]

### 6.3 AGENTS.md and context files

- **[S21]** Lulla et al., "On the Impact of AGENTS.md Files on the Efficiency
  of AI Coding Agents", arXiv:2601.20404, 2026-01-28.
  https://arxiv.org/abs/2601.20404. [PP]
- **[S22]** Gloaguen et al., "Evaluating AGENTS.md: Are Repository-Level
  Context Files Helpful for Coding Agents?", arXiv:2602.11988, 2026-02-12
  (HTML v3 2026-09-29). https://arxiv.org/abs/2602.11988. [PP]
- **[S23]** Khatri, "Do Context Files Help Coding Agents? A Two-Agent Ablation
  Study on Real Repositories", REALM 2026, 2026-10-29.
  https://aclanthology.org/2026.realm-1.5.pdf. [PR]
- **[S24]** Arabat and Sayagh, "Toward Instructions-as-Code: Understanding the
  Impact of Instruction Files on Agentic Pull Requests",
  https://doi.org/10.1145/3793302.3793601, 2026-06-11. [PR]

### 6.4 Graph and RAG cost evidence

- **[S37]** Edge et al., "From Local to Global: A Graph RAG Approach to
  Query-Focused Summarization", arXiv:2404.16130, 2024-04-24.
  https://arxiv.org/abs/2404.16130. [PP]
- **[S38]** Microsoft Research, "LazyGraphRAG: Setting a new standard for
  quality and cost", 2024-11-25.
  https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/.
  [V]
- **[S39]** Stamatescu, "GraphRAG Costs Explained: What You Need to Know",
  Microsoft Community Hub, 2024-08-06.
  https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/graphrag-costs-explained-what-you-need-to-know/4207978.
  [V]

### 6.5 SQLite and lean implementations

- **[S34]** SQLite, "SQLite FTS5 Extension", undated; accessed 2026-12-09.
  https://sqlite.org/fts5.html. [C]
- **[S40]** Basic Machines, "Basic Memory" repository, created 2024-12-02;
  4,883 stars when accessed 2026-12-09.
  https://github.com/basicmachines-co/basic-memory. [C]
- **[S41]** Basic Memory, "Technical Information", undated; accessed
  2026-12-09. https://basicmachines.mintlify.app/technical/technical-information.
  [V]
- **[S42]** Itaru372, "shared-agent-memory: zero-dependency, local-first shared
  memory harness (Markdown + Git + SQLite FTS5 + MCP + Hooks)", created
  2026-12-06; 1 star when accessed 2026-12-09.
  https://github.com/Itaru372/shared-agent-memory. [C, existence proof only]

### 6.6 Local code and project sources

- `src/agent_sync/knowledge.py` (read in full; line references in section 1).
- `src/agent_sync/models.py` (knowledge validation, statuses, review reasons).
- `src/agent_sync/context.py` (snapshot formatting, limits, scope ranking).
- `src/agent_sync/core.py` (`snapshot_data`, `_INIT_FILES`).
- `src/agent_sync/hooks.py` (`_snapshot_data`, knowledge file reads).
- `src/agent_sync/db.py` (`knowledge_revisions` schema, append-only triggers).
- `src/agent_sync/knowledge_graph.py` (path identity note, derived graph).
- `Docs/Architecture.md` D2, D4, D10, D13, D15-D19, D23, D25.
- `AGENTS.md` (stdlib-only, no outbound network or LLM calls).

## 7. Acceptance checklist and actual results

### 7.1 Acceptance criteria

| # | Criterion | Result |
| --- | --- | --- |
| 1 | Handoff exists with every required section and dated source URLs | Met. Sections: executive summary (top), current-design failures with code (section 1), three ranked proposals with schema/tradeoffs/migration/tests (section 3), single most surprising finding (section 4), sources with dates/URLs (section 6). |
| 2 | Proposals concrete enough to implement without further research | Met as a design: exact DDL, trigger, query SQL, function signatures, JSON formats, file formats, migration steps, test names and expected outcomes. Implementation still needs ordinary engineering and the two architecture decisions flagged in section 5.1 item 7. |
| 3 | Opinion and evidence labelled separately | Met. Source labels [PR]/[PP]/[V]/[O]/[C] mark evidence; [Opinion] and [Proposal] mark my judgments and designs. Every quantitative claim names its source. |

### 7.2 Required tests

The task says: "None (read-only research)." I ran no application test suite
because no application code changed. I did run these read-only checks:

| Check | Command (summarised) | Actual result |
| --- | --- | --- |
| SQLite version and FTS5 availability | Python `sqlite3` in-memory: version, `PRAGMA compile_options`, `CREATE VIRTUAL TABLE ... USING fts5` | SQLite 3.50.4; `ENABLE_FTS5` true; create succeeded |
| Knowledge store size | Read-only `sqlite3` query of `.agent-sync/runtime/state.db` | 0 distinct knowledge IDs, 0 revisions, 67 events |
| Project document count | `ls Docs/Handoffs`, `Docs/Tasks`, `Docs/Plans`, `.agent-sync/knowledge` | 70 handoffs, 75 tasks, 2 plans, 4 knowledge files |
| Web access | Exa MCP search and fetch calls used throughout | Worked; no permission denials, no failed fetch |

The knowledge-store count is a snapshot. It is reported as an observation, not
as a controlled before/after measurement. The database may have been recreated.

### 7.3 Changed files

Only `Docs/Handoffs/SEARCH-009-memory-systems-lean.md` (new). No source, test,
configuration, architecture, task, README, or other existing file was modified.
No commit was made. No delegation was started.

### 7.4 Read-back

The file was written and then read back in full before this checklist was
finalised. The section headings and source list above match the file's actual
contents.

### 7.5 Remaining risk

The largest risk is that the proposals are correct engineering for a problem
that the team does not yet have evidence it will act on: with 0 records, the
binding constraint may be incentive and workflow, not retrieval. Proposal 2 is
the one that directly attacks that, and its success metric is drafts reviewed
per week, not records stored. The second risk is that the repository's
multi-worktree sharing makes document indexing and merge application subtler
than the single-worktree tests show; the `(worktree, path)` and
expected-revision rules are designed for it but are not proven in a live
multi-worktree run.