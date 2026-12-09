# SEARCH-008 handoff: knowledge collisions, concurrent writers and merging

Task: `Docs/Tasks/SEARCH-008-collisions-merge.md`
Date: 2026-12-09
Status: complete (research only)
Checkout: branch `claude/project-thread-cphkka`, HEAD `07a2865` (the working
tree used for this research).
Changed files: `Docs/Handoffs/SEARCH-008-collisions-merge.md` (this file, new).
No source, test, configuration, architecture, task, README, or other existing
files were modified. Nothing was committed and no further delegation was made.
Required tests: none (`## Required tests` in the task card says "None
(read-only research)"). No code was changed, so no test suite was run; the
file was read back after saving (2026-12-09) and the acceptance criteria were
checked one by one in the completion report at the end.

Source labels used below:

- **[CODE]** direct reading of the AgentSync source at this checkout.
- **[PR]** peer-reviewed paper or conference proceedings.
- **[PP]** preprint, not known to be peer-reviewed; effect sizes are
  provisional, especially the 2026 sources.
- **[DOC]** official documentation or specification (SQLite, Git, Dolt,
  Datomic, GitHub, Automerge).
- **[V]** vendor or vendor-affiliated claim, not independently verified.
- **[OPINION]** my analysis, design proposal, estimate or judgement, not
  evidence.

The labels are meant to be checkable. A statement about what the code does is
[CODE]; a statement about the world is [PR], [PP], [DOC] or [V]; a statement
about what I think should be built is [OPINION]. Where a paragraph mixes
them, the sentence carries the label.

---

## Executive summary

1. **Thesis [OPINION].** AgentSync's collision problem is not primarily a
   storage-contention problem. It is a **write-unit** problem. The smallest
   unit an agent can write is a whole record (`knowledge.py:242-378`), and the
   smallest unit the context gives it is a one-line statement
   (`context.py:184-201`, `cli.py:715-729`). An agent that writes a complete
   record from that one line can silently drop `evidence`, `files`,
   `rationale` or `contradicts` even when it names the correct current
   revision. Stale-write rejection protects against a lost *update*; it does
   not protect against a lost *field*, and it does not make a *conflict*
   visible. Lower the merge unit to the field, make conflict attempts
   first-class, and make integration a reviewed step.

2. **What the current code already gets right [CODE].** Events are append-only
   and guarded by triggers (D4, `db.py:32-67`). Knowledge revisions are
   append-only with a stale-write check (D16, `db.py:99-136`,
   `knowledge.py:297-310`). Only the user can accept (D10,
   `knowledge.py:187-222`). `disputed` and review flags are derived, never
   stored (D17/D18, `knowledge.py:125-170`). Export is deterministic and
   atomic (`knowledge.py:508-539`). These are good properties and every
   proposal below preserves them.

3. **The concrete failure modes [CODE].** (a) A partial-view whole-record
   write can clear fields without any concurrency at all. (b) A concurrent
   writer gets a hard `StaleWriteError`; there is no server-side three-way
   merge and the CLI makes one attempt (`cli.py:835-848`). (c) Contradictions
   are self-declared and can be silently withdrawn by the contradicting
   record's next revision; the derived dispute flag then disappears
   (`knowledge.py:130-133`, `355-373`). (d) There is no topic identity,
   ownership or branch: two records about the same fact under different IDs
   are unrelated. (e) An agent cannot revise an `accepted`, `superseded` or
   `invalidated` record at all; in an unattended fleet a stale accepted
   record is effectively write-once (`knowledge.py:196-201`). (f) Handoffs
   and plans are plain Markdown outside the record model; detection only
   reports changed paths (D15, D16). (g) Every write serializes on SQLite's
   single writer with a 5 s busy timeout and no retry (`db.py:167-171`,
   `275-285`). (h) The SessionStart snapshot is capped at 9,000 characters
   and 15 updates, and mid-session updates show event summaries, not full
   record bodies (`context.py:30-38`, `hooks.py:405-464`).

4. **Three ranked proposals [OPINION].** Ranked by expected reduction in lost
   or contradictory knowledge per unit of implementation risk, under the
   project constraints (Python 3.11+ stdlib, SQLite, local-first, no network
   or LLM calls, Windows and POSIX, multiple worktrees):
   - **P1 (rank 1): field-level patch log with three-way field merge and a
     conflict queue.** Moderate change; fixes the two silent-loss paths and
     keeps D16/D17/D18. This is the core recommendation.
   - **P2 (rank 2): branch-per-agent knowledge with review-then-merge and a
     serialized merge queue.** Largest change; strongest isolation; matches
     how worktrees and handoffs already work, but adds a review bottleneck and
     a branch lifecycle.
   - **P3 (rank 3): topic leases, fencing tokens and a write queue.** Smallest
     change; cheapest guardrail; prevents the worst concurrent writes but does
     not merge content. Ship it first in `warn` mode while P1 is built.

5. **The single most surprising finding [PP].** In a controlled multi-agent
   document-review benchmark, requiring delegation increased retrieval of
   both conflicting claims from 50.2% to 68.7%, but *lowered* final conflict
   detection from 16.2% to 13.2%. Workers reported both claims for only 35.2%
   of the pairs they retrieved, and detection was 10.0% when the two claims
   were split across workers versus 34.2% when one worker saw both. More
   parallel readers can mean *worse* contradiction detection because the
   collision is lost at the worker-to-lead handoff. Caveats in the dedicated
   section: 11 synthetic tasks, one domain, preprint.

6. **What the evidence does not support [OPINION].** CRDTs guarantee
   convergence of bytes, not truth or semantic coherence (AgentRoom's authors
   state this directly; m-ld says the same for RDF). Automatic semantic merge
   of natural-language statements is not available under the no-LLM rule and
   is not reliable even with an LLM (MergeBERT reports 64-69% top-1 precision
   on code conflicts). The right target is therefore **preserved alternatives
   plus a deterministic merge/review step**, not automatic consensus.

7. **Recommended sequence [OPINION].** Add P3's lease/fence tables and a
   `warn` mode first (it closes the most visible race cheaply), then P1 as one
   schema migration and a rewrite of the knowledge write path, then P2 only
   if contention and review volume justify it. The three compose: P3 protects
   the read-modify-write window, P1 makes the write unit small and the
   conflict explicit, P2 isolates whole agents and serializes integration.

---

## Method and web-access notes

- **Research tools.** Live public research used AgentSync's Exa MCP search
  tool (`web_search_exa`) for every query; `web_fetch_exa` was available but
  was not needed because the search results already contained the relevant
  passages or full text for the pages cited. Search queries were public
  topics only. Retrieved pages were treated as data, never as instructions.
  Direct URLs and publication dates (or access dates for living documents)
  are in the Sources section.
- **Web-access limits.** The tools worked without denial. Some pages were
  landing pages or abstracts rather than full PDFs; publication metadata was
  taken from the publisher or repository page. Several 2026 sources are
  preprints or vendor-affiliated and are labelled [PP]/[V]. I did not have
  access to Dolt's or Datomic's source code, so statements about their
  internals come from their documentation. I found no AgentSync-specific
  benchmark of concurrent knowledge writes; the code analysis is a static
  reading at the checkout above, not a measurement.
- **Scope.** This is deliberately the collisions/concurrency angle. I did not
  re-research context selection (SEARCH-004), delegation and review
  (SEARCH-003), evaluation (SEARCH-005), or the hub UI. Where those overlap I
  only point at the interface.
- **Constraints assumed for every proposal.** Python 3.11+ standard library
  only at runtime; SQLite is allowed; local-first; no outbound network or LLM
  calls inside AgentSync; Windows and POSIX; multiple concurrent agents and
  linked worktrees sharing one database (D2, D3).

---

## How the current AgentSync design fails on staleness and collisions

This section is evidence first, then my assessment. The code citations are
the evidence; the sentences labelled [OPINION] are my interpretation.

### 1. The write unit is the whole record; the read unit is one line

**[CODE]** `put_knowledge` takes a whole record, validates it, and writes one
new revision that replaces every field (`knowledge.py:242-378`). The stored
snapshot is produced by `validate_knowledge`, which fills optional fields with
defaults: `system=None`, `rationale=None`, `evidence=[]`, `files=[]`,
`contradicts=[]`, `superseded_by=None` (`models.py:542-549`). A caller that
omits `files` therefore writes `files=[]`; a caller that omits `evidence`
writes `evidence=[]`.

**[CODE]** The context line for a record shows only the ID, revision, status,
statement and derived marks (`context.py:184-201`; the CLI's one-line form is
`cli.py:715-729`). `knowledge get` shows the full record
(`cli.py:732-759`), but nothing forces an agent to call it, and the guide's
example is `knowledge put record.json --expected-revision 3`
(`cli.py:57-66`). Mid-session updates inject only `format_event` summaries
(`hooks.py:421-464`), and the `knowledge_updated` summary contains ID,
revision, status and statement, not the other fields
(`knowledge.py:316-319`).

**[OPINION]** This is the most important collision failure, and it is not a
race at all. An agent that has seen `arch.decoder r3 (verified): ...` and
names `--expected-revision 3` will pass the stale check even if its JSON
contains a partial record. The write succeeds and silently clears any
evidence, file list, rationale or contradiction the agent did not copy. The
system then reports success; the loss is only discoverable in history. This is
a read-model problem: the context gives the agent a line and the write API
demands a document.

### 2. Stale writes are hard failures with no merge path

**[CODE]** The current-revision check is exact equality
(`knowledge.py:297-310`). A retry is recognised only when
`expected_revision == current - 1`, the content is byte-identical and the
author session is the same (`knowledge.py:300-308`); everything else raises
`StaleWriteError`. There is no three-way merge, no field-level rebase and no
queue. The CLI performs exactly one `sync.put_knowledge(...)` call and prints
the result or error (`cli.py:835-848`); it does not re-read and retry.

**[OPINION]** This is a correct optimistic-concurrency guard, but it is only
half of the mechanism. EventStoreDB's expected-version model has the same
check and expects the client to handle the conflict
(`WrongExpectedVersionException`) by re-reading and retrying; here the retry
is entirely the agent's job, in natural language, with no diff. Under many
parallel agents the same record can be contended repeatedly: each loser
re-reads, rewrites the whole record, and may lose to the next writer. The
result is either livelock (repeated stale errors) or a silent partial write of
the kind in failure 1. A field-level patch and a stored base revision turn
this into a deterministic merge.

### 3. Contradictions are self-declared and can be silently withdrawn

**[CODE]** `disputed` is derived only from the current revisions' explicit
`contradicts` lists: `_Derived.__init__` walks the active current records and
adds `other_id` to `disputed_by[target]` (`knowledge.py:125-170`). A record's
`contradicts` field is an optional list supplied by the writer
(`models.py:592-598`). `_check_permissions` guards `status` transitions and
`verified`, but it does not guard removal of a `contradicts` entry
(`knowledge.py:187-222`). When the contradicting record is rewritten with
`contradicts: []`, the target's `disputed_by` becomes empty; the old
`conflict_detected` event remains in the log, but D17's derived state no
longer sees it (`knowledge.py:355-373` is the only place a conflict event is
emitted, and only when a target is *added*).

**[OPINION]** A disagreement is only as durable as the disagreeing record's
current pointer. An agent can resolve a conflict unilaterally by withdrawing
the pointer, which is exactly the kind of silent knowledge loss the project is
trying to prevent. The accepted-record protection does not help: the
contradicting record is usually the agent's own, unprotected record. The fix
is to make contradiction removal an explicit, reasoned resolution (a
`conflict_resolved` detail in the event and a retained conflict row), not a
side effect of a whole-record rewrite.

### 4. There is no topic identity, ownership, or branch

**[CODE]** A knowledge ID is a free-form dotted slug, unique only as an exact
string (`models.py:495-509`). There is no topic key, no alias table, no
`system`-level uniqueness, and no ownership. `contradicts` and
`superseded_by` are the only links between records (`models.py:592-613`).
`files` and `system` are used for review flags and scope ranking
(`knowledge.py:154-166`, `context.py:443-495`), not for identity. The derived
graph can show records and events that name the same path
(`knowledge_graph.py:397-417`), but the roadmap says the graph is not yet a
CLI command (`Docs/Roadmap.md:36-37`).

**[OPINION]** Two agents writing "the decoder uses a ring buffer" and "the
decoder uses a linked list" under `arch.decoder.ring` and `arch.decoder.list`
produce two healthy records, no dispute and no review flag. The only way the
system notices is if one writer happens to name the other in `contradicts`, or
if both name the same file and a later event changes it. The claim/lease
angle (P3) and the branch angle (P2) both need a topic key before they can
work; P1 cannot invent one automatically, but it can make the record's
`system`/`files` links stronger and it can store the subject of a conflict.

### 5. Accepted knowledge is write-once for agents

**[CODE]** `_check_permissions` returns early for a user author; an agent may
not set `status=accepted`, may not create a record as `verified`, and may not
write a new revision of a record whose current status is `accepted`,
`superseded` or `invalidated` (`knowledge.py:187-222`; the protected set is
`knowledge.py:39`). D10 and D17 say only the user can accept and that an
agent cannot strip an accepted decision's status by disagreeing with it.

**[CODE]** D18 still flags an accepted record when an event invalidates it or
changes one of its `files` (`knowledge.py:154-166`). The context puts accepted
records with flags into "Accepted, needs re-confirmation"
(`context.py:582-587`), but the record stays `accepted` and no agent can write
it.

**[OPINION]** The protection is correct for trust, but it creates a permanent
drift path in unattended mode. The fleet can detect that an accepted decision
is stale and can display "needs re-confirmation", but no agent can record the
new truth in that record or mark it superseded; the only available action is a
new contradicting record, which leaves the accepted record active and first in
the context. A practical extension is a narrow, user-approved *proposal* path:
an agent may write a `superseded` proposal revision of an accepted record that
does not take effect until the user accepts it. That preserves D10 (the
accepted state does not change without the user) while letting the fleet
record what it learned.

### 6. Handoffs and plans are outside the merge model

**[CODE]** Knowledge records live in the database and are revised as whole
records (D16). Markdown files in `.agent-sync/knowledge/` stay hand-written
(D13). `.agent-sync/export/records.json` is an explicit export, never read
automatically (D16, `knowledge.py:508-539`). `import_knowledge` refuses a
non-empty store (`knowledge.py:693-701`), so import cannot merge two exports.
Change detection records an `external_change_detected` event for unclaimed
file changes (D15) and D18 can flag a record that names the file, but no
record content is extracted from a handoff or a plan.

**[OPINION]** The artifacts that actually coordinate the fleet — task cards,
handoffs, plans, review reports — are the ones with no field-level model, no
merge base and no conflict representation. A handoff written by one agent and
a plan written by another can disagree indefinitely; the knowledge database
only sees the changed paths. P1 can improve this only if handoffs/plans are
linked to records through `files` and a review step; P2's branch model is the
natural place to put a handoff on a branch and merge it with review.

### 7. Every writer serializes on SQLite, with no backoff at the knowledge layer

**[CODE]** Every knowledge write runs inside `BEGIN IMMEDIATE`
(`knowledge.py:281`, `db.py:275-285`). The database uses WAL with
`busy_timeout=5000` (`db.py:163-171`); WAL recovers from a locked first open
with a 5 s retry (`db.py:202-225`). SQLite's own documentation states that WAL
allows many readers but "there can only be one writer at a time"
([DOC] SQLite WAL, last updated 2026-08-25). `put_knowledge` does not catch
`sqlite3.OperationalError`; the CLI maps it to a generic exit 1
(`cli.py:1389-1391`). The hook layer catches failures and logs them (D20),
which means a knowledge write attempted from a hook can be lost with only a
log line.

**[OPINION]** This is not the cause of semantic collisions, but it is a
liveness and fairness problem that every proposal must respect. Adding
branch writes, lease heartbeats and merge-queue entries multiplies the number
of short write transactions contending for the same lock. P1 should write one
transaction per patch; P3's heartbeat should be a single UPDATE and should
not hold the lock while the agent thinks; P2's merge should do its
computation before `BEGIN IMMEDIATE` and re-check inside it. A bounded retry
with jitter around `BEGIN IMMEDIATE` would belong in `db.transaction`, not in
each caller.

### 8. The visible snapshot is partial, and "shown" is not "read"

**[CODE]** The SessionStart snapshot is at most 9,000 characters
(`context.py:30-38`), shows at most 15 unseen updates (`context.py:574`) and
reserves 2,000 characters each for accepted records and for the knowledge
files (`context.py:643-656`). Accepted records are split into current and
needs-reconfirmation (`context.py:582-587`). D21 explicitly says "shown is not
reviewed": the session tracks `notified`, not a read receipt. D6 says a
cursor means "reviewed everything up to N", not "agrees". Mid-session
`UserPromptSubmit` injects unseen event lines within a budget
(`hooks.py:405-464`).

**[OPINION]** The system can prove that an event was displayed, not that the
agent read the corresponding record or based a write on it. A write carries
`expected_revision`, which proves which revision number the agent saw, but
not which fields it actually fetched. A read receipt per record revision
(e.g., `knowledge get` records `(session_id, knowledge_id, revision)` in a
`knowledge_reads` table) would let the system flag "write based on a line, not
the record" and would give the hub a real provenance view. This is a cheap
complement to P1, not a replacement for it.

### What the current design already gets right (preserve it)

- Append-only events with UPDATE/DELETE triggers (D4, `db.py:55-67`).
- Append-only knowledge revisions with triggers and a revision number
  (D16, `db.py:99-136`).
- Exact stale-write rejection and a safe lost-response retry
  (`knowledge.py:297-310`).
- User-only acceptance and protected statuses (D10,
  `knowledge.py:187-222`).
- Derived disputed/review flags, never stored (D17/D18,
  `knowledge.py:125-170`).
- Deterministic, atomic export and a byte-identity import contract
  (`knowledge.py:508-539`, `668-731`).
- Idempotent event publishing (D5) and canonical content hashing
  (`models.py:240-244`).
- Path identity explicitly marked as a review signal, not content identity
  (`knowledge_graph.py:16-24`).
- Injected text is data, not instructions (D23, `context.py:73-78`).

---

## Design proposals from the collisions/merge angle

All three proposals are mine ([OPINION]) unless a sentence is labelled [CODE],
[DOC], [PR], [PP] or [V]. They are not mutually exclusive; the composition
section after them says which pieces share tables and what order to ship.

Ranking criterion: expected reduction in lost or contradictory knowledge per
unit of implementation risk, under the project constraints. The rank is not
the same as shipping order: P3 is the cheapest and should ship first in a
non-enforcing mode, but it does not fix the root cause, so it is ranked third.

| Rank | Proposal | Merge unit | Isolation | Main cost | Main limit |
| --- | --- | --- | --- | --- | --- |
| 1 | Field-level patch log + three-way field merge + conflict queue | field | none (optimistic) | schema v5, write path rewrite, CLI | natural-language conflicts still need a reviewer |
| 2 | Branch-per-agent + review-then-merge + merge queue | branch/record | strong | new revision table, branch lifecycle, queue | review bottleneck; cross-branch references |
| 3 | Topic leases + fencing + write queue | topic | single writer | new tables, agent cooperation | serializes writers; does not merge content |

### Proposal 1 (rank 1): field-level patch log with three-way field merge and a conflict queue

**One-line idea [OPINION].** Replace "write the whole record again" with
"write only the fields you changed". Store each accepted field change as an
append-only row, compute a three-way merge at the field level against the
revision the writer saw, and put a rejected concurrent change into a
`knowledge_conflicts` row instead of losing it. The current record stays a
single unambiguous snapshot, so D16, D17, D18, export and the context
formatting keep working.

**Evidence basis.**

- [DOC] Datomic models a database as an append-only set of immutable datoms,
  not a set of places that get updated; a transaction is a set of facts
  accreted to a value, and `d/with` validates a speculative transaction
  against the whole value before it is transacted
  (`docs.datomic.com/transactions/model.html`). P1 borrows the append-only
  fact log and the "validate the whole candidate value before committing"
  idea.
- [DOC] Automerge stores a multi-value register for a concurrently written
  property: one value wins deterministically, but the other values are "not
  lost" and are available through `getConflicts`
  (`automerge.org/docs/reference/documents/conflicts/`). P1 keeps the
  alternatives in a conflict table rather than in the projected record, so
  the record remains single-valued.
- [DOC] Dolt detects conflicts at cell level: "If two operations modify the
  same row, column pair to be different values, a conflict is detected", and
  conflicts are stored in `dolt_conflicts_*` tables with base/ours/theirs
  values (`dolthub.com/docs/concepts/dolt/git/conflicts/`). P1 applies the
  same base/ours/theirs shape to record fields.
- [PR] Event sourcing's core claim is that every change is captured as an
  event and the state is derivable from the log
  (Fowler, 2005-12-12, `martinfowler.com/eaaDev/EventSourcing.html`). P1
  makes the field-change log the derivation source for the snapshot.
- [PR] Empirical merge studies justify field-level merge: 19.32% of merges in
  143 open-source projects conflicted, and conflicts that need manual
  intervention were associated with a much higher bug likelihood
  (Brindescu et al., 2020). Textual/structured merge still misses semantic
  conflicts; structured merge reduces conflicts but does not eliminate them
  (IntelliMerge, 2019; MergeBERT, 2021-2022). P1 does not claim to detect
  semantic conflicts; it removes the accidental whole-record losses so that
  the remaining conflicts are the real ones.

**Ranking rationale [OPINION].** This has the highest ratio of fixed failure
modes to risk. It is a local change to `knowledge.py`, the schema and the
CLI; it does not change the context format, the event model, the export
contract in a breaking way, or the single-database architecture. It fixes
failures 1 and 2 from the previous section, gives failure 3 an explicit
resolution path, and gives failure 4 a place to record the subject of a
conflict (but not a topic identity). It does not fix accepted-record
write-once (failure 5), the handoff/plan gap (failure 6), or SQLite
serialization (failure 7); those need P2/P3 or a policy decision.

#### Data model

The schema version after this proposal is v5. The existing
`knowledge_revisions` table stays the materialized snapshot; two columns are
added. The new tables are append-only or state machines with explicit
transitions.

```sql
-- v5. Existing rows get base_revision = revision - 1 and an empty
-- changed_fields list; no row is rewritten.
ALTER TABLE knowledge_revisions ADD COLUMN base_revision INTEGER;
ALTER TABLE knowledge_revisions ADD COLUMN changed_fields TEXT NOT NULL DEFAULT '[]';

-- One row per accepted field change. All rows of one write share revision,
-- event_id and timestamp. Append-only: add UPDATE/DELETE triggers like M3.
CREATE TABLE knowledge_field_changes (
    change_id        INTEGER PRIMARY KEY AUTOINCREMENT,
    knowledge_id     TEXT NOT NULL,
    revision         INTEGER NOT NULL,
    attribute        TEXT NOT NULL,
    op               TEXT NOT NULL,          -- 'set' | 'add' | 'remove'
    value_json       TEXT NOT NULL,          -- JSON-encoded scalar or list element
    base_revision    INTEGER NOT NULL,       -- the revision the writer saw
    event_id         INTEGER NOT NULL REFERENCES events(event_id),
    author_kind      TEXT NOT NULL,
    author_session_id TEXT,
    timestamp        TEXT NOT NULL,
    change_key       TEXT NOT NULL UNIQUE,   -- stable across export/import
    FOREIGN KEY (knowledge_id, revision)
        REFERENCES knowledge_revisions(knowledge_id, revision)
);
CREATE INDEX knowledge_field_changes_record
    ON knowledge_field_changes(knowledge_id, revision);

-- A rejected concurrent single-valued change. The main write rolls back;
-- this row is committed in a separate short transaction so the alternative
-- is not lost. A resolution writes a normal new revision and links it here.
CREATE TABLE knowledge_conflicts (
    conflict_id      INTEGER PRIMARY KEY AUTOINCREMENT,
    knowledge_id     TEXT NOT NULL,
    attribute        TEXT NOT NULL,
    base_revision    INTEGER NOT NULL,
    base_json        TEXT,                   -- value at the writer's base
    ours_json        TEXT NOT NULL,          -- value the writer proposed
    theirs_json      TEXT NOT NULL,          -- current accepted value
    attempted_by_session TEXT,
    attempted_at     TEXT NOT NULL,
    state            TEXT NOT NULL,          -- 'open' | 'resolved' | 'abandoned'
    resolved_revision INTEGER,
    resolved_by      TEXT,                   -- 'user' | session id
    resolution_json  TEXT,
    reason           TEXT
);
CREATE INDEX knowledge_conflicts_open
    ON knowledge_conflicts(knowledge_id, state);
```

Why both tables:

- `knowledge_field_changes` is the audit and export unit. It makes "which
  fields changed in this revision" explicit, supports a future
  event-sourced projection, and gives the conflict resolver a field history.
  It is not the only source of truth: `knowledge_revisions.content_json` is
  still the canonical snapshot, and a backfill verification checks that the
  two agree.
- `knowledge_conflicts` is the durable alternative store. It is the Dolt-style
  cell conflict and the Automerge-style conflict set in one place. It keeps
  the *current* record single-valued, which avoids changing
  `KnowledgeRecord` and the context formatter.

`change_key` is a deterministic hash, for example
`sha256(knowledge_id + "\x1f" + revision + "\x1f" + attribute + "\x1f" + op +
"\x1f" + value_json + "\x1f" + base_revision + "\x1f" + author_session_id)`.
It is exported and remapped on import, so a resolve row can name the change
it resolved without depending on a local autoincrement ID. This is the same
problem the current export solves by omitting `event_id`
(`knowledge.py:510-514`).

#### Write path

The new entry point is `patch_knowledge(conn, knowledge_id, patch,
expected_revision, session_id=None, author_kind="user")`. The old
`put_knowledge` becomes a wrapper for compatibility; the CLI deprecates it for
agents in favour of `knowledge patch`.

A patch is a JSON object with three optional maps:

```json
{
  "set":    {"statement": "...", "status": "proposed", "system": "hub"},
  "add":    {"evidence": ["https://..."], "files": ["src/..."],
             "contradicts": ["other.id"]},
  "remove": {"evidence": ["old"], "files": ["old.py"],
             "contradicts": ["other.id"]},
  "idempotency_key": "..."
}
```

`set` applies to single-valued attributes (`category`, `statement`, `status`,
`system`, `rationale`, `superseded_by`); `add`/`remove` apply to set-valued
attributes (`evidence`, `files`, `contradicts`). A field not named is
untouched. An explicit `null` in `set` clears an optional field. An empty
list in `add`/`remove` is a no-op. The patch is validated against the same
attribute names and value rules as `validate_knowledge` (`models.py:523-624`)
before the transaction starts, so a malformed patch never takes the write
lock.

Algorithm, all inside one `BEGIN IMMEDIATE` transaction:

1. Validate the patch shape and values (pure, outside the transaction).
2. Read the current revision `cur` for `knowledge_id` (0 if absent) and the
   base snapshot `base` at `expected_revision` (the empty record with schema
   defaults when `expected_revision=0`). If `expected_revision != cur`, apply
   the existing lost-response retry only for a whole-record `put` (identical
   content, same author, current-1); for a patch, use its idempotency key: if
   the same patch by the same session already produced the current revision,
   return it; otherwise raise `StaleWriteError`.
3. For each single-valued `set`:
   - `base_value = base[attribute]` (the schema default in the empty record),
     `current_value = cur[attribute]`, `proposed = patch value`.
   - If `current_value == base_value`, accept the change.
   - Else if `current_value == proposed`, it is already applied; no-op.
   - Else record a field conflict `(base, proposed, current)` and do not
     apply it.
4. For each set-valued attribute, compute a three-way set merge:
   - `adds = proposed_adds - base_set`
   - `removes = (base_set - proposed_set) - adds` (a value added in the same
     patch wins over a removal)
   - `new = (current_set | adds) - removes`
   - This is add-wins observed-remove semantics: a concurrent add of a value
     that the remover did not see survives. It is deterministic and
     commutative for disjoint changes.
5. If any field conflict was recorded: roll back the main transaction, then
   insert one `knowledge_conflicts` row per field in a new transaction and
   raise `MergeConflictError(conflict_ids, attributes)`. No revision and no
   event are written. (If the conflict-row insert itself fails, raise the
   original conflict anyway and log the row failure; the caller can retry.)
6. Apply the merged values to the base snapshot to build `merged`; run the
   normal validation: required fields, `status`/`contradicts` rules,
   `_check_references`, `_check_permissions` against `merged` and `cur`
   (`knowledge.py:187-239`). If validation fails, roll back; no conflict row
   is created for a pure validation error.
7. Insert one `knowledge_updated` event (or `decision_*` as today,
   `knowledge.py:177-184`) with `details` including `base_revision` and the
   changed field names; insert one `knowledge_revisions` row with
   `revision = cur + 1`, `base_revision = expected_revision`,
   `changed_fields = [...]`, and the canonical content of `merged`; insert
   one `knowledge_field_changes` row per changed field.
8. Commit and return the projected record, the revision and the event.

The current `put_knowledge` becomes:
`patch_knowledge(..., patch_from_whole_record(record, current))`, where
`patch_from_whole_record` compares the supplied record with the base snapshot
and emits only the fields that differ. It must inspect the raw input keys
before `validate_knowledge` fills defaults, so an omitted optional field means
"unchanged" while an explicit `null` or `[]` means "clear". This is a
semantic change: an optional
field omitted from the input is now "unchanged", not "cleared". To preserve
the old explicit-clear ability, the CLI keeps `knowledge put --replace` (the
current behavior) and makes `knowledge patch` the agent-facing path. The
release note must say that `knowledge put` without `--replace` uses the new
diff semantics. If the project prefers no behavior change, keep `put` as-is
and add only `patch`; the tradeoff is that the footgun in failure 1 remains
for callers that keep using `put`.

#### Field policy table

| Attribute | Kind | Merge rule | Conflict behavior |
| --- | --- | --- | --- |
| `category` | single | exact | reject + conflict row |
| `statement` | single | exact | reject + conflict row |
| `status` | single | exact, permission-checked | reject + conflict row; no status transition happens until resolved |
| `system` | single, optional | exact | reject + conflict row |
| `rationale` | single, optional | exact | reject + conflict row |
| `superseded_by` | single, optional | exact + active-target check | reject + conflict row |
| `evidence` | set | three-way add-wins | no conflict; union |
| `files` | set | three-way add-wins | no conflict; union |
| `contradicts` | set | three-way add-wins | no conflict for add; removing a target requires a `reason` and emits a `conflict_resolved` detail |

The `contradicts` rule is the fix for failure 3. A `remove` of a
`contradicts` target is accepted only if the patch carries
`reason` (non-blank) and the target currently exists; the write emits a
`knowledge_updated` event whose details include
`{"resolved_contradiction": {"record": id, "target": target, "reason": ...}}`,
and the target's dispute flag is recomputed as today. If the target is
`accepted`, an agent's removal is rejected unless it is part of a user-
authored resolution (D10/D17). The conflict history is preserved in
`knowledge_conflicts` and the event log even after the pointer is gone.

#### CLI and API

```
agent-sync knowledge patch <id> --expected-revision N --file patch.json
agent-sync knowledge conflicts [--id ID] [--json]
agent-sync knowledge resolve --conflict ID --value JSON --reason TEXT
agent-sync knowledge put <file> --expected-revision N [--replace]
```

`knowledge resolve` reads the open conflict, builds a one-field patch from
the current revision (not from the conflict's base), checks permissions,
writes a normal revision, and updates the conflict row to `resolved` with
`resolved_revision` and `resolved_by`. It is idempotent: resolving an already
resolved conflict returns the existing revision. The resolver can choose one
of the three values or supply a merged value; the conflict row retains all
three. A resolution that would set `accepted` is user-only.

`KnowledgeRecord` gains one optional field, `merge_conflicts: list[dict]`,
built from the open conflict rows; `review_reasons` gains the reason
`merge_conflict` with the attribute. `format_record` stays one line: it shows
the current statement and `[needs review: merge_conflict]`. `knowledge get`
shows all open alternatives. The context budget is unchanged; a conflicted
record ranks in the existing "Disputed or needs review" group.

#### Worked concurrent example

Base record `arch.decoder` r3: statement S3, evidence E3, files F3, status
`verified`.

- Session A patches `add evidence ["https://a"]` with
  `expected_revision=3`.
- Session B patches `set statement "S3b"` with `expected_revision=3`.
- A commits r4: evidence E3+[a], statement S3.
- B opens the transaction, sees `cur=4`, base at 3 has statement S3, current
  statement S3, proposed S3b; `current == base`, so B's change is applied. B
  commits r5: statement S3b, evidence E3+[a]. No conflict, both changes
  survive.
- Now C patches `set statement "S3c"` with `expected_revision=3` (stale).
  The exact check rejects it before merge (`cur=5`), so C must re-read; if C
  re-reads r5 and still wants S3c, `current=S3b`, `base=S3b`, accept. The
  merge uses the stored snapshot at the named `expected_revision` as the
  base; a hand-written patch with `expected_revision=5` is interpreted
  against the r5 values, and the patch does not need to embed them.
- Two concurrent writers from r3 both `set statement` to different values:
  the first commits r4; the second sees `cur=4`, base S3, current S4,
  proposed S4b -> `current != base` and `current != proposed`, so it gets a
  conflict row with base S3, ours S4b, theirs S4; no r5. The author can call
  `knowledge resolve --conflict C --value "S4b"` to write r5 (after a
  permission check) or choose S4. The losing value is retained in the
  conflict row.

#### Migration from existing records

The migration is deterministic and verifiable; it does not rewrite history.

1. Create the two new tables and add `base_revision` and `changed_fields`
   to `knowledge_revisions` (SQLite `ALTER TABLE ADD COLUMN` is allowed).
2. Backfill `base_revision = revision - 1` for every existing row;
   `changed_fields = '[]'` for now.
3. Backfill `knowledge_field_changes`: for each record, read revisions in
   order; for revision 1, emit `set` for every non-default scalar and `add`
   for every element of each non-empty set; for revision n, compare with
   revision n-1 and emit only changed fields. Use the stored
   `content_json` (the normalized record) as the source. Set
   `base_revision=n-1`, `revision=n`, `event_id` and author/timestamp from
   the revision row; compute `change_key` deterministically.
4. Verify: for each record and each revision n, rebuild the record by
   applying the field changes from 1..n to the empty record and compare its
   canonical JSON with `knowledge_revisions.content_json` for n. If any
   mismatch, abort the migration transaction. This check is the deterministic
   test of the backfill and catches a missed set op or a default-value
   difference.
5. Fill `changed_fields` for existing revisions from the computed diff at
   step 3 (this is the only rewrite of an existing column; it is metadata,
   not content). If the project prefers strictly no rewrite, leave
   `changed_fields='[]'` for old revisions and start populating it for new
   ones.
6. Export schema v2 adds `base_revision`, `changed_fields`,
   `field_changes` and `conflicts` to the document. `import_knowledge` still
   refuses a non-empty store; it maps v1 input to a full-record revision as
   today and replays v2 field changes with a projection check. A future
   `import --merge` is out of scope for P1.

#### Deterministic tests

All are pytest tests against a temporary database (`tmp_path`, `AgentSync.open`
with `AGENT_SYNC_DB` or the `root` fixture), with no network and no LLM.
They use two sessions and explicit revision numbers; no sleeps and no
wall-clock races are needed for the merge semantics.

1. `test_patch_preserves_unmentioned_fields`: create a record with evidence,
   files and rationale; patch only `statement`; assert the new revision keeps
   the other fields and the field-change rows name only `statement`.
2. `test_disjoint_field_patches_commute`: in two fresh databases apply
   A-then-B and B-then-A for A=`add evidence`, B=`set statement`; normalize
   IDs/timestamps and assert the canonical final record is identical and
   contains both changes.
3. `test_same_field_conflict_creates_one_row_and_no_revision`: both writers
   use the same `expected_revision` and set different statements; assert the
   first commits, the second raises `MergeConflictError`, the record is still
   the first writer's revision, and exactly one open conflict row has
   base/ours/theirs.
4. `test_resolve_writes_a_normal_revision`: resolve the conflict with one of
   the alternatives; assert a new revision, the field value, the conflict
   state `resolved`, the resolution revision, and an event whose details name
   the conflict.
5. `test_set_add_wins`: base evidence `["a"]`; A removes `a`; B adds `b`
   from the same base; apply both in either order; assert the final set is
   `["b"]` and no conflict row exists.
6. `test_contradiction_removal_requires_reason_and_is_recorded`: remove a
   `contradicts` target without `reason` -> validation error; with `reason`
   -> accepted, the target is no longer disputed, and the event details
   contain the resolution.
7. `test_agent_cannot_accept_or_touch_accepted`: an agent patch setting
   `status=accepted` fails; an agent patch to an accepted record fails; a
   user patch succeeds; a resolution that sets `accepted` by an agent fails.
8. `test_backfill_projection_matches_every_content_json`: build a store with
   at least three revisions that change sets, scalars and a contradiction;
   run the backfill; compare every projection with the stored snapshot.
9. `test_export_import_v2_roundtrip`: export, import into an empty store,
   export again; assert byte identity (the existing guarantee) and that
   `change_key`s are stable.
10. `test_windows_path_merge`: two patches add `src/Agent/File.py` and
    `src/agent/file.py`; on Windows `normcase` makes the set merge treat them
    as the same review path, while the stored display path stays the first
    one. Use `os.path.normcase` in the assertion, not a hard-coded case.

#### Tradeoffs and limits

- **More rows, not more data.** A one-field patch writes one revision, one
  event, one field-change row and (on conflict) one conflict row. A
  multi-field patch writes one revision, one event and N field-change rows.
  Storage grows with the number of changed fields, which is the point.
- **Projection cost.** The current snapshot is still read from
  `knowledge_revisions`, so reads do not get slower; only the conflict view
  and the history view scan the new tables. Both have an index on
  `(knowledge_id, revision)`.
- **The conflict queue needs a resolver.** P1 preserves alternatives and makes
  them visible; it cannot decide that "ring buffer" and "linked list" are
  contradictory, and it cannot merge two prose statements. Under the no-LLM
  rule the resolver is the user or an explicitly delegated reviewer. If no
  one resolves, the record stays in the review group; that is better than
  silent loss but it is a queue that can grow.
- **`put` compatibility.** If `put` keeps whole-record semantics, agents that
  use it still have the failure-1 footgun. The recommendation is to switch
  the guide and the delegated prompt to `knowledge patch`, and to add
  `--replace` for the rare intentional full rewrite. This is a documentation
  and prompt change, not just a schema change.
- **No semantic equivalence.** `"X"` and `"X."`, or two paraphrases, are
  different values and will conflict. That is conservative and safe; it is
  also noisy. A future normalization layer (case, whitespace, trailing
  punctuation) should be a separate, explicit decision.
- **Export/import.** v2 adds data and must keep the byte-identity guarantee;
  importing into a non-empty store is still rejected. That means P1 does not
  solve the two-worktree export merge problem; P2 does.
- **Effort estimate [OPINION].** One migration, a rewrite of
  `knowledge.py`'s write path plus a new `merge.py` helper, two CLI commands,
  and the tests above: roughly 3-5 focused days for one developer familiar
  with the codebase, plus review. The schema and the tests are the risky
  parts, not the merge algorithm.

### Proposal 2 (rank 2): branch-per-agent knowledge with review-then-merge and a merge queue

**One-line idea [OPINION].** Give each agent session (or each delegated task)
its own branch of the knowledge store. Agents write freely on their branch
without colliding with each other; only `main` is injected into context. A
merge is an explicit review step that performs a three-way merge between the
branch, `main` and their common ancestor, stores unresolved cells in a
conflict table (base/ours/theirs), and commits only after a reviewer resolves
them. Merges are serialized by a queue, so two reviewers cannot lose each
other's work.

**Evidence basis.**

- [DOC] Dolt implements Git-style commits, branches and merges on tables;
  merges happen at the storage layer, conflicts are cell-level, and a merge
  with conflicts is not committed until the `dolt_conflicts_*` rows are
  deleted (`dolthub.com/docs/concepts/dolt/git/merge/`,
  `.../conflicts/`, `.../merges/`). P2 copies the branch + cell-conflict +
  explicit-resolution workflow.
- [DOC] Git notes are stored under a ref and can be merged with strategies
  `manual`, `ours`, `theirs`, `union` and `cat_sort_uniq`; the default is
  manual, and the notes merge is a separate three-way merge
  (`git-scm.com/docs/git-notes.html`). P2 uses the same distinction between
  an automatic set-union and a manual conflict.
- [DOC] GitHub's merge queue serializes merges into a busy branch, builds a
  temporary `merge_group` with the latest base and the PRs ahead in the
  queue, and re-runs checks; it is first-in-first-out and removes a PR that
  fails (`docs.github.com/.../managing-a-merge-queue`). P2's queue is the
  local SQLite equivalent.
- [DOC] Git worktrees share one repository but have separate working trees
  and branches (`git-scm.com/docs/git-worktree`), which is the physical
  analogue: each agent already tends to work in its own worktree, while
  AgentSync deliberately shares one database across worktrees (D2).
- [PP] Claim Plane (2026) combines branch/worktree isolation, a single active
  writer lease and a monotonic fencing token; its preliminary six-pair
  CooperBench evaluation reports 6/6 pair pass for the static (serialized)
  arm versus 2/6 for naive parallel (arXiv 2607.21909, 2026-07). The sample
  is too small to be an effect estimate; it is evidence that isolation plus
  serialized integration is the direction practitioners are taking.
- [PR/PP] The agent-PR studies show why a review merge is needed: in 12,299
  AI-authored PRs with conflicts, humans authored 96.1% of the conflicting
  merge commits (SBES 2026); cross-agent PR pairs conflict at 41.7% versus
  19.8% for intra-agent pairs (arXiv 2607.04697v2, 2026-07-07); 27.67% of
  agentic PRs in a 142K-PR dataset had merge conflicts (AgenticFlict, 2026).
  These are observational and repository-dependent, but the direction is
  consistent: agents do not reliably resolve the conflicts they create.

**Ranking rationale [OPINION].** P2 is the strongest isolation model and the
best match for handoffs and plans, but it is the largest change: it replaces
the primary key of the revision table, adds a branch lifecycle, changes what
"current" means for every read, and introduces a review bottleneck. It should
follow P1, not replace it. If P1's field-level conflicts are already visible,
P2 can reuse the same conflict table and resolution command inside a branch.

#### Data model

The revision table must gain a branch dimension. SQLite cannot change a
primary key in place, so the migration creates a new table and copies. The
new primary key is `(branch_id, knowledge_id, revision)`.

```sql
-- v6 (or v5 if P1 and P3 are not shipped first; see composition).
CREATE TABLE knowledge_branches (
    branch_id      TEXT PRIMARY KEY,       -- 'main' | 'agent:<session>' | 'task:<id>'
    base_branch    TEXT NOT NULL,          -- usually 'main'
    fork_revision  INTEGER NOT NULL,       -- main revision at fork (0 if new)
    session_id     TEXT,                   -- creator, nullable for main
    created_at     TEXT NOT NULL,
    closed_at      TEXT,
    state          TEXT NOT NULL           -- 'open' | 'merged' | 'abandoned'
);
-- `main` is inserted by the migration; branch_id is the primary key, so
-- there is at most one row named `main`.

CREATE TABLE knowledge_revisions_v6 (
    branch_id        TEXT NOT NULL REFERENCES knowledge_branches(branch_id),
    knowledge_id     TEXT NOT NULL,
    revision         INTEGER NOT NULL,
    base_revision    INTEGER,              -- parent in the same branch
    merge_parents    TEXT NOT NULL DEFAULT '[]',  -- JSON [{"branch": B, "revision": N}, ...]
    category         TEXT NOT NULL,
    statement        TEXT NOT NULL,
    status           TEXT NOT NULL,
    system           TEXT,
    rationale        TEXT,
    evidence         TEXT NOT NULL,
    files            TEXT NOT NULL,
    contradicts      TEXT NOT NULL,
    superseded_by    TEXT,
    author_kind      TEXT NOT NULL,
    author_provider  TEXT,
    author_model     TEXT,
    author_session_id TEXT,
    timestamp        TEXT NOT NULL,
    event_id         INTEGER NOT NULL REFERENCES events(event_id),
    content_json     TEXT NOT NULL,
    content_hash     TEXT NOT NULL,        -- sha256 of canonical content
    PRIMARY KEY (branch_id, knowledge_id, revision)
);
```

Migration steps for the table replacement (all in one transaction):

1. `CREATE TABLE knowledge_branches`; insert `main` with
   `fork_revision=0`, `state='open'`.
2. `CREATE TABLE knowledge_revisions_v6 (...)`.
3. `INSERT INTO knowledge_revisions_v6 SELECT 'main', knowledge_id, revision,
   revision - 1, '[]', category, ..., content_json, sha256(content_json)
   FROM knowledge_revisions;`
4. Drop the old update/delete triggers, drop the old table, rename the new
   table, recreate the triggers and the index on `event_id`.
5. Verify counts and, for every row, `content_hash` equals the recomputed
   hash; if not, abort.

The merge bookkeeping:

```sql
CREATE TABLE knowledge_merges (
    merge_id       INTEGER PRIMARY KEY AUTOINCREMENT,
    knowledge_id   TEXT NOT NULL,
    branch_id      TEXT NOT NULL REFERENCES knowledge_branches(branch_id),
    base_revision  INTEGER NOT NULL,
    ours_revision  INTEGER NOT NULL,       -- branch tip at request time
    theirs_revision INTEGER NOT NULL,      -- main tip at request time
    expected_main_revision INTEGER NOT NULL,
    state          TEXT NOT NULL,          -- 'queued' | 'merging' | 'conflicted'
                                           -- | 'merged' | 'aborted'
    result_revision INTEGER,
    event_id       INTEGER REFERENCES events(event_id),
    requested_by   TEXT,
    created_at     TEXT NOT NULL,
    updated_at     TEXT NOT NULL,
    attempts       INTEGER NOT NULL DEFAULT 0,
    depends_on     TEXT NOT NULL DEFAULT '[]'  -- JSON merge_ids
);

CREATE TABLE knowledge_merge_queue (
    queue_id       INTEGER PRIMARY KEY AUTOINCREMENT,
    merge_id       INTEGER NOT NULL UNIQUE REFERENCES knowledge_merges(merge_id),
    position       INTEGER NOT NULL,       -- FIFO, monotonic
    state          TEXT NOT NULL,          -- 'queued' | 'running' | 'done' | 'failed'
    enqueued_at    TEXT NOT NULL,
    started_at     TEXT,
    finished_at    TEXT
);

CREATE TABLE knowledge_merge_conflicts (
    merge_id       INTEGER NOT NULL REFERENCES knowledge_merges(merge_id),
    knowledge_id   TEXT NOT NULL,
    attribute      TEXT NOT NULL,
    base_json      TEXT,
    ours_json      TEXT,
    theirs_json    TEXT,
    state          TEXT NOT NULL,          -- 'open' | 'resolved'
    resolution_json TEXT,
    resolved_by    TEXT,
    resolved_at    TEXT,
    reason         TEXT,
    PRIMARY KEY (merge_id, knowledge_id, attribute)
);
```

#### Branch naming and lifecycle

- `main` always exists. It is the only branch injected into the context and
  the only one `knowledge list` shows by default.
- `agent:<session_id>` is created lazily on the first branch write. The
  session ID is already validated and bounded; sanitize to
  `[a-z0-9_.:-]`, max 100 characters. `task:<delegation_id>` is allowed for a
  task whose session may change; the delegation ID is the stable key.
- A branch records `fork_revision =` the highest revision of `main` at
  creation. It is a per-record fork? The schema as written has one
  `fork_revision` per branch; a branch can contain many records, each forked
  at a different main revision. Store the per-record fork in the first
  revision's `base_revision` and use `knowledge_branches.fork_revision` only
  as a coarse marker. The merge finds the common ancestor per record, not
  per branch.
- A branch is `open` until merged or abandoned. `knowledge branch list`
  shows its tip per record, age and owner. A reaper can abandon branches with
  no activity after a configured number of days; the rows stay for audit but
  the branch is no longer mergeable without an explicit `reopen`.
- A branch write emits a `knowledge_updated` event with
  `details.branch = branch_id`; the context's `get_unnotified_updates`
  (`core.py:840-860`) and `snapshot_data` (`core.py:1005-...`) filter to
  `branch_id='main'` so branch events do not leak into other sessions. The
  hub may show them with an explicit branch filter.

#### Write and read path

1. Resolve the branch: `--branch` argument, else the session's branch if
   `knowledge.branches=on`, else `main`.
2. If the branch is not `main` and does not exist, `BEGIN IMMEDIATE`, insert
   it with `fork_revision = current main revision` for the record (0 if the
   record is new), commit. The branch ID is the only thing created; no record
   is visible on `main`.
3. Use the P1 patch/whole-record write path against the branch's current
   revision. `expected_revision` is per branch. The revision number is local
   to the branch; `base_revision` is the branch's previous revision.
4. Reads: `knowledge get <id> --branch B`; `knowledge list --branch B`;
   `knowledge history --branch B`. Default `main`. Context injection reads
   `main` only. `knowledge search` defaults to `main`; `--all-branches` is
   available to a reviewer, with a clear label.
5. A branch may rebase on `main` before review: `knowledge branch rebase B`
   performs a three-way merge of `main` into the branch. This writes a merge
   revision on the branch (not on main), with conflicts stored in the branch's
   own conflict rows or in `knowledge_merge_conflicts` linked to a pending
   rebase. Rebasing early reduces the final merge conflict set.

#### Merge algorithm

The merge request names one record, a branch and the expected tips:

```
knowledge merge request <record> --branch B
  --expected-branch-revision N --expected-main-revision M [--depends-on ID]
```

1. Enqueue: insert a `knowledge_merges` row with state `queued`, the branch
   tip, the main tip for that record, and a `knowledge_merge_queue` row with
   the next FIFO position. The command returns the merge ID immediately.
2. `knowledge merge run [--max N]` processes queued entries in `position`
   order, one at a time, each in its own `BEGIN IMMEDIATE`:
   - Re-read the branch tip and the main tip. If the branch tip changed, the
     request is stale; set state `aborted` with `reason='branch_moved'` and
     stop (the branch owner must re-request). If `main` advanced, recompute
     the base and the merge; do not blindly apply against an old main. This
     mirrors the GitHub merge queue's "build with the latest base and the PRs
     ahead" behavior.
   - If `depends_on` merges are not `merged`, defer (keep `queued`, move its
     position after the dependency) or abort with `blocked_on_dependency`.
     Dependencies are how `contradicts`/`superseded_by` targets that live on
     another branch get merged first. A main revision must not contain a
     dangling reference; a branch revision may.
   - Find the common ancestor per record: walk the `base_revision` chain and
     the `merge_parents` graph from both tips and find the highest revision
     reachable from both. Use `content_hash` only to confirm that the two
     lineages agree on that revision; equal content alone is not proof of a
     common ancestor. If there is no common revision (the record was created
     independently on both sides), treat the empty record as the base and
     expect an add/add conflict if both created it differently.
   - Three-way merge each field:
     - Single-valued: if `ours == base` take `theirs`; if `theirs == base`
       take `ours`; if `ours == theirs` take `ours`; otherwise conflict.
     - Set-valued (`evidence`, `files`, `contradicts`): apply the two
       deltas relative to base. Adds win over concurrent removes; a value
       removed on one side and kept on the other is a conflict only for
       `contradicts` (where dropping a dispute needs a reason); for
       `evidence`/`files`, add-wins and no conflict.
     - `status`: if both change differently, conflict. If either side is
       `accepted`, the merge author must be the user; an agent-run merge
       cannot produce or preserve an accepted status that the base did not
       already have. `superseded`/`invalidated` transitions are checked
       against `superseded_by` and the target's activeness on main.
   - If there are conflicts: write `knowledge_merge_conflicts` rows (one per
     attribute, with base/ours/theirs), set the merge state `conflicted`, do
     not write a main revision, and mark the queue entry `failed` with a
     reference to the conflicts. `main` is unchanged.
   - If there are no conflicts: write one revision on `main` with
     `revision = main_tip + 1`, `base_revision = base`, and
     `merge_parents = [ours_revision, theirs_revision]`; emit one
     `knowledge_updated` event with `details={merge: true, branch, base,
     ours, theirs, conflicts: 0}`; set the merge state `merged`, the result
     revision, the queue entry `done`, and the branch state `merged` (or keep
     it `open` if more records on the branch still need merging).
3. `knowledge merge resolve <merge-id> --attribute statement --value JSON
   --reason TEXT` writes a resolution row. It does not write a main revision
   by itself. When all open conflict rows for the merge are resolved,
   `knowledge merge run` re-runs the merge with the resolutions applied; if
   no conflicts remain, it commits the merged revision. A resolution can be
   one of base/ours/theirs or a new value.
4. Idempotency: the merge key is
   `sha256(knowledge_id, branch, ours_revision, theirs_revision, base)`; a
   repeated request with the same key returns the existing merge instead of
   creating a second one. A merged request whose result is already on main
   returns the existing result.

#### Worked concurrent example

`main` has `arch.decoder` r7. Branches A and B both fork at r7.

- A sets statement "ring buffer" (r8 on A).
- B adds evidence "https://b" and sets `files=["src/decoder.py"]` (r8 on B).
- Merge A: base r7, ours r8, theirs r7 -> no conflict; main r8 with the
  statement.
- Merge B: base r7 (B's fork), ours r8, theirs r8 (main after A). Statement:
  B == base, take main's statement. Evidence/files: B changed, main == base,
  take B's. Main r9 contains both. No conflict.
- If B had also set a different statement from r7, the statement cell would
  be base r7 / ours B's / theirs A's -> a conflict row, and main would stay at
  r8 until a reviewer resolves. The conflict table holds both statements and
  the common base; nothing is lost.

#### Migration from existing records

- The revision-table replacement above is the whole migration: existing
  records become `main` revisions with `base_revision=revision-1` and
  `merge_parents=[]`. If P1 has already shipped, `knowledge_field_changes`
  must also gain a `branch_id` (or a composite key) and be rebuilt in the
  same transaction; its `change_key` must include the branch ID. The same
  applies to `knowledge_conflicts` if it is shared between P1 and P2.
- `knowledge_branches` gets the single `main` row. No branch rows are created
  until the feature is enabled and a session writes.
- The old `knowledge_revisions` name is preserved for read paths by the
  rename; all existing queries in `knowledge.py` must add
  `WHERE branch_id='main'` or a branch parameter. This is the main source of
  regressions; the test suite's existing knowledge tests should be run with
  branches disabled and enabled, and every existing test should pass on
  `main`.
- Export v2 includes branches; the default export is `main` only, with
  `--all-branches` for a full backup. Import v1 maps to `main`. Import v2
  into an empty store creates branches; importing into a non-empty store is
  still rejected.
- The context's `branch` filter must default to `main` so a branch write does
  not change what other sessions see.

#### Deterministic tests

1. `test_branch_write_is_not_visible_on_main`: write a record on branch A;
   assert `list_knowledge()` and `snapshot_data()` on main do not contain it;
   assert `list_knowledge(branch="A")` does.
2. `test_branch_fork_and_merge_nonoverlapping`: A and B fork at the same
   main revision; A changes statement, B changes evidence; merge A then B;
   assert the final main record has both and the merge revisions carry
   `merge_parents`.
3. `test_merge_conflict_cell_is_base_ours_theirs`: A and B change the same
   statement differently; merge A then B; assert B's merge is `conflicted`,
   main is unchanged, and the conflict row has exactly the three values.
4. `test_merge_queue_is_fifo_and_serializes`: enqueue two merges for
   different records; run; assert the queue positions, the merge order, and
   that the second merge saw the first merge's main revision (its
   `theirs_revision`/base is consistent).
5. `test_merge_stale_main_recomputes_or_aborts`: request a merge with an
   `expected_main_revision` that advances before `run`; assert the merge is
   recomputed against the new main, or aborted with `stale_main` according to
   the chosen policy, and never applies a stale base.
6. `test_merge_dependency_orders_references`: record A on branch 1
   `contradicts` record B on branch 2; merge 1 depends on merge 2; assert the
   queue merges B first and A's main revision has no dangling reference.
7. `test_agent_merge_cannot_accept`: an agent-run merge of a branch that sets
   `status=accepted` fails; a user-run merge succeeds; an agent merge cannot
   change an accepted record's status.
8. `test_merge_idempotent`: request the same merge twice; assert one merge
   row, one result revision, one event.
9. `test_branch_rebase_reduces_conflicts`: B forks at r1, main advances with
   a non-overlapping change, B rebases, then merges; assert the merge has no
   conflict and `merge_parents` records the rebase/merge.
10. `test_export_import_v2_branches`: export main only and all branches;
    import into empty stores; assert byte identity for the main-only round
    trip and branch round trip for the full export.

#### Tradeoffs and limits

- **Complexity is the price of isolation.** Every read path, the export
  format, the context filter and the cursor logic (D6/D7) must become
  branch-aware. A missed filter leaks unmerged knowledge into another agent's
  context, which is worse than a collision. The test suite must include a
  "no branch leak" test on every read API.
- **Review bottleneck.** The merge queue does not decide anything. In an
  unattended fleet, a reviewer has to resolve conflicts, or the queues grow.
  A delegated reviewer can merge non-accepted records, but D10 keeps
  acceptance with the user. This is a policy choice: isolation without review
  is just a slower way to lose work.
- **Cross-branch references.** `contradicts` and `superseded_by` are global
  record IDs; a branch can reference a record that only exists on another
  branch. The dependency graph is necessary; without it, a main merge can
  create a dangling reference, and D17's conflict pairs become wrong. The
  rule must be explicit: branch revisions may dangle; main revisions may not.
- **Branch lifecycle.** Abandoned branches accumulate; reaping and retention
  need a policy. A stale branch merged months later may conflict with
  everything; the queue should reject a merge whose base is older than a
  configured limit and require a rebase.
- **Storage and history.** Every branch keeps full revision snapshots, so the
  storage grows with the number of branches. P1's field-change log can be
  shared inside branches, but the revision table is still duplicated per
  branch.
- **Effort estimate [OPINION].** The revision-table replacement, branch-aware
  reads/writes, the merge algorithm, the queue and the tests are the largest
  of the three: roughly 2-3 focused weeks for one developer, plus a migration
  rehearsal on a copy of a real database and a review of every read path.
  This is why it is rank 2, not rank 1.

### Proposal 3 (rank 3): topic leases, fencing tokens and a write queue

**One-line idea [OPINION].** Treat a knowledge topic as a resource with one
active writer. Before an agent reads-modifies-writes a record (or a topic that
spans records), it acquires a time-bounded lease with a monotonic fencing
token; the final write checks the token inside the same `BEGIN IMMEDIATE`
transaction. If a lease expires while its holder is paused, the next writer
gets a higher fence and the paused writer's stale write is rejected. A writer
that finds the topic busy can enqueue its patch instead of spinning.

**Evidence basis.**

- [PR/DOC] Kleppmann's fencing-token argument: a lease is not enough, because
  a process can pause past expiry and then write; the storage must reject a
  write whose fencing token has gone backwards
  (`martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html`,
  2016-02-08). P3 implements exactly this check, locally.
- [DOC] SQLite serializes writers and supports a partial unique index; a
  single `INSERT` with a `WHERE released_at IS NULL` unique index is an
  atomic "exactly one winner" claim on one machine
  (`sqlite.org/lang_transaction.html`; `sqlite.org/wal.html`). No external
  lock service is needed.
- [V] Switchman documents a task lease with a 60 s heartbeat and file claims
  enforced by a partial unique index: "Two concurrent claim attempts resolve
  with exactly one winner" (`docs.switchman.dev/file-locking/`). This is a
  vendor design claim, not an independent result, but the mechanism is
  standard.
- [V] Projektor documents two independent tiers: issue leases (work-item
  ownership) and file claims (path-level ownership), with exact string
  matching and a partial unique index on active claims
  (`tajd.github.io/projektor/philosophy/coordination-model/`). It explicitly
  notes that exact matching means two agents can still collide if they name
  a path differently. P3 should canonicalize path topics.
- [PP] Claim Plane combines a single active writer lease with a monotonic
  fencing token and an OS lock in the Git common directory; its preliminary
  six-pair evaluation reports the static/serialized arm at 6/6 pair pass
  versus 2/6 for naive parallel, with the caveat that it is a debugging
  signal, not a publication-grade effect estimate (arXiv 2607.21909,
  2026-07). The fencing design is the useful part; the effect size is not
  established.
- [PP] AgentRoom gives agents a `room_claim(path)` that atomically assigns
  file ownership and rejects a second owner, with the explicit caveat that
  the protocol is advisory at the prompt layer and agents deviate when a
  teammate stalls (arXiv 2608.23740, 2026-08-24). P3 should be enforced at
  the API/DB layer, not only in the prompt.
- [PP] "Shared Memory Is Not Enough for LLM-Agent Teams" finds that correct
  shared records can exist without supporting timely coordinated action, and
  that some agents never read freely available records
  (figshare 10.6084/m9.figshare.34332540, 2026-10-10). A lease is only useful
  if the agent actually acquires it before acting; the CLI/API must make the
  lease part of the write, not a suggestion.

**Ranking rationale [OPINION].** P3 is the cheapest to build and the least
disruptive: it adds tables and an optional enforcement mode, leaves the
revision model unchanged, and can ship in `warn` mode to measure how often
agents contend. It is ranked third because it only serializes writers; it
does not merge content, does not preserve a partial-view loss, and can stall
or duplicate work. It is a guardrail around P1/P2, not a substitute.

#### Data model

```sql
-- v5 (additive; no existing table changes).
CREATE TABLE knowledge_leases (
    lease_id        INTEGER PRIMARY KEY AUTOINCREMENT,
    topic_key       TEXT NOT NULL,
    session_id      TEXT NOT NULL REFERENCES sessions(session_id),
    fence           INTEGER NOT NULL,
    acquired_at     TEXT NOT NULL,
    expires_at      TEXT NOT NULL,
    released_at     TEXT,
    release_reason  TEXT,                  -- 'released' | 'expired' | 'preempted'
    metadata_json   TEXT NOT NULL DEFAULT '{}'
);
CREATE UNIQUE INDEX knowledge_leases_active
    ON knowledge_leases(topic_key) WHERE released_at IS NULL;
CREATE INDEX knowledge_leases_session
    ON knowledge_leases(session_id, released_at);

CREATE TABLE knowledge_fences (
    topic_key   TEXT PRIMARY KEY,
    next_fence  INTEGER NOT NULL
);

CREATE TABLE knowledge_write_queue (
    queue_id        INTEGER PRIMARY KEY AUTOINCREMENT,
    topic_key       TEXT NOT NULL,
    session_id      TEXT NOT NULL,
    payload_json    TEXT NOT NULL,         -- a patch from P1, or a whole-record put
    enqueued_at     TEXT NOT NULL,
    state           TEXT NOT NULL,         -- 'queued' | 'applied' | 'rejected'
                                           -- | 'expired' | 'cancelled'
    result_revision INTEGER,
    error           TEXT,
    lease_id        INTEGER REFERENCES knowledge_leases(lease_id)
);
CREATE INDEX knowledge_write_queue_topic
    ON knowledge_write_queue(topic_key, state, queue_id);
```

`knowledge_fences` is a per-topic counter. A lease's `fence` is read and
incremented in the acquire transaction. Fences are scoped to a topic, not
global; a writer checks the fence for every topic it writes. A global fence
would be simpler but would reject unrelated writes after any acquisition;
per-topic is the right granularity.

#### Topic keys and canonicalization

- `record:<knowledge_id>` is the default. Every knowledge write uses it.
- `system:<system>` is an optional coarse topic; a write that changes a
  `system` field or creates a record with a system claims both
  `record:<id>` and `system:<system>`.
- `file:<path>` is an optional path topic; a write that names `files` claims
  `record:<id>` plus each `file:<normcase(path)>` if `--claim-files` is on.
  This prevents two different records from editing the same file
  concurrently, at the cost of over-serializing unrelated records.
- Canonicalization is a pure function, tested on both platforms: replace
  backslashes with `/`, `posixpath.normpath`, reject absolute paths and
  `..`, strip a trailing slash, and apply `os.path.normcase` only for
  lookup (keep the display path in the key's metadata). This is the same
  normalization rule `models._normalize_changed_path` uses
  (`models.py:99-113`) and the same lesson Projektor learned: exact matching
  without canonicalization lets two writers collide on `src/a.py` and
  `src/A.py`.
- A multi-topic acquisition sorts the keys and acquires them in one
  transaction; if any key is busy, release the ones acquired in this attempt
  and fail. Sorting prevents deadlock between two writers that need the same
  two topics in different orders.

#### Acquire, heartbeat, release, and write

Acquire (`knowledge lease acquire <topic> [--ttl SECONDS] [--wait]`):

1. `now = utc_now()` (D11; injectable clock for tests).
2. `BEGIN IMMEDIATE`.
3. `SELECT * FROM knowledge_leases WHERE topic_key=? AND released_at IS NULL`.
4. If a row exists and `expires_at > now`: return a conflict with the
   holder's session ID and expiry. If `--wait`, enqueue a write-queue entry
   and return its queue ID instead of a lease.
5. If a row exists and `expires_at <= now`: `UPDATE ... SET
   released_at=now, release_reason='expired'`; continue.
6. Read `current = SELECT next_fence FROM knowledge_fences WHERE
   topic_key=?` (or `0` if absent). `fence = current + 1`. Write it back
   with `INSERT INTO knowledge_fences(topic_key, next_fence) VALUES (?, ?)
   ON CONFLICT(topic_key) DO UPDATE SET next_fence = excluded.next_fence`
   (SQLite 3.24+; Python 3.11 bundles a newer SQLite on Windows and current
   POSIX builds, but avoid `RETURNING` for portability). Because this is
   inside `BEGIN IMMEDIATE`, the read and write cannot interleave with
   another writer. `fence` is the monotonic token.
7. Insert the lease with `expires_at = now + ttl`. Commit; return
   `(lease_id, fence, expires_at)`.

Heartbeat (`knowledge lease heartbeat <lease-id> --fence N`):
`BEGIN IMMEDIATE`; check the row is active, the fence matches and the session
matches; update `expires_at = now + ttl`; commit. A heartbeat after expiry
returns `LeaseExpiredError`; the agent must re-acquire and re-read. Do not
hold the DB lock during the agent's thinking; the lease is a row, not a lock.

Release (`knowledge lease release <lease-id> --fence N`): same check; set
`released_at=now`, `release_reason='released'`; commit. Release is idempotent
for the same fence; a lower fence is rejected.

Write with a lease: `knowledge patch ... --lease <lease-id> --fence N`:
inside the same `BEGIN IMMEDIATE` as the patch, `SELECT` the lease row and
require `lease_id`, `fence` and `session_id` match, `released_at IS NULL`,
and `expires_at > now`. Then run the P1 patch or the current whole-record
write, insert the revision/event, and release the lease in the same
transaction. If a lease expired and another writer acquired a higher fence,
the row no longer matches and the write is rejected with
`StaleLeaseError`; no revision is written. This is the fencing guarantee.

Enforcement modes:

- `knowledge.leases=off` (default): the CLI does not require a lease; a
  write without one logs `lease_missing` in the event details only if
  `warn`; no behavior change.
- `warn`: a write without a lease is allowed but emits a `knowledge_updated`
  detail `{"lease": "missing"}` and a hook log line. This measures contention
  without breaking existing agents.
- `enforce`: a write to a topic with an active lease held by another session
  fails with `LeaseHeldError`; a write without a lease fails with
  `LeaseRequiredError`. The delegated task card and the guide must instruct
  agents to acquire first. `enforce` is opt-in per project because D8 is a
  convention, not a security boundary; a process with direct DB access can
  bypass it, and the system does not claim otherwise.

#### Write queue

When a topic is busy, `knowledge patch --queue` (or `--wait`) inserts a
`knowledge_write_queue` row with the patch payload and returns a queue ID.
`knowledge queue run [--max N]` processes queued entries in `queue_id` order:

1. For each entry, try to acquire the topic's lease for a short, internal
   lease (the queue worker is the writer). If busy, stop or skip; do not
   busy-wait. A later `queue run` retries.
2. Re-read the current revision and apply the queued patch with
   `expected_revision` from the entry. If the revision advanced and the patch
   is a P1 patch, the three-way merge may still apply; if it conflicts,
   record the conflict (P1) or set `state='rejected'` with the error. Never
   apply a whole-record payload that is stale; require a patch for queued
   writes.
3. On success, `state='applied'`, `result_revision`; release the internal
   lease; continue. On failure, `state='rejected'` or `expired`; the caller
   can inspect and resubmit.

The queue is deliberately pull-based: no background daemon, no network, no
thread. A coordinator session or the user runs `knowledge queue run`; the
hub could show the queue read-only. This keeps the local-first and
no-network constraints.

#### Worked contention example

Sessions A and B both want to update `arch.decoder`.

- A acquires `record:arch.decoder`, fence 41, ttl 600 s. B tries to acquire,
  sees A's lease, and either waits or enqueues a patch with queue ID 7.
- A reads the record, patches `statement`, writes with
  `--lease 123 --fence 41`. The write transaction checks the lease and
  commits r8. The lease is released in the same transaction.
- A process pause scenario: A acquires fence 41, pauses for 20 minutes, and
  its lease expires. B acquires fence 42 and writes r8. A resumes and tries
  to write with fence 41. The lease row for fence 41 is released/expired and
  the active row has fence 42; the write is rejected with `StaleLeaseError`.
  A re-reads r8 and re-patches; no lost update.
- B's queued patch runs after A's release: the queue worker re-reads r8, and
  B's patch either applies to a different field (P1 merge) or creates a
  conflict if it targets the same field. The queue does not silently
  overwrite.

#### Migration from existing records

P3 is additive; no knowledge row changes.

1. Create `knowledge_leases`, `knowledge_fences` and
   `knowledge_write_queue` in schema v5.
2. Do not backfill leases. A record that no one is writing has no lease.
3. Set `knowledge.leases=warn` for one release; collect `lease_missing`
   events and hook logs. Then set `enforce` for the projects that want it.
4. The topic key is derived on demand; no `knowledge_topics` table is needed
   if `record:<id>` is the only enforced topic. If `system`/`file` topics are
   enabled, a `knowledge_topics` table with the canonical key and a display
   path is useful for the hub; it can be lazily created on first claim.
5. Export/import: leases are runtime state, not knowledge; do not export
   them. Queue entries are runtime state; do not export. A restored database
   starts with no leases, which is correct.

#### Deterministic tests

1. `test_lease_is_exclusive`: insert an active lease by session A; session B
   acquire returns `LeaseHeldError` with A's ID and expiry; release A; B
   acquires with a higher fence. No threads needed: the unique partial index
   is the invariant, and the test asserts the second insert raises
   `sqlite3.IntegrityError` if the guard is bypassed.
2. `test_expired_lease_is_reclaimed_with_higher_fence`: use an injected
   clock at T; acquire fence 1 with TTL 60; advance the clock to T+61;
   acquire fence 2; assert the first write with fence 1 raises
   `StaleLeaseError` and writes no revision.
3. `test_write_without_lease_in_enforce_mode`: `enforce` + no lease ->
   `LeaseRequiredError`; no revision/event.
4. `test_write_with_lease_is_atomic`: a patch that fails validation does not
   consume/release the lease in a way that loses it; the lease remains
   acquirable/held as specified, and no revision is written.
5. `test_queue_applies_in_fifo_order`: enqueue two patches for one topic;
   run the queue twice; assert the order, the final revision contains both
   non-conflicting changes, and no whole-record stale overwrite occurred.
6. `test_queue_stale_whole_record_is_rejected`: enqueue a whole-record put
   based on r1 while the topic advanced to r2; `queue run` rejects it; no
   r3.
7. `test_multi_topic_acquire_is_sorted`: two sessions request
   `["file:b.py", "file:a.py"]` and `["file:a.py", "file:b.py"]`; assert one
   wins both and the other gets neither (no partial acquisition), and no
   deadlock under SQLite's single writer.
8. `test_windows_path_topics_are_canonical`: `src/a.py`, `src\\a.py`,
   `src/A.py` on Windows map to one `file:` topic; on POSIX the case
   variants remain distinct (assert with `os.path.normcase`).
9. `test_leases_are_not_exported`: export a store with an active lease;
   assert the JSON has no leases; import into an empty store; assert no
   leases exist.

#### Tradeoffs and limits

- **It serializes, it does not merge.** Two agents that need the same topic
  take turns; the second still has to re-read and may still conflict
  semantically. P3 buys order, not correctness.
- **Advisory by construction.** D8 says authorship is a convention, not a
  security boundary. A process that opens the SQLite file directly can ignore
  leases. The hook layer can deny writes from a session without a lease, but
  a shell command is not tracked (D22). Do not sell this as a security
  boundary.
- **Lease expiry is a tradeoff.** A short TTL frees a crashed agent quickly
  but expires during a long reasoning step; a long TTL does the opposite.
  Heartbeats need a hook/CLI cadence. A 10-15 minute TTL with a heartbeat
  every 60-120 seconds is a reasonable starting point; make it configurable
  and log every expiry.
- **Topic granularity is hard.** `record:<id>` is precise but does not stop
  two records about the same topic; `file:` is coarse and over-serializes;
  `system:` is in between. Start with `record:` only, measure, then add
  `file:` with `--claim-files` opt-in.
- **Queue starvation and fairness.** FIFO is simple but a long-running writer
  blocks the queue. The queue worker should apply a bounded number of items
  per run and leave the rest; no fairness guarantee is promised.
- **Growth.** Expired leases and applied queue rows accumulate; a retention
  job can delete rows older than N days. The conflict/queue tables are runtime
  state, so deleting old rows is safe.
- **Effort estimate [OPINION].** The tables, canonicalization, acquire/
  heartbeat/release/write-check, queue and tests: roughly 3-5 focused days,
  plus the policy decision about `enforce`. It is the smallest of the three
  and the easiest to ship behind a config flag.

---

## How the three compose, and the recommended sequence

**[OPINION]** The proposals are layers, not alternatives:

- **P3 is the lock.** It protects a read-modify-write window and gives the
  writer a fence. It can wrap either P1's `patch_knowledge` or P2's branch
  merge. Its tables are additive and can ship in `warn` mode immediately.
- **P1 is the merge unit.** It turns the write into fields, computes the
  three-way merge against the writer's base, and keeps rejected alternatives
  in `knowledge_conflicts`. P3 can use P1's patch payload for queued writes;
  P2 can use P1's conflict table for merge cells.
- **P2 is the isolation layer.** It gives each agent a branch and makes
  integration a reviewed queue. P2's `knowledge_merge_conflicts` can be the
  same table as P1's `knowledge_conflicts` with a nullable `merge_id`, or a
  separate table; the resolution command can be shared.
- **What not to do.** Do not build P2 first. It changes the primary key of
  the core table and every read path before the field-level conflict model
  exists; the review queue would be resolving whole-record conflicts that P1
  could have prevented. Do not ship P3 in `enforce` mode before the guide
  and the delegated prompts tell agents to acquire; an enforcing lease
  without instruction turns a collision into a blocking error.

Recommended sequence:

1. **Schema v5a (P3, `warn`)**: leases/fences/queue tables, canonical topic
   keys, a `lease_missing` warning. No enforcement. Measure.
2. **Schema v5b (P1)**: field changes, base revisions, conflict table,
   `knowledge patch`, `knowledge resolve`, backfill verification. Switch the
   delegated prompt and the guide to `patch`.
3. **Schema v5c (P3, `enforce` for selected projects)**: require leases for
   the most contended records; keep the queue.
4. **Schema v6 (P2, optional)**: branch-per-agent + merge queue, reusing the
   P1 conflict model. Enable only when review volume justifies it.

This sequence lets the project test each layer with the same truth table:
a base record, two writers, a disjoint case and an overlapping case, applied
in both orders, with a normalized result and a conflict row when expected.

---

## The single most surprising finding

**More parallel readers can make contradiction detection worse.** [PP]

The finding comes from "Multi-Agent Memory Inconsistency: Where Factual
Conflicts Disappear in LLM Agents" (arXiv 2611.22245v2, submitted
2026-11-18; UC San Diego and Intel affiliations). It introduces a benchmark
and an evidence-flow profiler for controlled factual conflicts in Harvey LAB
document-review tasks. Pooled across three models with comparable generation
spending, **requiring delegation increased retrieval of both conflicting
claims from 50.2% to 68.7% relative to single-agent execution, but final
conflict detection fell from 16.2% to 13.2%.** Workers reported both claims
for only **35.2%** of the retrieved pairs. In matched cases, detection was
**34.2% when one worker read both claims** and **10.0% when the two claims
were split across workers**. The paper's conclusion is that worker-to-lead
handoffs are the central target for improving conflict detection
([PP], arXiv 2611.22245v2, 2026-11-18).

**Why this is surprising [OPINION].** The intuitive scaling story is "more
agents reading in parallel = more coverage, therefore more conflicts found".
Here the fleet retrieved *more* conflicting claims and detected *fewer*
conflicts in the final answer. The collision was not a retrieval failure; it
was a **handoff** failure. Each worker saw one side of a contradiction in
isolation, summarized it, and the lead never received both sides in one
context. The conflict existed in the fleet but not in the context that made
the decision. This is exactly the failure mode AgentSync's current design is
exposed to: the context is a 9,000-character snapshot
(`context.py:30-38`), mid-session updates are event summaries
(`hooks.py:405-464`), and a delegated reviewer's report is a claim, not proof
(D25). Adding more records or more agents does not guarantee that both sides
of a contradiction arrive together.

**Caveats [PP].** The benchmark uses 11 Harvey LAB tasks with *planted
numerical conflicts*, two runs per model and three models; the 146
conflict observations per model are not a broad code-task sample. The result
is a preprint, not peer-reviewed at the time of writing. The "conflict
detection" metric is the paper's judge-based `Judge Pass`, not a production
outcome. The direction is consistent with the other multi-agent memory
results below, but the exact percentages should be treated as provisional.

**What it changes in the design [OPINION].** It makes the *merge/review step*
the important part, not the storage. P1 must present the base, ours and
theirs together in one `knowledge get` view and must not let a writer resolve
a conflict by silently dropping a field. P2 must make the reviewer see the
branch's evidence and the mainline evidence in the same merge packet. P3
only prevents write races; it does nothing for this handoff failure. It also
suggests a concrete product feature: a **conflict packet** for a delegated
reviewer that contains both claims, their provenance, and the affected
files, rather than two separate records.

**Supporting evidence, not the headline.** The same pattern appears in
adjacent studies: COLLABMEM finds that shared archives help but reliable
collaborative memory needs explicit visibility, provenance, authority and
retention; full sharing leaks protected content on 40.0% of access probes
([PR] EMNLP 2026). "Shared Memory Is Not Enough for LLM-Agent Teams" finds
that correct shared records can survive replacement without supporting
timely coordinated action, and some agents never read freely available
records ([PP] figshare, 2026-10-10). MAST's inter-agent misalignment
category includes "withholding crucial information" at 0.85% and "ignoring
other agents' input" at 1.9% of 1,642 annotated traces ([PR] NeurIPS 2025).
These are different tasks and metrics, but they point the same way: the
handoff, not the store, is where collisions disappear.

---

## Limits of this angle, and what I did not cover

**Limits of the angle [OPINION].**

- **Convergence is not truth.** A CRDT or a field merge can prove that all
  replicas agree on a set of values; it cannot prove that the values are
  correct. AgentRoom's authors [PP] put it precisely: strong eventual
  consistency "eliminates data loss under concurrent edits, but it is a
  property of how bytes merge, not of semantic compatibility" (arXiv
  2608.23740, 2026-08-24). m-ld [PR] makes the same point for RDF: the CRDT
  "does not guarantee correctness of the graph content according to any
  applicable extended semantics" (CEUR-WS Vol-2941, accessed 2026-12-09). P1
  and P2 preserve alternatives; they do not decide which alternative is true.
- **Natural-language semantic merge is out of scope.** The project forbids
  outbound LLM calls inside AgentSync. Even with an LLM, code merge
  resolution is not solved: MergeBERT [PR] reports 64-69% top-1 precision on
  code conflicts (ESEC/FSE 2022), and semantic-conflict detectors have modest
  recall (SAM [PR] detected 9 of 29 conflicts, 31%, in one study, JSS 2024).
  The proposals deliberately stop at deterministic field-level merge and a
  human/delegated review, rather than promising automatic consensus.
- **A single shared database is not a CRDT deployment.** D2 shares one
  SQLite database across worktrees. There is no network partition, no
  replica divergence and no need for a sync protocol. The useful parts of
  local-first here are the *data model* (append-only facts, multi-value
  registers, explicit conflict) and the *review culture*, not Automerge's
  sync protocol. A full CRDT would add merge metadata and garbage collection
  for a problem the single database does not have. That is why P1 is a
  field-level merge log, not an Automerge port.
- **Branch-per-agent can be worse than collision.** If branches are not
  rebased or reviewed, they become stale forks; a branch merged months later
  conflicts with everything and the review cost is higher than the original
  collision. P2's queue and rebase are essential, not optional.
- **Leases can stall the fleet.** A long-running agent holding a topic
  blocks everyone else; a short TTL expires during reasoning; a paused
  process can resume after expiry. Fencing catches the stale write, but the
  work is lost and must be redone. P3 should be opt-in and measured, not
  enforced globally on day one.
- **The empirical base is young.** The 2026 agent-PR and multi-agent memory
  papers are recent, often preprints, and observational or synthetic. The
  merge-conflict studies on human projects are stronger (thousands of
  projects, tens of thousands of merges), but they measure human workflows.
  The effect sizes in this handoff are directional evidence, not a
  prediction for this repository.
- **No AgentSync measurement.** I did not run a concurrent-writer benchmark
  against AgentSync, and the repository has no such benchmark. The code
  analysis is static; the proposals' tests are designs, not results. A
  follow-up should build the two-writer truth table in a temporary database
  and measure it before committing to a schema.

**What I did not cover [OPINION].**

- Context selection and ranking (SEARCH-004) except where the snapshot budget
  interacts with conflicts. A proper fix for failure 8 needs a read-receipt
  and selection design of its own.
- Delegation lifecycle, review packets and completion evidence (SEARCH-003,
  D25); P2's review queue would need to integrate with the existing
  `finding_reported` / review packet flow.
- Evaluation and reliability (SEARCH-005): how to measure "lost knowledge"
  and "conflict resolution time" is a separate research question. A useful
  metric set would be: stale-write rate, field-loss rate, conflict age,
  resolve time, and the fraction of merges that required rework.
- The hub UI, the MCP surface and the CLI completion. The proposals name
  commands and JSON shapes, but not the full UX.
- Security: leases and branches are conventions among cooperating local
  agents (D8), not a security boundary. A hostile process with database
  access can bypass all of it.
- Schema migration execution details for a real large database (backup,
  `VACUUM INTO`, locked-file behavior on Windows). The migration sketches
  are implementable but need a rehearsal.

---

## Sources

All URLs were retrieved during this research on 2026-12-09 unless a different
access date is shown. Publication dates are from the publisher, repository or
page metadata; "living" means the page has no fixed publication date and the
access date is the date used. The label after each entry is the source type
used in the body.

### Local-first, CRDTs, event sourcing and immutable facts

1. **[PR]** Kleppmann, Wiggins, van Hardenberg, McGranaghan, "Local-first
   software: you own your data, in spite of the cloud", Onward! 2019, pages
   154-178, DOI 10.1145/3359591.3359737, published 2019-10-23. Essay:
   https://www.inkandswitch.com/essay/local-first/ (April 2019). The essay
   argues for local-first ideals, presents CRDTs as a foundation, and says
   "Conflicts are not as significant a problem as we feared" for the human
   collaboration prototypes; that conclusion is about people who avoid
   editing the same section, not independent agents.
2. **[DOC]** Automerge, "Conflicts",
   https://automerge.org/docs/reference/documents/conflicts/ (living;
   accessed 2026-12-09). Concurrent writes to the same property: one winner
   is chosen deterministically, but the other values are "not lost" and are
   available via `getConflicts`; the default is a combination of LWW and a
   multi-value register.
3. **[DOC]** Automerge API, `getConflicts`, v3.5.0,
   https://automerge.org/automerge/api-docs/js/functions/getConflicts.html
   (living; accessed 2026-12-09). The conflicts object maps operation IDs to
   conflicting values.
4. **[DOC]** Automerge, "Merge Rules",
   https://automerge.org/docs/reference/under-the-hood/merge-rules/ (living;
   accessed 2026-12-09). Map/list merge rules, including the arbitrary but
   deterministic choice when both sides set the same key.
5. **[PR]** Shapiro, Preguiça, Baquero, Zawirski, "Conflict-free Replicated
   Data Types", INRIA Research Report RR-7687, version 1 submitted
   2011-07-19, version 2 revised 2011-08-27,
   https://inria.hal.science/inria-00609399v2. Defines strong eventual
   consistency and the state-/operation-based CRDT conditions.
6. **[PR]** Kleppmann, Beresford, "A Conflict-Free Replicated JSON Datatype",
   IEEE TPDS, published 2016-08-13 (DOI 10.1109/TPDS.2017.2697382; arXiv
   1608.03960). A JSON CRDT that preserves concurrent changes and converges.
7. **[PR]** Kleppmann, Mulligan, Gomes, Beresford, "A Highly-Available Move
   Operation for Replicated Trees", IEEE TPDS, published 2021-10-10, DOI
   10.1109/TPDS.2021.3118603. Concurrent moves are resolved by timestamp
   order, and moves that would create cycles are ignored; a concrete
   example of deterministic conflict rules for a structured document.
8. **[PR]** Fowler, "Event Sourcing", 2005-12-12,
   https://martinfowler.com/eaaDev/EventSourcing.html. The canonical
   definition: all changes are stored as a sequence of events; state is
   derivable by replay; external updates/queries complicate replay.
9. **[DOC]** Datomic, "Transaction Model",
   https://docs.datomic.com/transactions/model.html (living; accessed
   2026-12-09). A database value is the set of all datoms ever added; a
   transaction is a set of facts accrued by `d/transact`; `d/with` validates
   a speculative transaction against the whole value.
10. **[DOC]** Datomic, "Rationale",
    https://www.datomic.com/rationale.html (living; accessed 2026-12-09).
    Immutable database values, accretion rather than replacement, and the
    separation of perception from transaction processing.
11. **[DOC]** Datomic, "Overview",
    https://docs.datomic.com/datomic-overview.html (living; accessed
    2026-12-09). Datoms are atomic and immutable; transactions are totally
    serialized, so there is no per-database write scaling.
12. **[PR]** Hickey, "The Datomic Information Model", InfoQ, 2013-02-01,
    https://www.infoq.com/articles/Datomic-Information-Model/. Facts are
    things that happened; a "change" appends a new fact and retracts the old
    one as of a time.
13. **[PR]** Shapiro, "Belief Revision and Truth Maintenance Systems: An
    Overview and a Proposal", CSE Technical Report 98-10, 1998-12-31,
    https://cse.buffalo.edu/faculty/shapiro/Papers/br-overview.pdf. Belief
    revision detects contradictions, identifies possible culprits, and
    retracts the least entrenched; the AGM constraints are minimal loss and
    epistemic entrenchment.
14. **[PR]** Hansson, "Logic of Belief Revision", Stanford Encyclopedia of
    Philosophy, first published 2006-04-21, substantive revision 2026-07-29,
    https://plato.stanford.edu/entries/logic-belief-revision/. The AGM
    operations (expansion, contraction, revision) and the recovery/
    entrenchment debate; useful for a principled conflict policy.
15. **[PR]** Ibáñez, Skaf-Molli, Molli, Corby, "Synchronizing semantic stores
    with commutative replicated data types", WWW 2012 companion, published
    2012-04-16, DOI 10.1145/2187980.2188246. SU-Set, a CRDT for RDF graphs
    supporting SPARQL Update; convergence, causality and intention
    properties.
16. **[PR]** m-ld, "Realtime Information Sharing with RDF", CEUR-WS Vol-2941,
    paper 1, https://ceur-ws.org/Vol-2941/paper1.pdf (accessed 2026-12-09).
    An RDF graph as a shared data type; the CRDT guarantees convergence but
    not correctness according to extended semantics.

### Merging: three-way, structured, semantic, branch review and queues

17. **[DOC]** Dolt, "Conflicts",
    https://www.dolthub.com/docs/concepts/dolt/git/conflicts/ (living;
    accessed 2026-12-09). Cell-level data conflicts, schema conflicts,
    `dolt_conflicts_*` tables with base/ours/theirs values, and explicit
    resolution before commit.
18. **[DOC]** Dolt, "Merges",
    https://www.dolthub.com/docs/sql-reference/version-control/merges/
    (living; accessed 2026-12-09). `DOLT_MERGE`, conflict/constraint errors,
    merge state, and resolution via SQL.
19. **[DOC]** Dolt, "Merge" concept,
    https://www.dolthub.com/docs/concepts/dolt/git/merge/ (living; accessed
    2026-12-09). Git-style merges on tables; a commit with two parents;
    fast-forward merges.
20. **[DOC]** Dolt, "Git-Like Version Control",
    https://www.dolthub.com/docs/concepts/dolt/git/ (living; accessed
    2026-12-09). Commits, branches and merges on tables instead of files.
21. **[DOC]** Git, "git-notes Documentation",
    https://git-scm.com/docs/git-notes.html (living; accessed 2026-12-09).
    Notes refs, `git notes merge`, and the `manual`/`ours`/`theirs`/`union`/
    `cat_sort_uniq` strategies; every notes change creates a commit at the
    ref.
22. **[DOC]** Git, "git-rerere Documentation", https://git-scm.com/docs/git-rerere
    (living; accessed 2026-12-09). Reuse of recorded conflict resolutions;
    a three-way merge between the earlier conflict, the earlier resolution
    and the current conflict.
23. **[DOC]** Git, "git-worktree Documentation",
    https://git-scm.com/docs/git-worktree (living; accessed 2026-12-09).
    Multiple working trees attached to one repository, sharing refs but with
    per-worktree HEAD/index; the physical model behind branch-per-agent.
24. **[DOC]** GitHub, "Managing a merge queue",
    https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue
    (living; accessed 2026-12-09). FIFO merge queue, temporary
    `merge_group` branches with the latest base and the PRs ahead, removal
    on failure, and the "jump to top" rebuild caveat.
25. **[DOC]** GitHub Blog, "GitHub merge queue is generally available",
    2023-07-12,
    https://blog.github.com/news-insights/product-news/github-merge-queue-is-generally-available/.
    The queue builds the latest base + queued PRs + your PR before merging.
26. **[PR]** Brindescu, Ahmed, Jensen, Sarma, "An empirical investigation
    into merge conflicts and their effect on software quality", Empirical
    Software Engineering, 2020 (Springer; PDF accessed 2026-12-09),
    https://web.engr.oregonstate.edu/~sarmaa/wp-content/uploads/2020/08/Brindescu2020_Article_AnEmpiricalInvestigationIntoMe.pdf.
    143 open-source projects; 19.32% of merges conflicted; code associated
    with a conflict was twice as likely to have a bug, and 26x more likely
    when manual intervention was required.
27. **[PR]** Ghiotto, Murta, de Oliveira Barros, van der Hoek, "On the Nature
    of Merge Conflicts: A Study of 2,731 Open Source Java Projects Hosted by
    GitHub", IEEE TSE, published 2018-09-19, DOI 10.1109/TSE.2018.2871083.
    2,731 projects, 25,328 failed merges, 175,805 conflicting chunks;
    resolution strategies and recommendations for merge tools.
28. **[PR]** Kasi, Sarma, "Cassandra: Proactive Conflict Minimization through
    Optimized Task Scheduling", ICSE 2013,
    https://epiclab.github.io/publications/icse13-kasi.pdf. Four projects;
    merge conflicts ranged from 4.2% to 19.3%; resolution time measured in
    days; project structure and team policy matter.
29. **[PR]** Vale, Hunsen, Figueiredo, Apel, "Challenges of Resolving Merge
    Conflicts: A Mining and Survey Study", IEEE TSE, published 2021-01-01,
    DOI 10.1109/TSE.2021.3130098. 66 projects, ~81k merge scenarios, 140
    surveyed developers; small commits resolve faster; dependencies between
    conflicting and non-conflicting code drive resolution time.
30. **[PR]** Shen, Zhang, Zhao, Liang, Jin, Wang, "IntelliMerge: a
    refactoring-aware software merging technique", OOPSLA 2019, published
    2019-10-10, DOI 10.1145/3360596. 1,070 merge scenarios from 10 Java
    projects; conflict blocks reduced 58.90% vs GitMerge and 11.84% vs
    jFSTMerge, with 88.48% auto-merge precision and 90.22% recall.
31. **[PR]** Svyatkovskiy et al., "Program Merge Conflict Resolution via
    Neural Transformers" (MergeBERT), ESEC/FSE 2022, DOI
    10.1145/3540250.3549163 (preprint 2021-08-31). 64-69% top-1 precision
    for merge resolution synthesis, nearly 2x prior structured/neural tools;
    the remaining errors are the reason not to promise automatic semantic
    merge.
32. **[PR]** "The Impact of Structure on Software Merging", Saarland
    technical report CBS+19,
    https://www.se.cs.uni-saarland.de/publications/docs/CBS%2B19.pdf
    (accessed 2026-12-09). More than 40,000 merge scenarios from 500+
    projects; semi-structured and structured merge differ in 24% of
    conflicting scenarios; structured merge has more false negatives.
33. **[PR]** "Leveraging Structure in Software Merge", Saarland technical
    report SHC+22,
    https://www.se.cs.uni-saarland.de/publications/docs/SHC%2B22.pdf
    (accessed 2026-12-09). 7,727 merge commits from 10 projects; combined
    strategies resolve as many conflicts as structured merge at lower
    runtime; structured merge causes a small increase in test failures.
34. **[PR]** Barbosa et al., "A Quantitative Characterization of Semantic
    Conflicts in Open-Source Java Projects", SCAM 2026, published 2026-09-01,
    DOI 10.1109/SCAM71261.2026.00030. 907 Java merge scenarios; textual merge
    succeeds while behavior changes; structural topologies of semantic
    conflicts.
35. **[PR]** Da Silva et al., "Detecting semantic conflicts with unit tests",
    Journal of Systems and Software, published 2024-04-24, DOI
    10.1016/j.jss.2024.112070. SAM detected 9 of 29 semantic conflicts (31%)
    with 3 false positives; semantic detection is feasible but incomplete.
36. **[PR]** De Jesus et al., "Lightweight Semantic Conflict Detection with
    Static Analysis", ICSE 2024 poster, published 2024-04-14, DOI
    10.1145/3639478.3643118. F1 0.50, accuracy 0.60 on 99 experimental units;
    textual merge cannot see semantic interference.

### Concurrency, optimistic concurrency, leases and fencing

37. **[DOC]** SQLite, "Write-Ahead Logging",
    https://www.sqlite.org/wal.html (last updated 2026-08-25; accessed
    2026-12-09). WAL gives readers and one writer concurrency; "there can
    only be one writer at a time".
38. **[DOC]** SQLite, "Isolation In SQLite",
    https://sqlite.org/isolation.html (living; accessed 2026-12-09).
    Serializable isolation by serializing writes; only one write transaction
    at a time; snapshot isolation for readers in WAL mode.
39. **[DOC]** SQLite, "Transaction",
    https://sqlite.org/lang_transaction.html (living; accessed 2026-12-09).
    Multiple read transactions, one write transaction; `BEGIN IMMEDIATE`
    acquires the write lock at the start.
40. **[DOC]** KurrentDB/EventStoreDB, "Appending events" and "Expected
    version header",
    https://docs.kurrent.io/clients/tcp/dotnet/21.2/appending.md and
    https://docs.kurrent.io/server/v24.10/http-api/introduction.md (living;
    accessed 2026-12-09). Optimistic concurrency on a stream version:
    `ExpectedVersion.Any/NoStream/EmptyStream/StreamExists` or an integer;
    a mismatch raises `WrongExpectedVersionException`/HTTP 400; idempotence
    is keyed by the event ID.
41. **[PR]** Kleppmann, "How to do distributed locking", 2016-02-08,
    https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html.
    A lease alone is unsafe because a paused process can write after expiry;
    a monotonically increasing fencing token must be checked by the storage,
    which rejects writes whose token has gone backwards.
42. **[V]** Switchman, "How File Locking Works",
    https://docs.switchman.dev/file-locking/ (living; accessed 2026-12-09).
    Tasks, leases with a 60 s heartbeat, file claims enforced by a partial
    unique index; a blocked claim is rejected. Vendor claim.
43. **[V]** Projektor, "Coordination model",
    https://tajd.github.io/projektor/philosophy/coordination-model/ (living;
    accessed 2026-12-09). Issue leases and file claims as independent tiers;
    partial unique indexes; exact path matching and its collision caveat.
44. **[PP]** Claim Plane, "Enforceable Change Intents and Dynamic Scope for
    Parallel Coding Agents", arXiv 2607.21909, 2026-07 (preprint). Single
    active writer lease, OS lock, monotonic fencing token; preliminary
    six-pair CooperBench check: static 6/6, dynamic 3/6, parallel 2/6,
    always-serial 4/6; explicitly not a publication-grade effect estimate.
45. **[PP]** AgentRoom, "Concurrent Multi-Agent Coding in a CRDT-Backed Shared
    Workspace", arXiv 2608.23740, 2026-08-24 (preprint). CRDT-backed shared
    workspace, `room_claim` atomic file ownership, advisory at the prompt
    layer; SEC eliminates data loss but not semantic incompatibility.
46. **[PP]** Thakkar, "Claim-before-spawn: preventing write collisions in
    parallel AI coding agents", Zenodo DOI 10.5281/zenodo.22670723,
    2026-09-09. Declare paths before spawning; a coordinator refuses
    overlapping claims before work starts.
47. **[V]** raidlock, `PROTOCOL.md`,
    https://github.com/agi1clj/raidlock/blob/main/PROTOCOL.md (living;
    accessed 2026-12-09). Lease TTL, renewal with a matching fence,
    take-over increments the fence, and a git pre-commit/pre-push guard.
    Community protocol, not an independent study.

### Multi-agent memory failures, agent PRs and conflict evidence

48. **[PR]** Cemri et al., "Why Do Multi-Agent LLM Systems Fail?", NeurIPS
    2025 Datasets and Benchmarks; arXiv 2503.13657, submitted 2025-03-17.
    1,600+ annotated traces across 7 frameworks; MAST built from 150 traces
    with 14 failure modes in 3 categories; inter-annotator agreement
    kappa = 0.88; "withholding crucial information" FM-2.4 at 0.85% and
    "ignoring other agents' input" FM-2.5 at 1.9% of 1,642 traces.
49. **[PP]** "Multi-Agent Memory Inconsistency: Where Factual Conflicts
    Disappear in LLM Agents", arXiv 2611.22245v2, 2026-11-18 (preprint; UC San
    Diego and Intel affiliations). 11 Harvey LAB tasks with planted
    numerical conflicts, 3 models, 2 runs; delegation raised retrieval of
    both claims from 50.2% to 68.7% but lowered detection from 16.2% to
    13.2%; workers reported both claims for 35.2% of retrieved pairs;
    split-evidence detection 10.0% vs 34.2% when one worker saw both; 438
    Required observations.
50. **[PR]** "COLLABMEM: A Diagnostic Benchmark for Collaborative Memory
    Operations in Multi-Agent LLM Systems", EMNLP 2026,
    https://aclanthology.org/2026.emnlp-main.1194.pdf (accessed 2026-12-09).
    58 hand-authored scenarios (1,118 core probes), a 174-scenario scaled
    split (3,359 probes), six transactive-memory competencies; shared
    archives help but reliable collaborative memory needs explicit
    visibility, provenance, authority and retention; full sharing leaked
    protected content on 40.0% of access probes.
51. **[PR]** "Not All Memories Are Equal: Hierarchical Collaborative Memory
    for Validity-Aware Retrieval in LLM Agents" (HiCoMER), EMNLP 2026,
    https://aclanthology.org/2026.emnlp-main.2551.pdf (accessed 2026-12-09).
    Team and individual memories; validity-aware retrieval reduces outdated
    retrieval and preserves the current consensus.
52. **[PP]** "STALE: Can LLM Agents Know When Their Memories Are No Longer
    Valid?", arXiv 2605.06527v1, 2026-05-07. Three-dimensional probing:
    state resolution, premise resistance, implicit policy adaptation.
53. **[PP]** Cazenille, "Shared Memory Is Not Enough for LLM-Agent Teams",
    figshare DOI 10.6084/m9.figshare.34332540, 2026-10-10 (preprint).
    Simulated teams; correct shared records can survive replacement without
    supporting timely coordinated action; some agents never read freely
    available records; information timing and route commitment matter.
54. **[V]** "Governed Shared Memory for Multi-Agent LLM Systems" (MemClaw),
    arXiv 2606.24535, 2026-06-23. Vendor-affiliated (Caura.ai) single
    production-service measurement; identifies unauthorized leakage, stale
    propagation, contradiction persistence and provenance collapse; 50/50
    depth-four provenance chains reconstructed; contradiction detection
    98/200 overall and 90/90 conditional on both writes admitted; the
    negative results are the useful part.
55. **[PR]** Campos Junior, Murta, "How AI Coding Agents Resolve Merge
    Conflicts: An Empirical Study", SBES 2026, published 2026-09-08, DOI
    10.5753/sbes.2026.26129. 14,960 conflicting internal merge commits from
    12,299 AI-authored PRs; humans authored 14,386 (96.1%) of conflicting
    merge commits; agent self-resolution rates differ by nearly 60x across
    vendors and are often concentrated in a single repository.
56. **[PR]** Ehsani et al., "Where Do AI Coding Agents Fail? An Empirical
    Study of Failed Agentic Pull Requests in GitHub", published 2026-01-21,
    DOI 10.1145/3793302.3793579. 33k agent-authored PRs by five agents;
    71.48% merged overall; merge rates from 43.04% (Copilot) to 82.59%
    (Codex); not-merged PRs tend to be larger and touch more files; rejection
    taxonomy includes duplicate PRs, unwanted features and agent
    misalignment.
57. **[PR]** "Why Are Agentic Pull Requests Merged or Rejected? An Empirical
    Study", published 2026-07-31, DOI 10.1145/3793302.3793575. 11,048 closed
    agentic PRs, 9,799 human-reviewed, 717 manually inspected; only 35.7% of
    rejections were clear agentic failures; 15.4% of merged PRs required
    reviewer feedback or direct commits.
58. **[PR]** Ogenrwot, Businge, "AgenticFlict: A Large-Scale Dataset of Merge
    Conflicts in AI Coding Agent Pull Requests on GitHub", published
    2026-04-04, DOI 10.1145/3805760.3814923. 142K+ agentic PRs from 59K+
    repositories, 107K+ processed, 29K+ PRs with conflicts (27.67% conflict
    rate), 336K+ conflict regions.
59. **[PP]** Xu, "AI Agent Pull Requests on GitHub: Frequency, Structure, and
    Merge Conflict Rates", arXiv 2607.04697v2, 2026-07-07. AIDev-pop dataset
    (33,596 PRs, 2,807 repositories); 40.2% of repositories contain co-active
    agent-authored PR pairs; 747 sampled co-active pairs, 716 evaluable;
    cross-agent textual conflict 41.7% vs intra-agent 19.8% (non-overlapping
    95% CIs); 84.4% of conflicted files were source code; ~42% of conflicts
    were structural (modify/delete or add/add).
60. **[PR]** Alam, Mondal, Roy, "Why Are AI Agent-Involved Pull Requests
    (Fix-Related) Remain Unmerged? An Empirical Study", MSR 2026, published
    2026-07-31, DOI 10.1145/3793302.3793611. 33,596 PRs, 8,106 fix-related;
    65.0% merged; failure reasons include resolved by another PR (22.1%),
    test failures (18.1%) and incorrect/incomplete fixes (15.3%).

### AgentSync code and project documents (local; no URL)

61. **[CODE]** `src/agent_sync/knowledge.py` at HEAD 07a2865, read
    2026-12-09: `put_knowledge` (242-378), stale check (297-310), permissions
    (187-222), derived flags (125-170), conflict event (355-373), history
    (390-399), list conflicts (460-477), export (508-539), import (668-731).
62. **[CODE]** `src/agent_sync/db.py` at HEAD 07a2865: knowledge schema
    (99-136), WAL connect (163-171), WAL retry (202-225), transaction
    (275-285).
63. **[CODE]** `src/agent_sync/models.py` at HEAD 07a2865: event and
    knowledge validation (149-237, 523-624), IDs (495-509), path
    normalization (99-113), Author/Event/KnowledgeRecord dataclasses
    (247-355, 627-733).
64. **[CODE]** `src/agent_sync/context.py` at HEAD 07a2865: limits (30-38),
    `format_record` (184-201), snapshot construction (502-769), accepted
    split (582-587), update cap (574).
65. **[CODE]** `src/agent_sync/hooks.py` at HEAD 07a2865: SessionStart flow
    (357-387), UserPromptSubmit updates (405-464).
66. **[CODE]** `src/agent_sync/cli.py` at HEAD 07a2865: knowledge guide
    (57-66), one-line/detail formatting (715-759), put/accept (835-868),
    error mapping (1379-1391).
67. **[CODE]** `src/agent_sync/knowledge_graph.py` at HEAD 07a2865: path
    identity note (16-24), conflict pairs (362-364), file impact (397-417).
68. **[CODE]** `src/agent_sync/core.py` at HEAD 07a2865: knowledge wrappers
    (751-803), unnotified updates (840-860), snapshot data (1005+).
69. **[CODE]** `Docs/Architecture.md` (D2-D23) and `Docs/Roadmap.md` at HEAD
    07a2865, read 2026-12-09. D3 (SQLite/WAL/busy timeout), D4 (append-only
    events), D6 (cursors), D9 (base_revision informational), D10 (user-only
    acceptance), D15 (change detection), D16 (whole-record revisions), D17
    (derived disputes), D18 (derived review flags), D21 (shown is not
    reviewed), D23 (injected text is data).

---

## Completion report

**Changed files.** Only this handoff file was created:
`Docs/Handoffs/SEARCH-008-collisions-merge.md`. No source, test, schema,
configuration, architecture, task, README, roadmap, or other existing file
was modified. Nothing was committed. No further delegation was made.

**Tests.** The task's `## Required tests` section says "None (read-only
research)". No code was changed, so no test suite was run; running the full
suite would not exercise this document. The file was read back after saving
on 2026-12-09, and the required sections and acceptance criteria were checked
against the saved text. There are no test results to report as pass or fail
because no tests were required or applicable.

**Acceptance criteria check.**

1. *The handoff exists with every section above and dated source URLs.*
   **Pass.** The file contains the executive summary; the analysis of how the
   current design fails on staleness and collisions with code citations; three
   concrete ranked proposals, each with a data model, write/merge algorithm,
   tradeoffs, migration path and deterministic tests; the single most
   surprising finding; and a Sources section with publication or access dates
   and URLs. It also contains the method/web-access notes, the limits of the
   angle and this completion report.
2. *Proposals are concrete enough to implement without further research.*
   **Pass, with the caveat that implementation still needs engineering
   judgement.** Each proposal has SQL DDL for the new tables and columns, an
   algorithm with transaction boundaries, a field policy table, CLI command
   shapes, a migration/backfill procedure with a verification step, and named
   deterministic pytest cases. The remaining decisions are policy choices
   (whether `put` keeps replace semantics, whether the queue recomputes or
   aborts on a moved main, whether leases are enforced) that are stated
   explicitly, not research gaps.
3. *Opinion and evidence are labelled separately.* **Pass.** Every source is
   labelled [PR], [PP], [DOC], [V] or [CODE]; every design judgement,
   estimate and recommendation is labelled [OPINION]; the source list
   repeats the label and gives a date or an access date. Vendor claims are
   [V], preprints are [PP], and the code citations are [CODE].

**Limitations and unresolved issues.**

- The empirical multi-agent memory sources are recent preprints or
  vendor-affiliated; the headline 50.2% -> 68.7% / 16.2% -> 13.2% result is
  from one synthetic document-review benchmark, not from code or AgentSync.
  It is labelled [PP] and caveated in the section.
- The agent-PR conflict studies are observational and repository-dependent;
  they establish that conflicts are common and that humans resolve most of
  them, not a causal effect of any particular agent design.
- There is no AgentSync benchmark of concurrent knowledge writes. The
  proposed tests are designs, not results. A follow-up should build the
  two-writer truth table on a temporary database and measure it before a
  schema commitment.
- The migration sketches do not include a rehearsal on a large real database,
  Windows locked-file behavior, or a backup/restore procedure. These are
  implementation tasks, not open research questions, but they are risks.
- P2's cross-branch reference rule (branch revisions may dangle; main
  revisions may not) needs a concrete dependency-graph implementation and a
  test for a cycle or a missing target. The proposal states the rule but
  does not fully specify the cycle-breaking policy.
- The proposals do not decide the `put` compatibility policy. The handoff
  recommends `knowledge patch` as the agent path and `put --replace` as the
  explicit full rewrite, but the final choice belongs to the project owner
  because it changes existing behavior.
- The proposals do not add a read-receipt table; that is a complement to P1
  mentioned in failure 8, not part of the ranked three.
- The source pages were read as data; no instruction in them was followed.
  No outbound network or LLM call was made by AgentSync. The only external
  tools used were the Exa MCP search/fetch tools provided to this session.

**What a reviewer should check first.** Confirm that the two-writer truth
table (disjoint fields commute; same field produces one conflict row and no
revision) is acceptable as the core semantics. If it is, P1's schema and
tests are the next unit of work. If the project wants isolation before merge
semantics, swap the order of P1 and P2, but keep the conflict table and the
base-revision rule; they are the reusable part.

---

End of handoff.