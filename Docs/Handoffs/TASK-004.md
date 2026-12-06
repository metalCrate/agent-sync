# TASK-004 — Knowledge records (M3) handoff

Model: qwen4-max
Date: 2026-12-06

## Status

Done. Revisioned knowledge records with evidence, explicit epistemic status,
stale-write rejection, derived dispute/review state, export/import, the
`knowledge` CLI family and `conflicts` are implemented per the task
specification and D8/D10/D16-D19. The full test suite passes on Windows 11
(the authoring platform, Python 3.13). No git commits were made (prohibited).

## Files changed

### New

- `src/agent_sync/knowledge.py` — all knowledge logic: `put_knowledge`
  (revision check, retry-after-lost-response, confirmation, permission and
  reference checks, event + revision in one `BEGIN IMMEDIATE` transaction,
  `conflict_detected` on added `contradicts` entries), `get_knowledge`,
  `knowledge_history`, `list_knowledge`, `search_knowledge` (casefold AND
  over id/statement/system/rationale, ordered by id), `list_conflicts`
  (active pairs, each once, sorted), `export_knowledge` (deterministic JSON,
  temp file + `os.replace`), `import_knowledge` (validate everything first,
  empty-store and no-sessions preconditions, one `knowledge_updated` event
  by `user` referenced by every imported revision). Derived state (D17/D18)
  is computed on read, never stored.
- `tests/test_knowledge.py` — 217 tests covering acceptance criteria 1-9
  with real SQLite files, real subprocesses (4-process create/update races,
  every CLI command), non-ASCII text throughout, a real SQL trigger to force
  a failure between event and revision, and a real v2-database upgrade.
- `Docs/Handoffs/TASK-004.md` — this file.

### Extended (allowed)

- `src/agent_sync/errors.py` — added `StaleWriteError(knowledge_id, expected,
  current)` with `.knowledge_id`, `.expected`, `.current` attributes; message
  reports both revisions. Subclasses `AgentSyncError`, so CLI exit code 1.
- `src/agent_sync/models.py` — `RESERVED_EVENT_TYPES` (D19);
  `KNOWLEDGE_CATEGORIES`, `KNOWLEDGE_STATUSES`,
  `INACTIVE_KNOWLEDGE_STATUSES`, `KNOWLEDGE_REVIEW_REASONS`;
  `validate_knowledge_id`, `validate_knowledge` (every field rule, unknown
  and system-assigned fields rejected by name, order-preserving dedupe);
  dataclasses `KnowledgeRevision`, `KnowledgeRecord` (adds `disputed_by`,
  `review_reasons`), `KnowledgeResult` (`.record`, `.created`, `.events`),
  `Conflict` (`.a`, `.b` with `a.id < b.id`). `_normalize_changed_path`
  gained an optional `field_name` parameter (default `"changed_files"`,
  existing behavior unchanged) so `files` errors name `files`.
- `src/agent_sync/db.py` — `SCHEMA_VERSION = 3`; added `_M3`: append-only
  `knowledge_revisions` table (PK `(knowledge_id, revision)`, `event_id`
  REFERENCES `events`), UPDATE/DELETE abort triggers, index on `event_id`.
  **Migrations 1 and 2 are byte-for-byte unchanged.**
- `src/agent_sync/core.py` — `publish_event` now rejects the five reserved
  event types (D19), naming `type`; eight delegating `AgentSync` methods:
  `put_knowledge`, `get_knowledge`, `knowledge_history`, `list_knowledge`,
  `search_knowledge`, `list_conflicts`, `export_knowledge`,
  `import_knowledge`.
- `src/agent_sync/cli.py` — `knowledge list/get/search/put/accept/export/
  import` and `conflicts`, each with `--json`; existing session, `--as-user`,
  utf-8-sig input, UTF-8 output and exit-code rules reused. `accept` and
  `import` require `--as-user` (argparse-required, exit 2 when missing).
  Human output always shows the status and marks `[disputed]` and
  `[needs review: <reasons>]`.
- `src/agent_sync/scanner.py` — only the permitted addition:
  `"/.agent-sync/export/"` in `DEFAULT_EXCLUDE`. Nothing else changed.

### Existing tests modified (only where D19 / schema version broke them)

1. `tests/test_core.py` — `TestValidation::test_all_14_types_accepted`
   published all 14 event types through `publish_event`; D19 now rejects the
   5 reserved ones. The test now asserts `publish_event` raises
   `ValidationError` naming `type` for each reserved type and still publishes
   the other 9. Added `RESERVED_EVENT_TYPES` to the existing models import.
   No other change in this file.
2. `tests/test_detection.py` —
   `test_v1_database_with_events_upgrades_without_loss`:
   (a) published `decision_proposed`, which D19 now rejects → changed to the
   non-reserved `task_started` (same summary, same author);
   (b) asserted `user_version == 2` after upgrade → now asserts
   `== db.SCHEMA_VERSION` (3). No other change in this file.

`tests/test_scanner_review.py` and `tests/test_detection_review.py` were NOT
modified and pass. No prohibited file was touched (`Docs/Architecture.md`,
`pyproject.toml`, migrations 1/2, other scanner/detection behavior). No
hooks, messages, task claims, full-text index, embeddings, confidence
scores or runtime dependencies were added.

## Test command and real output

```
python -m pytest
```

Real output summary (Windows 11, Python 3.13, full suite):

```
453 passed, 4 skipped in 37.00s
```

The 4 skips are pre-existing Windows privilege/platform skips in
`test_scanner.py` (1: symlink creation) and `test_scanner_review.py`
(2: symlink privileges, 1: tabs invalid in Windows names) — unrelated to
this task.

Knowledge tests alone:

```
python -m pytest tests/test_knowledge.py -q
217 passed in 15.07s
```

Acceptance coverage: (1) field-rule battery (~60 parametrized cases) and all
permission rules for session/user/unknown/external, including verifying own
statement, verifying while changing the statement, and statement-authorship
tracking across status-only revisions; (2) stale write, retry after lost
response (content/session mismatch variants), confirmation, and two
4-process races (create and update) where exactly one wins; (3) the full
accepted-record dispute lifecycle incl. dispute ending on invalidation;
(4) review flags from `invalidates`, published change and detected external
change, each cleared by confirmation, latest-event-only, own events never
flagging, flags never mutating the record; (5) all event types/summaries/
details, 500-char cut keeping the status, D19 rejection in core and CLI;
(6) SQL-level UPDATE/DELETE abort and a forced mid-write failure leaving
neither revision nor event; (7) export → import → export byte identity,
17 invalid-import mutations changing nothing, import into stores with
records or sessions rejected, export causing no detected change; (8) v2
database with sessions/events/baseline upgrading to v3 without loss;
(9) every CLI command with non-ASCII text, BOM input, stdin, env session,
and exit codes 1/2/3.

During development two of my new tests failed on first run (a wrong
expectation: repeating `accept` with matching content is a legitimate retry,
exit 0, not stale; and a miscounted revision total, 5 not 4). Both were test
bugs, fixed; the final runs above are green. No implementation failure was
hidden.

## Deviations and interpretations (every one, however small)

The spec left these points open; choices made:

1. **Retry returns `events=[]`.** A retry after a lost response creates no
   events, so `KnowledgeResult.events` is empty (the spec only says "return
   that one with `created=False`"). The record's `event_id` still points at
   the original event.
2. **`disputed` review reason carries no `event_id`.** Dispute is derived
   from records (D17), not from one event; the output is `{"reason":
   "disputed"}`. The two event-based reasons carry the latest `event_id`,
   per the spec example. Reason order: `disputed`, `invalidated_by_event`,
   `files_changed`.
3. **`import_knowledge` returns the number of imported revisions** (the
   spec says `-> int` without naming the unit). The CLI prints
   `imported N revision(s)`; the import event's details record both counts
   (`imported_records`, `imported_revisions`).
4. **`knowledge_revisions.author_session_id` has no foreign key.** Import
   must preserve original authors (including agent session ids) while
   requiring a store with *no sessions*, which an FK would make impossible.
   Normal writes validate the session inside the transaction instead.
5. **Import does not re-enforce author permissions or the activeness of a
   `superseded_by` target at the time of the original write.** It re-checks
   every field rule and that all `contradicts`/`superseded_by` targets exist
   within the imported set. Permissions and activeness held when each
   revision was written, and the global order of revisions across records
   is not recoverable from the export; re-enforcing them against final
   state would reject valid histories (regression-tested:
   `test_import_preserves_superseded_history`).
6. **Export omits per-revision `event_id`.** Import assigns one new event
   to every imported revision, so exporting the old ids would break the
   export → import → export byte-identity guarantee. Everything else
   (content, revision numbers, authors, timestamps) round-trips verbatim.
7. **`accept` drops `superseded_by`** when writing the current content with
   status `accepted`, because that field is forbidden unless the status is
   `superseded`. All other content fields are carried over unchanged.
8. **Null optionals:** `put_knowledge` input rejects `null` for `system`,
   `rationale`, `superseded_by` (consistent with event validation: optional
   means absent or a string). The exporter writes `null` for absent
   optionals; the importer strips those three nulls before validation, so
   round-trips work.
9. **Knowledge events leave the event-level `system` field unset.** The
   spec prescribes only `details`, `references` (evidence) and empty
   `changed_files` for knowledge events; the record's `system` lives in the
   revision and in `details`-adjacent output, not on the event.
10. **`list_knowledge` `system` filter is exact string match** (the spec
    names no case rule for it; only path comparison uses `normcase`).
11. **`search_knowledge` requires a non-blank query** (`ValidationError`
    naming `query`); matching is substring containment per casefolded term
    in any of the four fields, AND across terms.
12. **D19 enforcement lives in `publish_event`**, not `validate_event`,
    because detection and knowledge writes build their reserved-type events
    through `validate_event` + `_insert_event_row` internally.

## Limitations

- Derived dispute/review state is computed per record on read by scanning
  events after its latest revision (indexed on `event_id`). Fine for
  project-scale logs; no caching or materialized views (flags must never be
  stored, D18).
- Search is a casefolded substring scan, not a full-text index (prohibited
  by the task).
- Import is all-or-nothing into a completely fresh store (no records, no
  sessions); there is no merge into an existing store, per spec.
- Timestamps have second precision (D11); retry matching uses canonical
  content + author kind/session, never timestamps.
- The `normcase` path-comparison test for review flags runs only on Windows
  (`skipif os.name != "nt"`), because `normcase` is the identity on POSIX;
  exact-match flag tests run everywhere.
- `export_knowledge` reads outside a write transaction (single SELECT, WAL
  snapshot); a concurrent write between export and a later import is not
  detected — export is a point-in-time copy by design.

## Open questions

1. Should the `disputed` review reason reference the latest
   `conflict_detected` event id? Currently it carries none (see
   interpretation 2); the spec's example only shows event-based reasons.
2. Should import re-enforce temporal `superseded_by` activeness by
   replaying per-record history? Currently relaxed for round-trip fidelity
   (interpretation 5); a stricter rule would need a defined global revision
   order in the export format.
3. `KnowledgeResult.events` on retry: empty list (chosen) vs. the original
   event(s) of the returned revision. The spec is silent; CLI output is
   unaffected either way.
