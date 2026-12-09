# KNOWLEDGE-001: project knowledge database plan

Status: proposal for the user's decision. Not binding. `Docs/Architecture.md`
wins where they differ; any decision below needs an Architecture entry (next
free ID is D34) before code starts.

Date: 2026-12-09. Sources: `Docs/Handoffs/SEARCH-007-staleness-provenance.md`,
`SEARCH-008-collisions-merge.md`, `SEARCH-009-memory-systems-lean.md`
(exploratory DeepSeek research, one divergent angle each). Their reports are
claims. The "Verified locally" lines below were checked against the code and
database on this date; everything else from the handoffs is marked as
unverified.

## 1. Problem

Agents lose, duplicate and contradict project knowledge. Handoffs, plans,
task files and Architecture drift apart, and no agent can find the current
answer reliably.

### Verified locally

- The knowledge store is **empty**: `agent-sync knowledge list --all` returns
  0 records, while the project holds about 70 handoffs, 75 task files and 67
  events (counts from SEARCH-009; the 0 is re-checked).
- Review flags only look at paths: `knowledge.py:162-167` flags a record when a
  later event changed one of its listed `files`, or invalidated its ID. It never
  compares content.
- Writes are whole-record with a revision check (`put_knowledge`,
  `knowledge.py:242`). A stale revision is a hard error with no merge path.
- Search is the existing CLI substring search; injected context is a character
  budget (`context.py`), not a ranked query result.
- The scanner already computes `sha256` content digests (`scanner.py`), and
  detection stores claim digests. Knowledge never uses them.
- The schema is at 4 migrations (`db.py`, `MIGRATIONS = [_M1.._M4]`).

### Main conclusion

The first problem is that knowledge never gets **in** to the database and
cannot be **found** reliably. Merge, branching and graph machinery would be
built for a store that has no records. The plan therefore orders work by
"get knowledge in, find it, notice when it rots", and defers conflict
machinery until real concurrent record writes exist.

## 2. What the three reports agree and disagree on

| Topic | 007 staleness | 008 collisions | 009 lean memory |
|---|---|---|---|
| Core diagnosis | paths, not content | whole-record write unit | nothing consolidates or is ranked |
| Rank 1 | content anchors | field-level patch + 3-way merge | FTS5 recall layer |
| Rank 2 | freshness TTL | branch-per-agent merge | handoff promotion + dedup |
| Rank 3 | bitemporal valid time | leases + fencing | curated `CORE.md` |

Agreement: keep revisions append-only; never let an agent silently overwrite
an accepted record; derive flags instead of storing them; no LLM in AgentSync.
Disagreement: 008 invests in concurrent-write machinery, 009 argues the lean
path captures most of the benefit. This plan sides with 009 on ordering,
because the store is empty, and takes the cheapest idea of 008 (field-level
patches) and the strongest of 007 (anchors).

Evidence worth keeping, with its caveat: in MemoryAgentBench (ICLR 2026, as
reported in SEARCH-009) plain BM25 beat Mem0, Cognee, MemGPT and GraphRAG on
most tasks. This comes from one benchmark summarized by one agent and is **not
independently verified**. It supports starting lean; it does not prove a
graph is useless.

## 3. Design principles

1. Everything new is **derived and rebuildable** from records, events and
   project files, except explicit user decisions. Losing an index loses
   nothing.
2. **Humans promote, agents propose.** Handoffs may become draft records only
   through a recorded step; acceptance stays user-only (D10).
3. Forget by **not injecting**, never by deleting (D4, D16 stay intact).
4. Python 3.11+ stdlib only (SQLite FTS5 is part of the stdlib build, but
   availability is checked at runtime with a fallback). No network, no LLM.
5. Windows and POSIX, paths with spaces, worktrees share one database (D2).
6. The read-only hub never writes (D29); indexing runs from the CLI only.

## 4. Phases

Each phase ships alone, has deterministic tests, and can stop the programme.

### Phase 0: baseline and decisions (small)

- Write D34 (recall index) and D35 (promotion) into Architecture.md after user
  approval. Fix the status line of `Docs/Roadmap.md` at the same time.
- Build a retrieval eval in `evals/` (the harness exists): 20 to 30 fixed
  questions whose answers live in current handoffs/Architecture, scored as
  "correct doc in top 3". Run it against the current substring search to get a
  baseline. No phase below counts as done without beating it.
- Decide the open questions in section 7.

### Phase 1: ranked recall index (rank 1 of 009)

- Migration M5: an FTS5 virtual table over (a) current knowledge records and
  (b) project Markdown (`Docs/**/*.md`, `README.md`, `AGENTS.md`), with
  columns `source_kind`, `source_ref` (relative path or record ID),
  `digest` (content hash) and `title`/`body`.
- `agent-sync index [--rebuild]` fills it incrementally by digest; it is
  derived, so a dropped table is recreated. If FTS5 is unavailable, report it
  and fall back to the current substring search.
- `agent-sync knowledge search` and the MCP tools return ranked hits with
  source and digest. Hook injection is unchanged in this phase.
- Tests: deterministic ranking on a fixture corpus, rebuild equals incremental,
  Windows path with spaces, FTS5-missing fallback, no write on a read-only open.
- Success: eval from Phase 0 beats baseline.

### Phase 2: promotion and dedup (rank 2 of 009)

- `agent-sync knowledge promote PATH` proposes draft records from a handoff
  (explicit headings or a fixed template, not LLM extraction), with the handoff
  path as evidence. Output is a list for the user or agent to confirm; nothing
  is written without confirmation.
- Dedup by normalized statement fingerprint (exact), plus a "similar existing
  records" list from the Phase 1 index for the human to judge. No automatic
  merge.
- Make the Task template require a "Knowledge to record" section so handoffs
  are promotable. Seed the store from the most important existing handoffs.
- Tests: promote is idempotent, fingerprint dedup, user confirmation required,
  accepted records untouched.
- Open risk: unreviewed promotion could flood the store with low-value drafts;
  cap drafts per run and show them as drafts, never as accepted facts.

### Phase 3: content anchors (rank 1 of 007)

- Migration M6: `knowledge_anchors(knowledge_id, revision, path, digest,
  recorded_at_event)`, written at `put_knowledge` time using the scanner's
  digest of the cited file (path stays project-relative with `/`, D11).
- New derived flag `anchor_changed` next to D18's `files_changed`: true when
  the digest now differs. Verify-on-read where the file is readable; unreadable
  files keep the last state (D14). Formatting-only edits will flag; accept that
  for now and measure the noise before adding normalization.
- Closes the read-then-write gap: the anchor captures content at write time,
  not the event number.
- Tests: change a file, flag appears; revert the file, flag clears; confirming
  re-anchors; large files using the `stat:` digest; multi-worktree paths.

### Phase 4: freshness and the core card (rank 2 of 007, rank 3 of 009)

Optional, decided after measuring Phases 1 to 3.

- Freshness classes (for example `permanent`, `design`, `status`) with derived
  review-by ages; stale records are demoted in injection, never removed.
- A short user-curated core card (`.agent-sync/knowledge/CORE.md`, D13) that is
  always injected; items demote by age or when their anchors change.

### Phase 5: field-level patch (cheap part of 008)

- `agent-sync knowledge patch ID --revision N --field value` merges only named
  fields, so an agent holding a one-line view cannot clear `evidence`, `files`
  or `rationale`. Same revision check, same append-only history.
- A conflict is still a hard error in this phase. A conflict queue is not
  built until real conflicts show up in the events.

### Deferred, with the condition to revisit

| Idea | Revisit when |
|---|---|
| Branch-per-agent knowledge + merge queue | several agents routinely write the same records and Phase 5 conflicts appear in events |
| Topic leases and fencing tokens | same condition, and conflicts are write races, not field loss |
| Bitemporal valid time and as-of queries | a concrete need for "what was true at revision N" appears |
| `knowledge_graph.py` integration | graph queries are requested; the existing module stays as is (graph CLI is explicit future work) |
| Vector or graph databases | the BM25 eval shows a measurable recall gap the index cannot close |

## 5. Unified roadmap proposal

`Docs/Roadmap.md` is stale (it names an old commit and contradicts itself on
the hub token display). It should be rewritten as one table with a status per
line (done, in progress, planned, deferred, dropped), and include:

1. Done: M1 to M4, delegation, MCP, hub with prompts and live messages, token
   and elapsed display, metrics, graph module.
2. Planned, in order: Phase 0 to Phase 3 of this plan, then the known bugs
   (blocked outcome logged as `task_completed`, `start --model <route>`,
   `setup_cache.json` keyed by worktree), then the headless `agy` runner.
3. Decisions waiting on the user: optional xdist, benchmark serialization,
   history scrub of the old `hooks.json` path, Phase 4 go/no-go.
4. Deferred and dropped: the table above, the proposal's postponed items, and
   subscription-backed Gemini delegation (ruled out, SEARCH-006).
5. Stated non-issues: the user closed the AUDIT-001 items (`session_counts`,
   `fit_lines`, helper consolidation, eval relabel).

## 6. Risks

- **Index drift:** a derived index can lag edits. Use digests and an
  `index --check` that reports stale entries; never trust it as authoritative.
- **Hub and read-only:** D29 forbids the hub from migrating or writing. The
  hub should read the index if present and say so if not.
- **Worktrees:** one shared database (D2) means index entries must carry the
  worktree-relative path and not claim cross-worktree identity.
- **Promotion noise:** see Phase 2. Measure acceptance rate of drafts before
  scaling.
- **Report reliability:** the three handoffs are 1,273, 2,076 and 1,924 lines
  of single-agent research. Treat benchmark numbers and the 2026 preprint
  figures as leads to verify, not facts.

## 7. Open questions for the user

1. Index inside `state.db` (one file, shared across worktrees) or a separate
   `index.db` (can be deleted freely, avoids touching the migration chain)?
   Recommendation: separate file, because it is derived.
2. Which Markdown trees are indexed (Handoffs and Tasks are large and
   historical)? Recommendation: index all, tag by kind, rank Architecture and
   accepted records higher.
3. Is promotion done by the delegating agent (as now), by the user, or by a
   dedicated review step? Recommendation: proposed by agents, confirmed by
   the user.
4. Phase 4 and 5 go/no-go after the Phase 1 to 3 results.

## 8. Not done in this document

No code, schema or Architecture.md change was made. The claims in the three
handoffs were not independently verified beyond the local checks listed in
section 1. Nothing here has been run or tested.
