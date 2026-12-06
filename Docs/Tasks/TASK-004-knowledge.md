# TASK-004: Knowledge records (M3)

Model: qwen4-max

## Objective
Add revisioned knowledge records with evidence, explicit epistemic status, stale-write rejection and visible disagreement.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (all decisions are binding, especially D8, D10, D16-D19), `src/agent_sync/*.py`, proposal sections 6 and 10.

## Allowed modifications
- Create `src/agent_sync/knowledge.py`, `tests/test_knowledge.py`, `Docs/Handoffs/TASK-004.md`.
- Extend `core.py`, `db.py` (migration 3), `models.py`, `errors.py`, `cli.py`.
- In `scanner.py`, only add `/.agent-sync/export/` to `DEFAULT_EXCLUDE`.
- Existing tests, only where D19, the new default exclude or the schema version breaks them. List each change in the handoff.

## Prohibited modifications
- Migrations 1 and 2, other scanner or detection behavior, `Docs/Architecture.md`, `pyproject.toml`, `tests/*_review.py` (report it if one breaks).
- No hooks, messages, task claims, full-text index, embeddings, confidence scores or runtime dependencies. No git commits.

## Specification

### Record input (JSON object; reject unknown fields, name the field in errors)
| Field | Rule |
| --- | --- |
| `id` | required; lowercase dotted segments of `[a-z0-9_-]+`, max 200 characters |
| `category` | required: `objective`, `decision`, `specification`, `invariant`, `implementation`, `defect`, `experiment`, `rejected_approach`, `question`, `preference`, `finding` |
| `statement` | required, non-blank, max 4000 characters |
| `status` | required: `observed`, `hypothesis`, `proposed`, `verified`, `accepted`, `superseded`, `invalidated` |
| `system`, `rationale` | optional strings |
| `evidence` | list of strings, default `[]`; free-form references |
| `files` | list of project paths the statement describes; same rules as `changed_files` |
| `contradicts` | list of existing record IDs, not itself |
| `superseded_by` | existing active record, not itself; required for `superseded`, forbidden otherwise |

`observed` and `verified` need evidence. `invalidated` needs a `rationale`. Remove duplicates from lists, keeping order.

### Who may write
- Only a session or the explicit user. `unknown` and `external` authors are rejected.
- Only the user may set `accepted`, or write any new revision of a record that is `accepted`, `superseded` or `invalidated`.
- A session may set `verified` only if a different session or the user wrote the current statement, meaning the most recent revision in which `statement` changed. So creating a record as `verified`, or changing its statement in the same write, is reserved for the user.

### `AgentSync` methods
```python
put_knowledge(record, *, expected_revision, session_id=None, author_kind="unknown") -> KnowledgeResult  # .record, .created, .events
get_knowledge(id) -> KnowledgeRecord
knowledge_history(id) -> list[KnowledgeRevision]
list_knowledge(*, status=None, category=None, system=None, include_inactive=False) -> list[KnowledgeRecord]
search_knowledge(query, *, include_inactive=False) -> list[KnowledgeRecord]
list_conflicts() -> list[Conflict]
export_knowledge() -> Path
import_knowledge(path) -> int
```
- **Revisions.** `expected_revision` 0 creates; otherwise it must equal the current revision, or `StaleWriteError` reports expected and current. Exception, for a retry after a lost response: if it equals current minus 1 and content and author session match the current revision, return that one with `created=False`. Identical content with the *current* revision is a confirmation: it writes a new revision, which clears D18 event flags.
- **Output** has the input fields plus `revision`, `author`, `timestamp`, `event_id`, `disputed_by` (IDs) and `review_reasons`, for example `{"reason": "files_changed", "event_id": 12}`; the reasons are `disputed`, `invalidated_by_event` and `files_changed`. Compare paths through `os.path.normcase`. For each reason report only the latest event.
- **Events**, in the same transaction as the revision. For category `decision`, the statuses `proposed`, `accepted` and `superseded` give `decision_proposed`, `decision_accepted` and `decision_superseded`. Everything else gives `knowledge_updated`. Summary: `<id> r<revision> (<status>): <statement>`, cut to 500 characters, so that a hypothesis never reads as fact. `details` is JSON with `knowledge_id`, `revision` and `status`; `references` holds the evidence; `changed_files` stays empty. If the write adds entries to `contradicts`, also create one `conflict_detected` event with high priority naming both sides. A record's own events never flag it for review.
- **Search** is case-insensitive (`casefold`); every whitespace-separated term must occur in ID, statement, system or rationale. Order by ID.
- **Conflicts** are pairs of active records where one contradicts the other. Report each pair once.
- **Export** writes all revisions deterministically and atomically (temporary file, then `os.replace`). **Import** validates everything first, works only while there are no knowledge records, preserves revisions and original authors, requires no existing sessions, and creates one `knowledge_updated` event with author `user`. All imported revisions refer to that event.

### CLI
```text
agent-sync knowledge list [--status S] [--category C] [--system S] [--all]
agent-sync knowledge get ID [--history]
agent-sync knowledge search QUERY [--all]
agent-sync knowledge put FILE|- --expected-revision N [--as-user]
agent-sync knowledge accept ID --expected-revision N --as-user
agent-sync knowledge export
agent-sync knowledge import FILE --as-user
agent-sync conflicts
```
Session, `--json`, encoding and exit code rules are those of the existing commands. `accept` writes the current content with status `accepted`. Human output always shows the status and marks disputed records and those needing review.

## Acceptance criteria and required tests
Real SQLite files. Cover at least:
1. Every field rule, and every permission rule for session, user, unknown and external, including verifying your own statement and changing the statement while verifying.
2. Stale write; retry after a lost response; confirmation; several **processes** updating the same revision, where exactly one wins.
3. An agent contradicting an accepted record: it stays accepted, becomes disputed, shows as one conflict, and is no longer disputed once the contradicting record is invalidated.
4. Review flags from `invalidates`, from a published change and from a detected external change, each cleared by a confirmation.
5. Event types, summaries and D19, including that `publish` cannot create `decision_accepted`.
6. UPDATE and DELETE on revisions fail at SQL level. A failure between revision and event leaves neither.
7. Export, import into a fresh project, and export again gives identical bytes. Import into a store with records, or of an invalid file, changes nothing. Exporting causes no detected change.
8. A version 2 database with data upgrades without loss.
9. Every CLI command, with non-ASCII text.

`python -m pytest` passes in full.

## Handoff
`Docs/Handoffs/TASK-004.md`: files changed, exact test command and its real output summary, every deviation however small, limitations, open questions. Report failures as failures.
