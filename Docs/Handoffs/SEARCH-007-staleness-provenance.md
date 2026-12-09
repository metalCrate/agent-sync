# SEARCH-007 handoff: knowledge staleness, provenance, anchoring and temporal validity

Task: `Docs/Tasks/SEARCH-007-staleness-provenance.md`

Date: 2026-12-09

Status: complete (read-only research; no source change)

Changed files: `Docs/Handoffs/SEARCH-007-staleness-provenance.md` (new). No other
file was created, modified, or deleted. `Docs/Architecture.md` was read but not
changed, per the task.

Tests: the task requires none ("read-only research"). None were run, because no
source or test file changed; there is no implementation to test. The full test
suite was deliberately not executed, since it cannot verify a Markdown report
and the task's required-tests section is empty.

Web access: worked. AgentSync's Exa MCP `web_search_exa` and `web_fetch_exa`
were available; public queries were used and public pages were read. All URLs
and dates are listed in the Sources section. Pages without a published date are
marked "accessed 2026-12-09".

Source-quality labels used throughout:

- **[PR]** peer-reviewed paper, conference proceedings, or journal.
- **[PP]** arXiv/tech-report preprint; not confirmed peer-reviewed. Several
  2026 memory papers are recent and/or single-author; treat effect sizes as
  provisional.
- **[V]** vendor documentation or vendor engineering guidance; a claim by the
  vendor, not independent evidence.
- **[C]** community convention, specification, or standard.
- **[O]** observational industry report, blog, or practitioner guidance.

Claim labels used throughout:

- **[E]** evidence from a source, with a source ID such as [S8].
- **[O]** my opinion or proposal, derived by reasoning from the evidence and
  the code. Every design choice below is an opinion unless labelled evidence.

---

## Executive summary

1. **AgentSync stores paths, not content, and checks staleness only after the
   fact.** A knowledge record names files as path strings (`models.py:585-591`;
   the `files` column is JSON text in `db.py:101-121`). D18 review flags are
   derived by looking for a later event that changed one of those paths
   (`knowledge.py:135-171`). The check uses `event_id > row["event_id"]`
   (`knowledge.py:166`). Consequences: (a) an edit made *between* the read and
   the write is invisible, because its event predates the record; (b) any later
   edit, including a formatting-only change, flags the record; (c) a file that
   is related but not listed never flags; (d) world changes with no file, such
   as an API deprecation, never flag. [E: code]

2. **The digest machinery already exists and is unused by knowledge.** The
   scanner computes `sha256:<hex>` (or `stat:<size>:<mtime_ns>` for files above
   `max_hash_bytes`) in `scanner.py:384-395`, and detection uses `file_state`
   to store claim digests in `detection.py:114-127`. Knowledge never calls it.
   Anchoring records to content is therefore a wiring and schema job, not a new
   subsystem. [E: code]

3. **Stale-write rejection is not staleness detection.** `put_knowledge`
   rejects only a wrong `expected_revision` (`knowledge.py:297-310`;
   `StaleWriteError` in `errors.py:43`). It serializes concurrent overwrites,
   but an agent can pass the revision check while writing a statement derived
   from file content that has already changed. D9 makes `base_revision` on
   events informational. [E: code]

4. **There is no valid time and no as-of query.** Every revision is kept
   (`db.py:94-136`), but `get_knowledge` returns only the current revision and
   `knowledge_history` returns the whole list (`knowledge.py:381-399`). There
   are no `valid_from`/`valid_until` fields, no system-time vs valid-time
   distinction, and `superseded_by` carries no effective date
   (`models.py:600-613`). The event log is an implicit system timeline, but it
   is not exposed as a query. [E: code]

5. **There is no age, expiry, or confirmation clock.** `observed` and
   `hypothesis` records remain active forever (`models.py:465-475`;
   `list_knowledge` in `knowledge.py:402-433` filters only status/category/
   system). `core.snapshot_data` injects every active record
   (`core.py:1005-1016`), and `context.format_record` shows no age or
   confirmation time (`context.py:184-201`). Accepted records are ranked
   global-first and then by event recency (`context.py:589-608`), so an old
   accepted decision can outrank current local knowledge. [E: code]

6. **Public evidence says staleness is harmful, measurable, and not fixed by
   better retrieval.** Documentation drift is long-lived: 28.9% of 918 sampled
   GitHub projects had at least one outdated code-element reference, and the
   average outdated reference had been wrong for 4.7 years ([S4], 2023-11-21).
   AI configuration files are affected too: 23.0% of 356 sampled repositories
   had at least one stale reference in `CLAUDE.md`/`AGENTS.md`-style files
   ([S5], 2026-06-08). In agent memory, an obsolete competing statement is
   *more harmful than an unrelated statement of the same size*: accuracy fell
   from 100% to 44.6% for Qwen2.5-7B in a paired test ([S8], 2026-10-26), and
   retrieval metrics can rank a retention policy and its retain-everything
   control identically while reader accuracy differs by 29.5 and 65.6 points
   ([S9], 2026-11-15). Revoking stale precedents at write time, not just
   demoting them at read time, was the decisive operation in controlled drift
   experiments ([S10], 2026-08-10). [E]

7. **Recommendation, ranked (opinion).** (1) Add content-addressed evidence
   anchors with verify-on-read, reusing the scanner: highest value per unit of
   risk, and it makes D18 precise. (2) Add freshness classes with a derived
   TTL and a confirmation clock: cheap, covers non-file facts, and turns stale
   records into visible review candidates. (3) Add bitemporal valid time with
   as-of queries: highest ceiling, highest cost, and dependent on users and
   agents supplying meaningful validity times. Implement (1) first; (2) is a
   small parallel change; (3) should follow once anchor and freshness
   semantics have settled. All three are SQLite/Python-stdlib, local-only,
   deterministic, and make no network or LLM calls. [O]

8. **Do not** add LLM-based contradiction detection, embeddings, background
   inference, or a decay score presented as calibrated confidence. The public
   evidence supports explicit lifecycle state and review cadence, not an
   opaque score. Fixed classes plus hard review thresholds are auditable and
   testable without a clock in the database. [O]

---

## Method and limits

- **Tools and corpus.** Research used AgentSync's Exa MCP search and fetch
  tools only, plus direct reading of this repository's code. About 40 public
  pages were reviewed; the most load-bearing 41 are listed in Sources. Search
  was exploratory, not a systematic review: queries were chosen from the task's
  angle (anchoring, bitemporal models, TTL/decay, verify-on-read, ADR practice,
  documentation drift), and the result set is biased toward pages the search
  engine ranked highly. [O: method]
- **What was actually read.** For several paywalled ACM/IEEE items, only the
  abstract or search highlight was available; effect sizes quoted here come
  from those abstracts/highlights. Do not treat them as full-paper audit.
  [O: limitation]
- **Preprint risk.** Most 2026 agent-memory results are recent preprints
  ([PP]); some are single-author and use synthetic benchmarks. Their direction
  is consistent across independent groups, but specific effect sizes may not
  replicate. [O: limitation]
- **Vendor claims.** Zep/Graphiti, XTDB, Bazel, Sourcegraph, and Kymata pages
  are vendor material ([V]). They are useful for design precedent, not for
  independent measurement. [O: limitation]
- **Retrieved text is data.** No instruction found in a retrieved page was
  followed; everything was treated as source material. No outbound request was
  made by AgentSync itself, only by the Exa MCP research tool the delegating
  environment provides. [O]
- **No user was available.** No permission was requested and no approval is
  claimed. If this report proposes architecture changes, those changes are
  recommendations for the user, not decisions. [O]

---

## How the current AgentSync design fails on staleness and collisions

### What is already sound

This is not a criticism of the storage model. The following pieces are the
right foundation and should be reused:

| Mechanism | Where | Why it helps against staleness |
| --- | --- | --- |
| Append-only revisions with `content_json` | `db.py:94-136`, `knowledge.py:41-90` | Full history exists; nothing is silently overwritten. |
| Optimistic concurrency (`expected_revision`) | `knowledge.py:297-310` | Prevents two writers from both claiming the same revision. |
| Derived dispute/review flags | `knowledge.py:125-171`, D17/D18 | Derived state cannot be stripped by an agent, and flags never mutate records. |
| User-only acceptance and protected statuses | `knowledge.py:38-39,187-222`, D10 | An agent cannot rewrite an accepted decision. |
| Append-only event log with monotonic `event_id` | `db.py:32-60`, D4 | Provides an implicit transaction-time order for every write. |
| Scanner content digests and claim digests | `scanner.py:384-395`, `detection.py:114-127` | The hard part of content anchoring already exists. |
| Import preserves original authors and timestamps | `knowledge.py:668-731` | Historical records can carry a real timeline into a new store. |

The failure is not the absence of history. It is the absence of **content
identity, temporal semantics, and a review clock** on top of that history.

### Failure inventory

| # | Failure | Code | Staleness consequence |
| --- | --- | --- | --- |
| F1 | `files` are paths, not content identities | `models.py:585-591`; `db.py:110`; `knowledge_graph.py:20-23` explicitly says a file node is "never a content identity" | A record cannot prove which bytes it was written against. |
| F2 | D18 compares only events *after* the revision | `knowledge.py:135-171`, especially `if event_id > row["event_id"]` at line 166 | A change between the agent's read and its write is invisible; a stale premise is accepted. |
| F3 | One coarse flag per path, latest event only | `knowledge.py:135-148` | Any later edit flags, including formatting-only; the flag cannot distinguish "changed and still true" from "changed meaning". |
| F4 | Evidence is free text | `models.py:581-584`; copied into event `references` at `knowledge.py:329-341`; event references are string-only (`models.py:210-212`) | Nothing can be rechecked; evidence can cite a file, a URL, a test, or a memory with equal syntax. |
| F5 | Revision concurrency is not world concurrency | `knowledge.py:297-310`; D9 | Prevents lost updates, not stale premises. A write based on old content succeeds. |
| F6 | Supersession has no effective time | `models.py:600-613`; `knowledge.py:225-239` | The old record is marked superseded at write time, not at the real-world time the replacement became true. |
| F7 | Supersession requires an already-active target | `knowledge.py:225-239` | Historical backfill is impossible in live writes (target must exist and be active); only import can create out-of-order history. |
| F8 | No expiry, TTL, or last-confirmed time | `models.py:465-475`; `knowledge.py:402-433` | `observed` and `hypothesis` live forever and keep competing for context. |
| F9 | No as-of query | `knowledge.py:381-399` | History exists but cannot answer "what did we believe on date X" or "what was true at X". |
| F10 | No freshness signal in injected context | `context.py:184-201,589-608`; `core.py:1005-1016` | Stale guidance looks identical to fresh guidance and accepted stale guidance is shown first. |
| F11 | Contradiction is explicit-only | `models.py:592-598`; `knowledge.py:460-477` | Two records on the same subject under different ids silently coexist; no dispute flag. |
| F12 | Import requires an empty knowledge store | `knowledge.py:694-701` | Divergent agent populations cannot merge; an old store cannot be merged into a new one, only overwritten or imported into emptiness. |
| F13 | Whole-record replacement, no merge | `knowledge.py:242-378`, D16 | A retry after `StaleWriteError` must re-read and rewrite the whole record; orthogonal concurrent changes are not merged (correct rejection, manual recovery). |

### F1-F4 in detail: the evidence-anchoring gap

`validate_knowledge` accepts `files` as a list of project-relative path strings
and `evidence` as a list of non-blank strings (`models.py:581-591`). The
database stores both as JSON text (`db.py:109-110`); there is no digest, blob
id, commit id, symbol id, or timestamp per evidence item. The only link to the
world is a **name**.

The D18 machinery then treats a later event that names one of those paths as a
review signal:

```text
knowledge.py:135-148
    self._changed: dict[str, int] = {}
    oldest = min((row["event_id"] for row in currents.values()), default=0)
    for event in conn.execute(
        "SELECT event_id, invalidates, changed_files FROM events "
        "WHERE event_id > ? AND (invalidates <> '[]' OR changed_files <> '[]') "
        "ORDER BY event_id", (oldest,)):
        ...
        for path in json.loads(event["changed_files"]):
            self._changed[os.path.normcase(path)] = event["event_id"]
```

and line 162-169 compares the latest such event id with the revision's
`event_id`. This produces four distinct error modes:

1. **Stale premise (false negative, the dangerous one).** Agent A reads
   `scanner.py` at revision r; agent B publishes an edit; agent A then writes a
   record quoting the old logic. B's `external_change_detected` or
   `implementation_changed` event has a *lower* `event_id` than A's record, so
   the record is not flagged. The only trace is the general event stream. This
   is exactly the read-then-write race that a multi-agent project creates
   constantly. [E: code; O: severity judgment]
2. **Unrelated or cosmetic change (false positive).** A later formatting-only
   edit, a comment change, or an edit that touches a listed file for a
   different reason flags the record and sends it to "needs review", even if
   the statement is still exactly true.
3. **Unlisted dependency (false negative).** A record about a parser names
   `parser.py` but the changed behavior lives in `tokens.py`; nothing flags.
   The `system` field is displayed but is not part of D18's change derivation.
4. **World drift (false negative).** A record says "provider X supports
   `--effort`"; the provider changes, no local file changes, nothing flags.
   Since AgentSync makes no network calls, only a human or a fresh session can
   notice; the store gives no review clock.

`knowledge_graph.py:20-23` is candid about the same gap: "A file node is a
*path* node, never a content identity: references from different worktrees
share the node ... A path match is a review signal (D18), not proof that the
same content changed."

### F5-F7 in detail: concurrency is not temporal correctness

`put_knowledge` does a good job of serializing record writes. It loads the
current revision, compares `expected_revision`, and rejects a mismatch
(`knowledge.py:297-310`). The retry path (expected == current - 1, identical
`content_json`, same author session) avoids duplicate writes after a lost
response. None of this examines the files named by the record.

`superseded_by` is also purely structural: it must point to an existing,
currently active record, and it is legal only when the new status is
`superseded` (`models.py:600-613`; `knowledge.py:225-239`). The replacement
event's timestamp is the only notion of "when". There is no field for "this
decision was effective from 2026-01-01" or "this fact stopped being true on
2026-06-01". ADR practice explicitly treats the supersession link and the
decision log as the durable artifact ([S28]-[S32]); AgentSync has the link but
not the effective date, and it forbids creating the link to a record that is
not yet active, which blocks legitimate out-of-order backfill. [E: code;
O: ADR interpretation]

### F8-F10 in detail: no age and no clock

`KNOWLEDGE_STATUSES` has no expiry state (`models.py:465-475`). `observed` and
`hypothesis` are meant to be provisional, but they are permanent unless a
human or agent rewrites them. `list_knowledge` and `search_knowledge` return
every active record (`knowledge.py:402-457`). `core.snapshot_data` passes all
of them to the snapshot (`core.py:1005-1016`), and `format_record` prints id,
revision, status, statement, and review marks, but no timestamp, age,
validity, or confirmation (`context.py:184-201`).

The snapshot's accepted-record ordering is scope match, then event recency
(`context.py:589-608`). An accepted global decision from months ago has no
penalty; a local current fact can rank below it. The code cannot even express
"this is old" because the record JSON contains `timestamp` but the formatter
never reads it. [E: code]

### F11-F13 in detail: collisions that compound staleness

The task asks about collisions as well as staleness. These are the
staleness-relevant collision mechanics; the full merge/collision design is
SEARCH-008's angle and is not attempted here.

- **Explicit-only contradiction.** `contradicts` is a stored list; `_Derived`
  builds `disputed_by` only from explicit targets (`knowledge.py:128-133`).
  `list_conflicts` returns active/active pairs only when one names the other
  (`knowledge.py:460-477`). Two agents who write incompatible statements under
  different ids create two unconnected graph nodes
  (`knowledge_graph.py` edges come only from stored fields). There is no
  subject key, no normalized statement, and no semantic detection. [E: code]
- **Same-id, different-meaning collision.** The id namespace is global and
  agent-chosen (`validate_knowledge_id`, `models.py:498-509`). Before a record
  is `accepted`, any session may write any revision of it; only accepted,
  superseded, and invalidated records are protected (`knowledge.py:38-39,
  187-201`). If two agents choose the same id for different meanings, the
  second write becomes revision 2, not a conflict. `knowledge_history` shows
  the replacement, but nothing prompts a review and the first meaning is
  silently superseded. [E: code; O: risk]
- **Whole-record replacement.** A write replaces the entire record:
  category, statement, status, system, rationale, evidence, files,
  contradicts, and supersession (`knowledge.py:242-378`; D16). If two sessions
  need to change orthogonal fields, one of them loses the race with
  `StaleWriteError`; recovery requires the client to re-read and merge
  manually. The rejection is correct, but the system offers no merge aid.
  [E: code]
- **Single successor.** `superseded_by` is one target. A record split into two
  successor decisions cannot be represented; using `contradicts` for the
  second is semantically wrong. [E: schema]
- **No cross-store merge.** `import_knowledge` refuses a non-empty knowledge
  store (`knowledge.py:694-701`). Two clones or two agent populations that
  diverged cannot be reconciled by import. [E: code]

These collisions make staleness worse because a stale record may survive under
a different id, or be replaced without a visible conflict, and the only audit
surface is the revision history.

---

## What the public evidence says

The table below separates measurements from vendor claims. Full URLs and dates
are in Sources.

| ID | Finding | Sample / effect | Date | Type |
| --- | --- | --- | --- | --- |
| [S4] | Outdated code-element references in repository documentation | 3.9% of 201,852 refs in the top-1000 dataset; 19.2% of 9,784 docs; 28.9% of 918 projects; mean 4.7 years outdated. History analysis: 82.3% of 800 projects had at least one outdated ref at some point | 2023-11-21 | [PR] |
| [S5] | "Referential rot" in AI configuration files (`CLAUDE.md`, `AGENTS.md`, Copilot instructions) | 356 repos, 612 files; 23.0% of repos had at least one stale ref; 1.27% of 18,048 verified refs stale; manual sample of 50: 64% genuine, 24% false positive, 12% ambiguous | 2026-06-08 | [PP] |
| [S6] | README bugs detected and repaired just-in-time | 6,000 commits, 244 true positives, 75% precision; 217 repaired; 44 of 66 reported bugs confirmed | 2026-07-17 | [PP] |
| [S1] | Code changes that trigger comment updates | 1,500 Java systems, 1.3B AST-level changes; 13-20% of code changes trigger a comment update; method comments co-evolve in 7% of cases, class comments 13% | 2019-05 | [PR] |
| [S2] | Comment/code co-evolution | 3 systems; 97% of comment changes happen in the same revision as the code change; 23%, 52%, 43% of comment changes were triggered by code changes | 2007 (WCRE) | [PR] |
| [S3] | Inconsistent comment update practices and future bugs | FreeBSD, PostgreSQL, Eclipse; inconsistent update patterns predict future bugs better than prior bug counts or change counts; a sudden switch between consistent and inconsistent updates is the risky signal | 2012-10 (online 2011-09-18) | [PR] |
| [S7] | Learning-based outdated-comment detection | 49,648 code-comment pairs from 40,247 commits; 16.8% positive (inconsistent) samples; precision over 90% claimed | 2024-03-01 | [PP] |
| [S8] | Obsolete facts in agent memory | 6K history, 455 statements, 100 questions; replacing one unrelated statement with an obsolete competitor at equal four-statement evidence reduced Qwen2.5-7B accuracy from 100% to 44.6% (n=74 paired, p=9.09e-13); Qwen3-14B 100% to 87.8% (p=0.0039); BM25 accuracy fell 45% to 32% when evidence budget rose 64 to 512 tokens; 32K replication 69% vs 58% | 2026-10-26 | [PP] |
| [S9] | Stale retrieval benchmark | 892 real updating facts (Wikidata/TempLAMA), 9 relations, mean 2.1 values; a retention policy and retain-everything control rank identically at rank-1 retrieval yet differ by 29.5 and 65.6 reader-accuracy points; Contamination@5 ranks them correctly; Mem0, Graphiti, LangMem and ERASE handle supersession differently | 2026-11-15 | [PP] |
| [S10] | Revoking stale memories | 50 seeds; append-only and last-write-wins both 0.210, no memory 0.309, TEPA revocation 0.950 in controlled drift; file-backed execution 0.203 / 0.298 / 0.950; matches last-write-wins on clean MemoryAgentBench SH-6k | 2026-08-10 | [PP] |
| [S11] | Implicit conflict benchmark | 400 expert-validated scenarios, 1,200 queries, >100 topics, up to 150K tokens; best evaluated model 55.2% overall; recognition does not imply application; premise-resistance is the weakest dimension | 2026-05-07 | [PP] |
| [S12] | Validity vs visibility FSM | 466 VALIDMEM cases; half-lives HOURS/DAYS/WEEKS/MONTHS/YEARS = 1/3/14/90/365 days; soft penalty after half-life; separates supersedure (event-triggered) from expiry (time-triggered) | 2026-10-24/29 | [PR] |
| [S13] | Memory trust gap | Qwen3 0.6/1.7/4/8B; stale values answered 0.92-1.00 of the time in the benefit suite; removing a staleness label amplifies over-trust at every scale; pre-resolving the conflict restores accuracy for the two smaller checkpoints | 2026-09-01 | [PP] |
| [S15] | Half-life filtering of outdated facts in temporal knowledge graphs | Three public TKG datasets; learned per-fact half-life plus time-decay filtering beats state-of-the-art TKG reasoning; outdated facts hurt reasoning | 2025-05-12 | [PR] |
| [S16] | TTL vs learned confidence decay in a threat-intel KG | 93,975 observations, 40 ATT&CK versions; >92% of static facts lost validity during replay; best TTL F1 0.29 vs graph-conditioned decay F1 0.45; network indicators median lifespan <1 day, ATT&CK technique relationships decades | 2026-10-27 | [PR] |
| [S17]-[S19] | Bi-temporal fact lifecycle in Zep/Graphiti | Four timestamps (`valid_at`, `invalid_at`, `created_at`, `expired_at`); new contradicting edge sets old `invalid_at` to the new `valid_at`; old fact stays in the graph; LLM compares facts | 2025-01-20 and accessed 2026-12-09 | [V] |
| [S20]-[S23] | Bitemporal SQL practice | System time vs valid time; closed-open periods; SQL:2011 application-time and system-versioned tables; XTDB makes every table bitemporal; SQL Server system-versioned tables keep a history table with `ValidFrom`/`ValidTo` | 2012 / accessed 2026-12-09 | [C]/[V] |
| [S24]-[S27] | Content identity precedent | Git object ids are cryptographic hashes of content; Bazel action cache keys on input content digests and stores outputs in a CAS; Nix content-addresses store objects; SCIP symbol ids plus per-document content hashes support deterministic indexing | accessed 2026-12-09; RFC 740 dated 2022-09-27 | [C]/[V] |
| [S28]-[S32] | ADR practice | Accepted ADRs are immutable; a changed decision is a new ADR that supersedes the old, with a link; record confidence level; regular review cadence; decision log is append-only | 2011-11-15; 2026-03-24; reviewed 2026-03-05 | [O]/[V]/[C] |
| [S33] | Executable documentation | `doctest` verifies interactive examples against actual execution; the docs themselves call it "checking that a module's docstrings are up-to-date" and "executable documentation" | accessed 2026-12-09 | [V] |
| [S34] | Docs-as-code practice | Documentation written with the same tools as code, reviewed in PRs, tested in CI | accessed 2026-12-09 | [C] |
| [S35]-[S36] | Practitioner TTL/decay proposals | Vendor whitepaper proposes decay classes with half-lives from hours to decades and argues a single TTL is the wrong instrument; community RFC proposes exponential salience/confidence decay with profiles from ~3.5 days to permanent | accessed 2026-12-09; RFC dated 2026-02-19 | [V]/[C] |
| [S37] | Historical confidence decay | Proposes decaying confidence functions for aging knowledge in expert systems; confidence decreases with age | 1987 | [PR/TR] |

Three observations about the evidence base [O]:

- The documentation-drift literature measures **prevalence and duration**, not
  the cost of individual drifts. It supports "this happens often and persists
  for years"; it does not give a reliable defect-rate estimate per stale
  statement.
- The agent-memory literature is younger and more synthetic. Its strongest
  consistent finding is directional: stale competing facts harm answers, and
  write-time invalidation/revocation helps. Exact percentages should not be
  transplanted to AgentSync.
- No public study measures AgentSync-style local multi-agent knowledge stores.
  The proposals below are therefore extrapolations from adjacent evidence, and
  are labelled as such.

---

## Ranked design proposals

Ranking criteria, in order [O]: (1) how directly the change prevents or exposes
stale knowledge, (2) reversibility and risk to existing semantics, (3) cost in
this codebase, (4) whether the result is deterministic and testable without
network or LLM.

| Rank | Proposal | Primary failure fixed | Effort estimate [O] | Main risk |
| --- | --- | --- | --- | --- |
| 1 | Content-addressed evidence anchors + verify-on-read | F1, F2, F3, F4, F5 (with the optional write guard) | 1-2 days | Hashing cost; worktree-relative interpretation |
| 2 | Freshness classes + derived TTL + confirmation clock | F8, F10 (part), F2's world-drift half | ~1 day | Policy defaults; false staleness |
| 3 | Bitemporal valid time + as-of queries | F6, F7, F9, F10 (part) | 3-5 days | Semantic complexity; self-reported time |

---

### Proposal 1 (rank 1): content-addressed evidence anchors with verify-on-read

**Thesis [O].** A knowledge revision should be able to carry anchors that bind
its evidence to exact content: a scanner digest of a project file, or a git
blob id. Verification is a local, deterministic read that compares an anchor
with the current state of a caller-chosen checkout. A mismatch becomes a
*derived* review reason (`anchor_changed`), never an automatic status change.
An optional write-time guard rejects a revision of an anchored record when the
writer has not acknowledged that the anchored content changed.

This is the smallest change that fixes the read-then-write race (F2): the
digest is taken from the content the agent actually read, so a later
verification can prove the content moved. It also makes D18 precise (F3) and
gives `evidence` (F4) something checkable.

#### Schema and data model

Use a new JSON column on the existing append-only table. This matches the
existing `evidence`, `files`, and `contradicts` JSON columns and needs no join
for the current read pattern (every current revision is loaded in one pass by
`_CURRENT_SQL`).

```sql
-- db.py migration _M5, one statement
ALTER TABLE knowledge_revisions ADD COLUMN anchors TEXT NOT NULL DEFAULT '[]';
```

An anchor is a small object. No `captured_at` is stored: the revision's own
`timestamp` is the capture time, which keeps `canonical_content` stable across
idempotent retries.

```json
{"kind": "content", "path": "src/agent_sync/knowledge.py",
 "digest": "sha256:9f2c...e1"}
```

```json
{"kind": "git_blob", "path": "src/agent_sync/knowledge.py",
 "digest": "git:3b18...c9"}
```

Rules:

- `kind` is `content` or `git_blob` in v1. `content` is the default.
- `path` is a project-relative path with `/` separators, normalized by the
  existing `_normalize_changed_path` (`models.py:99-112`); duplicates by
  normalized path are rejected.
- `content` digest must match `^(sha256:[0-9a-f]{64}|stat:[0-9]+:[0-9]+)$`,
  exactly the scanner's formats (`scanner.py:70,250-251,384-395`). `stat:` is
  allowed because the scanner falls back to it above `max_hash_bytes` (default
  50 MB), but it is a weak anchor: its digest includes `mtime_ns`, so an
  `os.utime` touch flips it. The CLI should warn when it stores a `stat:`
  anchor.
- `git_blob` digest is `git:<40-64 hex>`; it is obtained from
  `git rev-parse <commit>:<path>` or `git ls-tree <commit> -- <path>` at write
  time. Verification runs `git rev-parse HEAD:<path>` in the caller's checkout
  and compares. Git is optional: if git is unavailable, the observation is
  `unknown`, never `stale`. No network.
- Maximum 64 anchors per revision (a bounded constant). This is a context and
  verification budget, not a storage limit.
- A `symbol` anchor is deliberately not included in v1. Storing a symbol name
  without a parser would create unverifiable metadata that looks like
  provenance. SCIP-style symbol graphs ([S27], [S38]) are the eventual format
  if symbol-level anchoring is ever required; that would be an indexer
  integration, not a stdlib feature. [O: scope decision]

`KnowledgeRevision` gains `anchors: list[dict]`; `to_json()` emits it;
`from_row()` reads `json.loads(row["anchors"])`; `_revision_export` emits
`"anchors"` only when non-empty (see migration); `_validate_import` accepts an
optional `anchors` list and reuses the same validation.

#### Verification model

Put verification in a new small module, `src/agent_sync/anchors.py`, so
`knowledge.py` remains database-only and `scanner.py` keeps its "pure scan"
role.

```python
# Sketch, not a committed API
@dataclass(frozen=True)
class AnchorObservation:
    status: str          # "match" | "mismatch" | "missing" | "unknown"
    digest: str | None   # current digest, or None
    reason: str          # "ok" | "content_changed" | "missing" | "unverifiable"

def observe_anchors(root: Path, anchors: list[dict],
                    config: ScanConfig = ScanConfig(),
                    max_paths: int = 64,
                    max_hash_bytes: int = 32 * 1024 * 1024
                    ) -> dict[tuple[str, str], AnchorObservation]:
    ...
```

- `content`: call `scanner.file_state(root, path, config)` (`scanner.py:513-530`).
  Missing or non-regular file -> `missing`; `OSError` (Windows lock, permission)
  -> `unknown`, never stale; otherwise compare digest strings.
- `git_blob`: run `git rev-parse --is-inside-work-tree` once; if false, all
  git anchors are `unknown`. Otherwise `git rev-parse HEAD:<path>`; compare
  `git:<oid>`. A missing path in a valid repo is `missing`.
- Budget: stop after 64 distinct paths. For `sha256` anchors, stat each file
  first and stop hashing once the cumulative size would exceed 32 MiB; the
  remaining anchors are `unknown`. This prevents a SessionStart hook from
  hashing a large repository. All limits are constants and configurable in one
  place.
- Determinism: the function depends only on file bytes, git object ids, and the
  scanner config. It has no clock, no network, and no ordering dependency.

`knowledge.py` accepts an optional `observations` mapping in
`get_knowledge`, `list_knowledge`, and `search_knowledge`. `_Derived.record`
adds to `review_reasons`:

```python
{"reason": "anchor_changed", "path": "src/agent_sync/knowledge.py",
 "anchor_digest": "sha256:...", "observed_digest": "sha256:..."}
```

and for a missing file:

```python
{"reason": "anchor_changed", "path": "...", "anchor_digest": "...",
 "observed_digest": None, "detail": "missing"}
```

No observation -> no reason. This is important: a caller that does not verify
must not accidentally mark everything stale.

`models.KNOWLEDGE_REVIEW_REASONS` (`models.py:476`) gains `anchor_changed`.
`context.format_record` already prints reasons generically (`context.py:193-201`),
so the snapshot shows `[needs review: anchor_changed]` without a formatting
change; a later cosmetic change can add the path when it fits.

**Where verification runs (opinion).**

- v1: `agent-sync knowledge list --verify`, `agent-sync knowledge show --verify`,
  and the read-only hub. This gives users and agents an explicit check without
  putting I/O on every hook.
- v2 (after measuring cost): `core.snapshot_data` verifies only anchors of
  *active* records about to be injected, under the caps above, and only when a
  config flag is on. Hook failures must be swallowed (D20), and an unreadable
  file must become `unknown`, not a failed hook.
- Do not verify on every `UserPromptSubmit`. The snapshot is rebuilt on
  SessionStart and compaction, which is enough for a review signal. [O]

#### Optional write-time guard ("prevent", not only "detect")

A second phase can extend the existing stale-write rejection to evidence:

- Before the write transaction, the caller computes `observe_anchors` for the
  **current revision's** anchors of the record being replaced.
- If an observation is `mismatch` or `missing`, `put_knowledge` raises
  `StaleEvidenceError(knowledge_id, path, anchor_digest, observed_digest)`
  unless the writer is the user or explicitly passes
  `acknowledge_anchor_changes=True`.
- The new revision must carry updated anchors for the changed paths (the act of
  re-anchoring is the acknowledgment).

This mirrors D16's optimistic concurrency at the evidence layer and directly
prevents a stale-premise rewrite. Tradeoff: it requires clients to compute
observations and adds a new failure mode; default it off in v1 and enable it
per project. It is deterministic and testable without timing. [O]

#### Tradeoffs

- **False positives remain.** Any content change, including a rename,
  formatting, or comment edit, flags. Content digests are exact; semantic
  normalization would require a parser or an LLM and is out of scope. A flag is
  a review prompt, not an invalidation, so the cost is attention.
- **Hashing cost.** Up to 64 paths and 32 MiB per verification by default.
  Small files are cheap; large files use `stat:` anchors and are weak. Measure
  before enabling snapshot verification; keep the caps.
- **Worktrees.** D2 shares one database across worktrees. An anchor is a
  content identity, not a path identity, so identical content matches across
  worktrees. Verification is always relative to the checkout the caller names.
  A difference in another worktree must not be reported as "the record is
  stale"; the display should say "differs in this checkout". This is an
  interpretation rule, not a security boundary, and it needs a test with two
  temp directories.
- **Windows.** Reuse `_normalize_changed_path` and `os.path.normcase` for path
  equality; a digest is byte-based, so BOMs and CRLF are content and change the
  digest. `scanner.file_state` raises `OSError` for locked files; map that to
  `unknown`. No long-path handling beyond what the scanner already does.
- **No source of truth for git commits after a rebase.** A `git_blob` anchor
  names the blob object, not a commit. If the object still exists (local repo),
  it verifies; after a garbage-collecting clone it may not. Content digests are
  the more portable anchor; git anchors are for "the blob as of this
  repository state". [O]
- **Evidence text is still free.** Anchors attach to the record, not to
  individual evidence strings. A future revision could make `evidence` a list
  of objects, but that is a larger format change; anchors already give the
  high-value content binding. [O]

#### Migration path from existing records

1. **Database.** Append `_M5` to `db.MIGRATIONS`:
   `ALTER TABLE knowledge_revisions ADD COLUMN anchors TEXT NOT NULL DEFAULT '[]'`.
   SQLite's `ADD COLUMN` with a constant default does not rewrite rows and does
   not fire the `knowledge_no_update` trigger; confirm this with a migration
   test against the project's SQLite version. Existing rows become `[]`.
2. **Old records are unanchored, not guessed.** Do not compute anchors for old
   revisions from current file contents: that would fabricate evidence. They
   keep `anchors=[]` and produce no `anchor_changed` reason. To anchor them, a
   user or agent writes a new revision with the same statement and new anchors;
   that is an explicit re-assertion and creates a normal revision and event.
   Provide `agent-sync knowledge anchor ID --file PATH` as sugar for that
   confirmation write (expected_revision = current). [O]
3. **Export/import.** Keep `schema_version: 1` and make `anchors` an optional
   additive field. Emit it only when non-empty; accept it when present and
   absent when absent. This preserves the existing export -> import -> export
   byte-identity guarantee for stores without anchors
   (`knowledge.py:508-539,668-731`). A new export containing anchors is not
   readable by old code, which is an acceptable one-way compatibility boundary;
   if maintainers prefer explicit versioning, bump to 2 and accept 1 on import
   instead.
4. **CLI and hub.** `knowledge put --anchor PATH` computes the digest before the
   transaction (the pattern already used by `detection.compute_claims`,
   `detection.py:114-127`). `knowledge list --verify` prints a short mark and a
   detailed JSON field. The hub shows anchors read-only; no new writes (D29).

#### Deterministic test plan

All tests use `tmp_path`, a fixed `ScanConfig`, and no sleeps, network, clock,
or repository mutation outside the temp directory. Suggested file:
`tests/test_knowledge_anchors.py`.

1. **Round trip, no flag.**
   Write `a.py` with known bytes; compute `scanner.file_state`; `put_knowledge`
   with `anchors=[{"kind":"content","path":"a.py","digest":state.digest}]`,
   `expected_revision=0`. Call `list_knowledge(observations=observe_anchors(...))`;
   assert one record, `revision == 1`, no `review_reasons`. Assert the number of
   events and revisions did not change during verification.
2. **Content change flags.**
   Append one byte to `a.py`; observe; assert
   `{"reason":"anchor_changed","path":"a.py"}` and that the observed digest
   differs. Assert no new event was written by verification.
3. **Metadata-only touch does not flag a `sha256` anchor.**
   `os.utime(a.py, ns=(...))` without changing bytes; observe; assert digest is
   identical and no reason appears. This proves the anchor is content-based,
   not stat-based, for files under `max_hash_bytes`.
4. **`stat:` anchor is weak and visibly so.**
   Set `ScanConfig(max_hash_bytes=1)`; anchor `a.py` (now `stat:size:mtime`);
   `utime`; assert `anchor_changed` and assert the CLI/JSON marks the anchor
   kind. This documents the fallback rather than hiding it.
5. **Missing vs unreadable.**
   Delete `a.py`: `observe_anchors` -> `missing`; the record shows
   `anchor_changed` with `observed_digest: None`. Lock the file on Windows (or
   monkeypatch `scanner.file_state` to raise `OSError`): -> `unknown`; assert no
   reason and no exception. This tests D20's "hooks never break".
6. **No observation means no flag.**
   Call `list_knowledge()` without `observations`; assert no `anchor_changed`
   reason and no extra I/O.
7. **Validation.**
   Reject: unknown `kind`; digest not matching the format; duplicate normalized
   paths; more than 64 anchors; anchor path with `..` (existing
   `_normalize_changed_path` rules). Assert `ValidationError` and no revision.
8. **Windows path normalization.**
   Anchor `dir\\a.py` and observe `DIR/a.py` on a case-insensitive filesystem;
   assert one anchor and a match. The test must skip or branch on POSIX where
   case is significant; do not assert case-insensitivity on POSIX.
9. **Export/import.**
   Export a store with no anchors; import into an empty store; export again;
   assert bytes are identical. Repeat with one anchored revision; assert the
   anchor survives and validation rejects a malformed anchor in an import file.
10. **Optional write guard.**
    Anchor r1 to content A; change the file to B; attempt r2 with
    `acknowledge_anchor_changes=False` -> `StaleEvidenceError`, revision count
    unchanged. Retry with the observed digest and `acknowledge_anchor_changes=True`
    -> r2 created; assert anchors on r2 are the new digest.
11. **Concurrency regression.**
    With two connections, assert a stale `expected_revision` still raises
    `StaleWriteError` and writes nothing; anchors must not weaken D16.

---

### Proposal 2 (rank 2): freshness classes, derived TTL, and a confirmation clock

**Thesis [O].** Each revision may declare a freshness class. The class maps to
a review-after duration; the current revision's `timestamp` is the confirmation
clock. Reads derive `fresh | aging | stale` from a caller-supplied `now`. A
stale non-permanent record gets a derived `freshness_expired` review reason and
moves to the existing "needs re-confirmation" presentation. Nothing is
auto-invalidated and nothing is hidden.

This covers the half of staleness that anchors cannot: facts with no file, such
as a tool behavior, a preference, or a measurement. It also gives accepted
records a review cadence without weakening D10.

#### Schema and data model

```sql
ALTER TABLE knowledge_revisions ADD COLUMN freshness_class TEXT;
ALTER TABLE knowledge_revisions ADD COLUMN review_after_seconds INTEGER;
```

Both nullable: `NULL` means "derive by default". Store a class, not a computed
state; state is derived at read so it cannot go stale in storage.

Classes and defaults (opinion; constants in `models.py`, near
`KNOWLEDGE_CATEGORIES`):

| Class | Default review-after | Intended use |
| --- | --- | --- |
| `permanent` | none | User-accepted decisions, invariants, stable preferences |
| `slow` | 365 days | Objectives, specifications, implementation facts |
| `medium` | 90 days | Defects, findings, experiments |
| `fast` | 7 days | Hypotheses, open questions, unverified observations |
| `volatile` | 1 day | Environment/tooling snapshots, run-specific observations |

Default mapping when neither field is set [O]:

| Condition (checked in order) | Default class |
| --- | --- |
| `status == "accepted"` | `permanent` |
| `status in ("hypothesis", "proposed")` or `category == "question"` | `fast` |
| `category in ("objective", "specification", "invariant", "decision", "preference")` | `slow` |
| `category in ("defect", "finding", "experiment", "implementation")` | `medium` |
| `status == "verified"` | `slow` |
| otherwise | `medium` |

`review_after_seconds`, when present, is a positive integer from 60 seconds to
10 years and overrides the class mapping. Validation rejects anything else.
`freshness_class` is one of the five names.

**Clock.** Use the current revision's `timestamp` (D11, second precision) as
`last_confirmed_at`. A confirmation is a new revision with identical content;
the code already documents that "identical content at the CURRENT revision is a
confirmation" (`knowledge.py:252-258`) and it naturally creates a new revision
and event. For an accepted record only the user can confirm (D10). Do not add a
mutable `last_confirmed_at` column: the append-only triggers forbid updates,
and a separate mutable table would be a second source of truth. [O]

**Derivation.**

```text
age = max(0, now - revision.timestamp)          # seconds, UTC
ttl = review_after_seconds or FRESHNESS_SECONDS[class]
if ttl is None:            state = "permanent"
elif age <= ttl / 2:       state = "fresh"
elif age <= ttl:           state = "aging"
else:                      state = "stale"
```

An invalid/negative age (clock skew or a future import timestamp) clamps to 0
and is shown as `fresh` with `clock_skew: true`; it never crashes a hook.
Second precision is enough; do not add sub-second semantics.

**Derived review reason.**

```json
{"reason": "freshness_expired", "age_seconds": 8208000,
 "review_after_seconds": 7776000, "freshness_class": "medium"}
```

Only active records get it. `models.KNOWLEDGE_REVIEW_REASONS` gains
`freshness_expired`. The existing `context.py` grouping already sends a flagged
accepted record into "Accepted, needs re-confirmation" (`context.py:576-586`),
which is exactly the intended behavior; no new section is needed.

**Context injection.**

- `core.snapshot_data` calls `list_knowledge(now=utc_now())` and passes the
  derived fields through record JSON.
- `context.format_record` adds a compact mark, for example
  `[stale: 95d > 90d]`, after the existing review marks.
- Non-accepted stale records rank after fresh records: extend `scoped_key`
  with a freshness rank before recency (`context.py:598-608`).
- Stale `volatile` records are not injected as current context by default;
  they remain visible in `knowledge list` and the hub. This prevents a stale
  environment snapshot from looking authoritative. Accepted records are never
  omitted, only marked. [O]
- The hub shows class, age, and state; it computes them with a server clock at
  render time. No writes.

#### Tradeoffs

- **Policy, not truth.** The class table is a judgment. A stable fact marked
  `fast` will churn; a volatile fact marked `permanent` will never be
  reconsidered. Defaults must be tunable per project, and the first rollout
  should run in "mark only" mode (no ordering or omission changes) for one
  review cycle. [O]
- **False staleness.** Age is not evidence of wrongness. The design only asks
  for review; it never changes status, never invalidates, and never deletes.
  This is deliberate: D10 and D17 keep semantic decisions with the user.
- **Confirmation noise.** Re-confirming identical content writes a revision and
  an event every time. That is the existing confirmation semantics; if the
  event volume becomes a problem, add a separate append-only
  `knowledge_confirmations` table later. Do not add mutable timestamps now.
- **Imported history.** Import preserves original timestamps
  (`knowledge.py:668-731`), so a 2023 `observed` record imported today is
  immediately stale. That is correct but noisy; run the freshness report before
  enabling injection and let the user re-classify or accept records first.
  [O]
- **No decay score.** An exponential confidence score (as proposed by [S35],
  [S36], and the 1987 [S37] report) has no calibrated meaning here and would be
  false precision. The evidence supports hard review thresholds and per-class
  cadence ([S12], [S15], [S16]); a numeric score is not required for that. [O]
- **Clock source.** Every read needs a `now`. Core passes `utc_now()`; pure
  functions take `now` explicitly. Tests must never depend on the wall clock.
- **Windows/POSIX.** Parse timestamps with `datetime.fromisoformat` and an
  explicit UTC conversion; do not rely on platform locale. Store only the
  canonical `...Z` form. No filesystem interaction at all, so path and lock
  issues do not apply.

#### Migration path from existing records

1. `_M5` adds two nullable columns. Existing rows keep `NULL`, meaning "derive
   by default"; no rewrite and no trigger interaction.
2. Export/import: emit `freshness_class` and `review_after_seconds` only when
   non-null; accept them when present. The v1 export of an old store stays
   byte-identical. Import validates the enum/range.
3. No backfill. The default mapping applies to old records at read time. Provide
   `agent-sync knowledge freshness` (report only) so users can see which old
   records would become stale before changing injection behavior. [O]
4. New writes accept `freshness_class` and `review_after_seconds` through
   `validate_knowledge`, the CLI, and MCP if applicable. The CLI should print
   the derived state in human output and include it in `--json`.

#### Deterministic test plan

Use `import_knowledge` with fixed timestamps to create "old" records without
sleeping or mutating append-only rows.

1. **Boundaries.** Import one `observed` record with `timestamp` fixed and
   class `fast` (ttl 7 days). With `now` fixed: age 3 days -> `fresh`;
   3 days 12 hours -> `aging`; exactly 7 days -> `aging`; 7 days + 1 second ->
   `stale` with `freshness_expired`.
2. **Accepted is permanent by default.** Import an `accepted` record from 2020;
   at `now` 2026 it has no `freshness_expired` reason and class `permanent`.
3. **Explicit override wins.** A `medium` record with
   `review_after_seconds=60` is stale after 61 seconds regardless of class.
4. **Default mapping table.** One record per category/status; assert the
   derived class exactly matches the table and does not depend on insertion
   order.
5. **Context grouping.** Build `snapshot_data`/`build_snapshot_detailed` with a
   fixed `now`: a fresh record appears under "Other active records"; a stale
   non-accepted record ranks after it; a stale accepted record appears in
   "Accepted, needs re-confirmation"; a stale `volatile` record is absent from
   the snapshot but present in `list_knowledge`.
6. **Clock skew.** Import a timestamp after `now`; assert `fresh`, no exception,
   and `clock_skew` in JSON.
7. **Validation.** Reject unknown class, zero/negative/too-large
   `review_after_seconds`, and a non-integer string.
8. **Export/import.** Byte-identical round trip for an old store; fields survive
   a store with freshness values; malformed imported fields are rejected.
9. **Determinism.** Call `list_knowledge` twice with the same `now` and assert
   identical JSON, including reason ordering.
10. **No fixture sleeps.** Grep the test file to confirm no `time.sleep`,
    `datetime.now`, or `utc_now` inside the assertion path.

---

### Proposal 3 (rank 3): bitemporal valid time with as-of queries

**Thesis [O].** AgentSync already has an implicit system timeline: revisions are
append-only and ordered by `timestamp`/`event_id`. What it lacks is *valid
time*: when the fact was true in the world, independent of when the database
learned it. Add `valid_from` and `valid_until` to revisions, treat `NULL` as
"unknown" (never infer validity from write time), and expose two query modes:
system-time as-of ("what did we believe on date X") and valid-time as-of ("what
was true at date X, according to the latest knowledge").

This is the principled model behind SQL:2011 temporal tables, XTDB, and
Zep/Graphiti ([S17]-[S23]). It is ranked third because it is the most complex,
because agents will self-report validity times that cannot be trusted, and
because its value depends on the project's willingness to supply those times.

#### Schema and data model

```sql
ALTER TABLE knowledge_revisions ADD COLUMN valid_from TEXT;
ALTER TABLE knowledge_revisions ADD COLUMN valid_until TEXT;
CREATE INDEX knowledge_valid_range
    ON knowledge_revisions(knowledge_id, valid_from);
```

Rules:

- Both are nullable UTC ISO 8601 `...Z` strings (D11). `NULL` means unknown.
- When both are present, `valid_from < valid_until`. The interval is
  **closed-open**: `[valid_from, valid_until)`, matching SQL:2011 application-
  time periods ([S22]) and XTDB's convention ([S21]).
- Past and future values are allowed. A future `valid_from` is a scheduled or
  planned fact; a past `valid_from` is a correction/backfill. Self-reported
  time is not a security boundary (D8's convention applies).
- Per record, intervals may overlap after a correction. SQLite has no
  exclusion constraint, and hard-rejecting overlaps would make append-only
  correction painful. Instead, derive `validity_overlap` with the other
  revision numbers and let a user resolve it. This is a deliberate trade-off
  against SQL:2011's `WITHOUT OVERLAPS`; document it. [O]
- `valid_from` is not defaulted to the revision `timestamp`. Doing so would
  silently make system time masquerade as valid time. Old records stay
  `unknown` and `valid_at` queries skip them unless the caller explicitly asks
  for unknown validity. This is the honest migration. [O]

System time stays where it is: the revision's `timestamp` (and `event_id`
order) is the transaction-time record. Do not add `sys_from`/`sys_to` columns;
the append-only revision list already is the system-time history, and
duplicating it would create two clocks that can diverge. This is a deliberate
simplification relative to SQL Server's history table ([S23]). [O]

**Supersession effective date.** When a revision has `status == "superseded"`
and its successor has an explicit `valid_from`, display the effective end as
the successor's `valid_from` if the revision's own `valid_until` is `NULL`;
label the source `successor`. If neither is present, the interval is open and
shown as unknown. Never write the derived end back into the old revision.
When `valid_until` is explicit, it wins. This mirrors Graphiti's rule that a
new contradicting edge sets the old edge's `invalid_at` to the new edge's
`valid_at` ([S17]-[S19]), but without requiring an LLM.

#### Query semantics

Add new functions; leave `get_knowledge` unchanged to avoid breaking callers.

```python
def get_knowledge_as_of(
    conn, knowledge_id: str, *, at: str,
    valid_at: str | None = None,
) -> KnowledgeRecord | None: ...

def knowledge_timeline(conn, knowledge_id: str) -> list[KnowledgeRevision]: ...

def list_knowledge(..., valid_at: str | None = None,
                   include_unknown_validity: bool = False) -> list[KnowledgeRecord]: ...
```

- **System-time as-of `at`:** among revisions of the id, choose the greatest
  revision whose `timestamp <= at` (parse both to UTC; ties -> greatest
  revision). Return that revision with derived flags. `None` if the record did
  not exist yet. Imported timestamps are preserved, so imported history works.
  `event_id` is a secondary tie-break only; do not use it as the primary clock
  because import assigns one event to many revisions
  (`knowledge.py:704-731`).
- **Valid-time as-of `valid_at`:** among the revisions visible at the system
  as-of (or all revisions when only `valid_at` is given), keep those whose
  interval covers the instant (`valid_from <= t < valid_until`, open end
  allowed). Prefer the greatest `valid_from`; ties -> greatest revision. This
  makes a later correction with an earlier `valid_from` win for its range
  (the correction is the higher revision), which is the only workable
  append-only rule when overlaps are allowed. Document the precedence. [O]
- If no revision covers the instant, return `None` ("not valid then"), which
  is different from "unknown validity" (`NULL` fields, skipped by default).
- **Both:** apply system-time first, then valid-time. This matches the
  bitemporal "rectangles" model ([S20]-[S22]).
- **Derived reasons:** `validity_expired` when `valid_until <= now`,
  `not_yet_valid` when `valid_from > now`, `validity_overlap` when another
  revision's interval overlaps. These are review reasons only; status never
  changes automatically (D10, D17 spirit). An accepted expired record moves to
  "Accepted, needs re-confirmation" through the existing grouping.
- **Context:** `snapshot_data` passes `now`; the current revision is shown with
  `[valid 2026-01-01..2026-06-01]` only when explicit. A future-dated record is
  not injected as current; it appears in the hub/timeline as scheduled. An
  expired record is marked, not hidden. No new event type (D19 untouched).

#### Tradeoffs

- **Self-reported time.** Agents can backdate or postdate. The field is
  information, not proof; review and user acceptance remain the trust
  mechanisms. This mirrors the existing stance on reports and authorship
  (D8, D25).
- **Two clocks confuse users.** UI wording must say "recorded" vs "true from".
  A short help text and a timeline view are part of the work, not optional.
- **Overlap rule is an opinion.** SQL:2011 would prefer non-overlapping
  primary-key periods. Append-only revisions make retroactive closing
  impossible without rewriting; the precedence rule is the compromise.
- **Old records cannot answer valid-time questions.** This is honest but means
  the feature has no immediate value for existing knowledge until records are
  re-asserted with validity. Do not fabricate it.
- **Storage/query cost.** Two nullable columns and one index; cheap. As-of
  queries scan the revisions of one id, which is bounded and already loaded by
  `knowledge_history`.
- **Windows/POSIX.** Timestamps are parsed, not compared as raw strings; UTC
  only; no locale or DST. File paths are unaffected by this proposal.
- **Concurrency.** Writes remain append-only under `BEGIN IMMEDIATE`; reads are
  WAL reads. No new mutable state, so no new race.

#### Migration path from existing records

1. `_M5` adds two nullable columns and the index. Existing rows stay `NULL`
   ("unknown validity"); current behavior is unchanged.
2. Export/import: emit only non-null fields; accept optional fields; old-store
   export remains byte-identical. Validate parseable UTC and interval order on
   import.
3. No backfill. To give an old record a validity interval, write a new
   revision (a confirmation) with the same statement and explicit times, or
   import an export that carries them. [O]
4. CLI: `knowledge put --valid-from/--valid-until`,
   `knowledge show --as-of/--valid-at`, `knowledge timeline ID`.
5. Architecture: if adopted, add decisions for valid-time semantics, the
   overlap/precedence rule, and the display contract. This task does not change
   `Docs/Architecture.md`.

#### Deterministic test plan

Use `import_knowledge` with fixed timestamps and valid ranges; never sleep.

1. **Valid-time lookup.** r1 `valid_from=2025-01-01`, r2
   `valid_from=2025-07-01` (open end). `valid_at=2025-03-01` -> r1;
   `valid_at=2025-07-01` -> r2 (closed-open boundary); `valid_at=2024-12-31` ->
   `None`.
2. **System-time as-of.** Fixed imported timestamps: `at=2025-05-01` -> r1;
   `at=2026-01-01` -> r2; exact boundary and tie-break by revision.
3. **Correction precedence.** r2 has `valid_from=2025-03-01` overlapping r1;
   `valid_at=2025-04-01` returns r2 (higher revision); both show
   `validity_overlap`; no exception and no revision rewrite.
4. **Unknown validity.** A `NULL` interval is skipped by `valid_at` by default
   and returned with `include_unknown_validity=True`; `get_knowledge` still
   returns the current revision unchanged.
5. **Future and expired.** Fixed `now`: a future `valid_from` yields
   `not_yet_valid` and is not injected as current; an expired accepted record
   yields `validity_expired` and appears in the reconfirmation section.
6. **Validation.** Reject a non-UTC timestamp, `valid_from >= valid_until`,
   and non-string values; assert no revision is written.
7. **Export/import.** Byte identity for a store with no validity fields;
   round trip preserves fields; malformed fields are rejected.
8. **Triggers.** The existing `knowledge_no_update`/`knowledge_no_delete`
   triggers still abort UPDATE/DELETE after `ALTER TABLE`; no backfill SQL is
   allowed.
9. **Determinism.** Same inputs and same `now` produce identical JSON,
   including reason ordering.
10. **Concurrency.** Reads in two connections see a consistent snapshot under
    WAL; a write still uses `BEGIN IMMEDIATE` and stale revision rejection.

---

### Why this ranking

- **Proposal 1 first** because it fixes the highest-frequency, highest-harm
  failure (F2: a stale premise written after an edit) using machinery that
  already exists in `scanner.py`/`detection.py`. It is additive, derived, and
  does not change status semantics. Even the optional write guard is a direct
  extension of D16's existing optimistic concurrency.
- **Proposal 2 second** because it is cheap and covers the non-file half of
  staleness. It also gives the project a review cadence that makes accepted
  knowledge safe to keep forever. It does not need anchors, but the two
  combine naturally: anchored records can be exempt from time-based staleness
  while their anchors still match.
- **Proposal 3 third** because it is the most conceptually correct model but
  has the highest semantic and UI cost, and its value is limited until users
  and agents supply valid times. It is the right long-term structure for ADR
  supersession and point-in-time questions, not the right first step.
- **Evidence vs opinion.** The claim that stale competitors harm answers is
  evidence ([S8]-[S11]); the claim that AgentSync should therefore implement
  anchors first is an opinion about this codebase, not a direct result from
  those papers. The papers say invalidation/revocation matters; they do not
  prescribe content hashes or SQLite columns.

---

## The single most surprising finding

**An obsolete fact is more harmful than an unrelated fact of the same size.**

The result in [S8] ("When Retrieval Is Not Enough: Obsolete Facts in Agent
Memory", arXiv:2610.36308, 2026-10-26) is counterintuitive. On the
FactConsolidation single-hop task, the authors built two four-statement
contexts that differed only by replacing one statement unrelated to the
question with the *obsolete competitor* for the queried fact. The newest
statement was still present in both contexts. For Qwen2.5-7B-Instruct,
accuracy fell from **100% to 44.6%** (n=74 paired questions; 41 A-only correct
flips, 0 B-only; p = 9.09 x 10^-13). Qwen3-14B fell from 100% to 87.8%
(p = 0.0039). The authors also found that increasing the retrieval budget from
64 to 512 tokens lowered BM25 accuracy from 45% to 32%, even though a gold
audit found the newest statement in every retrieved set; the 32K-history
replication showed the same direction (69% vs 58%). All harmful flips in the
paired experiment were classified as "stale". [E: S8]

Why this matters for AgentSync [O]: it inverts the usual retrieval intuition.
If stale knowledge is merely ranked lower, it can still enter the context and
poison the answer; adding more recall can make things worse. The decisive
operation in the related memory work is not better ranking but explicit
retirement: write-time invalidation/revocation ([S10]: 0.950 vs 0.210 for
append-only and last-write-wins under full reversal), the separation of
validity from visibility ([S12]), and a metric that measures contamination
rather than rank-1 relevance ([S9]). AgentSync's current design has no way to
say "this was true, and it is now retired as of X"; it only has status changes
and path-level review marks. That is the gap the three proposals address.

Caveats [E/O]: [S8] uses two Qwen models, deterministic decoding, one synthetic
benchmark, single-hop chains of at most length two, and lexical retrieval. Its
authors explicitly do not claim generalization to dense retrieval, multi-hop
memory, or deployed systems such as Mem0. The direction is consistent with
[S9]-[S13], but the exact percentages should not be treated as an AgentSync
forecast. [O: interpretation]

Runner-up surprise, and the reason this angle is grounded in software
engineering as well as memory research: **23.0% of 356 sampled repositories had
at least one stale code-element reference in `CLAUDE.md`/`AGENTS.md`-style AI
configuration files** ([S5], 2026-06-08). Of 18,048 references verified at the
file's first commit, 1.27% had disappeared by HEAD; manual inspection of 50
flagged elements found 64% genuine, 24% false positives, and 12% ambiguous.
That is a new file class for a known old problem, and it is exactly the file
class that agents read as instructions.

---

## Acceptance criteria check

1. **The handoff exists with every required section and dated source URLs.**
   Yes: executive summary, current-design failure analysis with code citations,
   three ranked proposals with schema, tradeoffs, migration, and deterministic
   tests, the single most surprising finding, and dated Sources. The file was
   read back after saving.
2. **Proposals are concrete enough to implement without further research.**
   Each proposal specifies the SQL migration, validation rules, module
   touchpoints, derived-state formulas, export/import behavior, and a numbered
   deterministic test plan. Residual implementation decisions are listed under
   "Unresolved issues" rather than left implicit.
3. **Opinion and evidence are labelled separately.** `[E]`/`[O]` labels appear
   throughout; the evidence table distinguishes `[PR]`, `[PP]`, `[V]`, `[C]`,
   and `[O]` sources.
4. **Required tests.** None required by the task; none run, because no source
   changed and there is nothing to test. No test result is claimed.

## Unresolved issues and limitations

- **No prototype was built.** Hashing cost, the 64-path/32-MiB caps, and the
  effect of verification on SessionStart latency are estimates, not
  measurements. Measure before enabling snapshot verification.
- **SQLite migration behavior must be tested, not assumed.** `ALTER TABLE ADD
  COLUMN` with a constant default should not fire the append-only triggers or
  rewrite rows, but a migration test against the project's bundled SQLite must
  prove it. If it does not, use a side table.
- **Export versioning is a decision for the maintainers.** Keeping
  `schema_version: 1` with conditional optional fields preserves byte identity
  for old stores. Bumping to 2 is cleaner if one-way forward compatibility is
  unacceptable. Both paths are described; neither is chosen here.
- **Worktree verification semantics need a decision.** Anchors are content
  identities, but verification is always relative to a named checkout. The
  display wording ("differs in this checkout") and the policy for other
  worktrees are opinions, not settled architecture.
- **Freshness defaults are policy.** The class table is a starting point and
  should be tuned against this repository's actual knowledge files. A one-cycle
  "mark only" rollout is recommended.
- **Valid time is self-reported and unverified.** The proposal deliberately
  does not add an LLM or network check. If users do not supply valid times, the
  feature will remain mostly unknown-validity and should not be expanded.
- **Symbol anchoring is deferred.** SCIP-style symbol identity ([S27]) would
  require per-language indexers and a dependency, which conflicts with the
  stdlib-only runtime constraint unless index files are consumed as data and a
  project-local indexer is optional.
- **Collision/merge design is out of scope.** The failure analysis names the
  collision mechanics that worsen staleness, but the merge policy is SEARCH-008's
  angle. Proposal 1's anchors could later support a merge aid, but that is not
  designed here.
- **Source coverage.** This is a divergent research report, not a systematic
  review. Paywalled full texts and non-English work were not accessed. The
  search results themselves are a sample chosen by the search engine.

---

## Sources

All URLs were retrieved on 2026-12-09 unless a publication date is given.
Labels: [PR] peer-reviewed, [PP] preprint/tech report, [V] vendor, [C]
community/specification, [O] industry/practitioner observation.

### Documentation drift, comments, and AI configuration files

- **[S1]** Wen, Nagy, Bavota, Lanza. "A Large-Scale Empirical Study on
  Code-Comment Inconsistencies." ICPC 2019, published 2019-05.
  DOI: https://doi.org/10.1109/ICPC.2019.00019. PDF:
  https://www.inf.usi.ch/faculty/lanza/PUBS/P/Wen2019a.pdf. [PR]
- **[S2]** Fluri, Würsch, Gall. "Do code and comments co-evolve? On the
  relation between source code and comment changes." WCRE 2007.
  DOI: https://doi.org/10.1109/WCRE.2007.21. Open copy:
  https://www.zora.uzh.ch/server/api/core/bitstreams/1ef6e85e-6f76-41ad-8070-e4fba4b97513/content.
  [PR]
- **[S3]** Ibrahim, Bettenburg, Adams, Hassan. "On the relationship between
  comment update practices and Software Bugs." Journal of Systems and Software
  85(10), October 2012; online 2011-09-18.
  DOI: https://doi.org/10.1016/j.jss.2011.09.019. Preprint:
  https://sailresearch.github.io/sail-website/data/pdfs/JSS_OnTheRelationshipBetweenCommentUpdatePracticesAndSoftwareBugs.pdf.
  [PR]
- **[S4]** Tan, Wagner, Treude. "Detecting outdated code element references in
  software repository documentation." Empirical Software Engineering, published
  2023-11-21. DOI: https://doi.org/10.1007/s10664-023-10397-6. [PR]
- **[S5]** Lulla et al. "Context Rot in AI-Assisted Software Development:
  Repurposing Documentation Consistency for AI Configuration Artifacts."
  arXiv:2606.09090, 2026-06-08. https://arxiv.org/html/2606.09090. [PP]
- **[S6]** Baek, Krampf, Pradel. "READU: Inconsistency-Driven Just-in-Time
  Detection and Repair of README Bugs." arXiv:2607.15780, 2026-07-17.
  https://arxiv.org/abs/2607.15780. [PP]
- **[S7]** Huang, Chen, Chen, Zhou. "Are your comments outdated? Towards
  automatically detecting code-comment consistency." arXiv:2403.00251,
  2024-03-01. https://arxiv.org/pdf/2403.00251. [PP]
- **[S33]** Python documentation. "doctest — Test interactive Python
  examples." https://docs.python.org/3/library/doctest.html. Accessed
  2026-12-09. [V]
- **[S34]** Write the Docs. "Docs as code."
  https://www.writethedocs.org/guide/docs-as-code/. Accessed 2026-12-09. [C]

### Agent memory, staleness, invalidation, and decay

- **[S8]** Poikarayil et al. "When Retrieval Is Not Enough: Obsolete Facts in
  Agent Memory." arXiv:2610.36308, 2026-10-26.
  https://doi.org/10.48550/arXiv.2610.36308. [PP]
- **[S9]** Murshed. "StaleBench: Isolating Stale Retrieval in Agent Memory, and
  Pricing the Fix." arXiv:2611.19752, 2026-11-15.
  https://arxiv.org/abs/2611.19752. [PP]
- **[S10]** Zhou. "TEPA: Revoking Stale Memories for Conflict-Robust Language
  Agents." arXiv:2608.07429, 2026-08-10.
  https://arxiv.org/html/2608.07429. [PP]
- **[S11]** Chao, Bai, Sheng, Li, Sun. "STALE: Can LLM Agents Know When Their
  Memories Are No Longer Valid?" arXiv:2605.06527, 2026-05-07.
  https://arxiv.org/abs/2605.06527. [PP]
- **[S12]** "Validity Is Not Visibility: A Lifecycle FSM for Agent Memory."
  Proceedings of EMNLP 2026, pages 5895-5913, 2026-10-24/29.
  https://aclanthology.org/2026.emnlp-main.260.pdf. [PR]
- **[S13]** Byerly, Khashabi. "The Memory Trust Gap: Capability-Dependent
  Failures in Persistent-Memory Agents." arXiv:2609.01852, 2026-09-01.
  https://arxiv.org/pdf/2609.01852.pdf. [PP]
- **[S14]** Li et al. "CALM: Conflict-Aware Lifecycle Memory Governance for
  Long-Horizon Language Agents." arXiv:2610.38573, 2026-10-28.
  https://arxiv.org/pdf/2610.38573. [PP]
- **[S15]** Ding, Wang, Gao, Yu, Ren, Xia. "HALO: Half Life-Based Outdated Fact
  Filtering in Temporal Knowledge Graphs." Published 2025-05-12.
  DOI: https://doi.org/10.1145/3701716.3735084. [PR]
- **[S16]** Demirol. "TempCTI-KG: Temporal validity and confidence decay
  modeling for Cyber Threat Intelligence knowledge graphs." Published
  2026-10-27. DOI: https://doi.org/10.1016/j.teler.2026.100383. [PR]
- **[S35]** Kymata Labs. "The Agent Memory Staleness Problem" (white paper).
  https://www.kymatalabs.com/research/memory-staleness/assets/The%20Agent%20Memory%20Staleness%20Problem%20White%20Paper.pdf.
  Accessed 2026-12-09. [V]
- **[S36]** Prismemory. "RFC-0007: RMS Decay and Forgetting Model." Dated
  2026-02-19. https://prismemory.dev/rfcs/0007/. [C]
- **[S37]** University of California, Berkeley, EECS. "Decaying Confidence
  Functions for Aging Knowledge in Expert Systems." Technical report, 1987.
  https://www2.eecs.berkeley.edu/Pubs/TechRpts/1987/5403.html. [PR/TR]

### Bitemporal models and temporal databases

- **[S17]** Rasmussen, Paliychuk, Beauvais, Ryan, Chalef. "Zep: A Temporal
  Knowledge Graph Architecture for Agent Memory." arXiv:2501.13956,
  2025-01-20. https://arxiv.org/abs/2501.13956. [V/PP: vendor research]
- **[S18]** Zep documentation. "Facts."
  https://help.getzep.com/facts. Accessed 2026-12-09. [V]
- **[S19]** Zep engineering blog. "Beyond Static Graphs: Engineering Evolving
  Relationships." https://www.getzep.com/blog/beyond-static-knowledge-graphs/.
  Accessed 2026-12-09. [V]
- **[S20]** XTDB documentation. "Time in XTDB."
  https://docs.xtdb.com/about/time-in-xtdb.html. Accessed 2026-12-09. [V]
- **[S21]** XTDB documentation. "Key concepts."
  https://docs.xtdb.com/concepts/key-concepts.html. Accessed 2026-12-09. [V]
- **[S22]** Kulkarni, Michels. "Temporal features in SQL:2011." SIGMOD Record
  41(3), September 2012. DOI: https://doi.org/10.1145/2380776.2380786. PDF:
  https://sigmodrecord.org/publications/sigmodRecord/1209/pdfs/07.industry.kulkarni.pdf.
  [PR/C]
- **[S23]** Microsoft Learn. "Temporal Tables - SQL Server." `ms.date`
  2025-05-19, updated 2026-01-23.
  https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables?view=sql-server-ver16.
  [V]
- **[S39]** Microsoft ISE. "Design Decision Log." Engineering Fundamentals
  Playbook.
  https://microsoft.github.io/code-with-engineering-playbook/design/design-reviews/decision-log/.
  Accessed 2026-12-09. [V]

### Content identity, code indexing, and executable documentation

- **[S24]** Git. "Git Internals - Git Objects."
  https://git-scm.com/book/en/v2/Git-Internals-Git-Objects. Accessed
  2026-12-09. [C]
- **[S25]** Bazel. "Remote Caching." https://bazel.build/remote/caching.
  Accessed 2026-12-09. [V]
- **[S26]** Nix Reference Manual. "Content-Addressing Store Objects."
  https://nix.dev/manual/nix/2.31/store/store-object/content-address. Accessed
  2026-12-09. [C]
- **[S27]** SCIP Code Intelligence Protocol. "Protocol Reference."
  https://scip-code.org/docs.html. Accessed 2026-12-09. See also Sourcegraph
  RFC 740, dated 2022-09-27:
  https://github.com/scip-code/scip-rfc-old/blob/main/rfc-740-accept-scip-in-the-backend.md.
  [C]
- **[S38]** Sourcegraph. "SCIP - a better code indexing format than LSIF."
  https://sourcegraph.com/blog/announcing-scip. Accessed 2026-12-09. [V]
- **[S41]** Sourcegraph documentation. "Set up precise Code Navigation."
  https://sourcegraph.com/docs/code-navigation/precise-code-navigation.
  Accessed 2026-12-09. [V]

### Architecture decision records and documentation practice

- **[S28]** Nygard. "Documenting Architecture Decisions." 2011-11-15.
  https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions.
  [O]
- **[S29]** AWS Prescriptive Guidance. "Architectural decision record process."
  https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html.
  Accessed 2026-12-09. [V]
- **[S30]** Microsoft Azure Well-Architected Framework. "Maintain an
  architecture decision record (ADR)."
  https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record.
  Accessed 2026-12-09. [V]
- **[S31]** Fowler. "Architecture Decision Record." 2026-03-24.
  https://martinfowler.com/bliki/ArchitectureDecisionRecord.html. [O]
- **[S32]** GDS Way. "Documenting architecture decisions." Reviewed
  2026-03-05.
  https://gds-way.digital.cabinet-office.gov.uk/standards/architecture-decisions.html.
  [V]
- **[S40]** Architecture Decision Records. "Architecture decision record
  (ADR)." https://architecture-decision-record.github.io/en-001/. Accessed
  2026-12-09. [C]