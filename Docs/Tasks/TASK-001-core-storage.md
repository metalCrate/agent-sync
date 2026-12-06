# TASK-001: Core storage and CLI (M1)

Model: qwen4-max

## Objective
Implement the SQLite event log, sessions, cursors and the first CLI commands.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (D1-D9, D11, D12 are binding), `pyproject.toml`. Proposal sections 4, 5, 12, 13 for background.

## Allowed modifications
Create: `src/agent_sync/{errors,paths,db,models,core,cli,__main__}.py`, `tests/conftest.py`, `tests/test_{paths,db,core,cli,concurrency}.py`, `Docs/Handoffs/TASK-001.md`.

## Prohibited modifications
- Everything else, including `pyproject.toml`, `__init__.py`, `Docs/Architecture.md` and the proposal.
- `scanner.py` and `tests/test_scanner.py`: another agent is writing them right now.
- No knowledge records, messages, task claims, hooks or file scanning. No stub commands for them.
- No runtime dependencies. No git commits.

## Specification

### Event input (JSON object)
| Field | Rule |
| --- | --- |
| `type` | required, see below |
| `summary` | required, non-blank string, max 500 characters |
| `schema_version` | optional, must be 1 |
| `system` | optional string |
| `details` | optional string |
| `changed_files`, `invalidates`, `references` | optional lists of strings, default `[]`. Normalize `changed_files` to `/`; reject absolute paths and `..` |
| `base_revision` | optional integer, 0 to current revision |
| `verification` | optional object: `status` required (`unverified`, `partially_verified`, `verified`, `failed`); `tests_passed`, `tests_failed` optional non-negative integers; `tests_not_run` optional list of strings |
| `priority` | `low`, `normal` (default), `high` |
| `idempotency_key` | optional non-blank string |

Reject unknown fields, including `event_id`, `timestamp` and `author`, which the system assigns. A boolean is not an integer. Errors name the field.

Types: the 13 in proposal section 5, plus `external_change_detected`.

Event output uses the proposal's JSON shape, with `author` as `{"kind", "provider", "model", "session_id"}`; `kind` is `agent`, `user`, `external` or `unknown`.

### Python API (`core.py`)
```python
class AgentSync:
    @classmethod
    def init(cls, root: Path) -> "AgentSync": ...
    @classmethod
    def open(cls, start: Path | None = None) -> "AgentSync": ...
    def register_session(self, agent: str, *, session_id: str | None = None,
                         provider: str | None = None, model: str | None = None) -> Session: ...
    def end_session(self, session_id: str) -> Session: ...
    def publish_event(self, event: dict, *, session_id: str | None = None,
                      author_kind: str = "unknown") -> PublishResult: ...  # .event, .created
    def get_events(self, *, since: int = 0, limit: int | None = None) -> list[Event]: ...
    def get_updates(self, session_id: str) -> list[Event]: ...
    def acknowledge(self, session_id: str, event_id: int) -> Session: ...
    def status(self) -> Status: ...  # revision, plus sessions with their unseen counts
    def close(self) -> None: ...     # also a context manager
```
- `author_kind` accepts `unknown`, `user`, `external`. Combining `session_id` with a non-default `author_kind` is an error.
- A missing `session_id` on registration gets a UUID. Re-registering reopens an ended session and fills in or updates provider and model; a different `agent` is an error.
- Acknowledging at or below the cursor is a no-op. Above the revision is an error.
- D5 compares the normalized input and the author.
- `init` creates `.agent-sync/config.json` (`{"schema_version": 1}`), `.agent-sync/.gitignore` (`runtime/`), `knowledge/project.md`, `knowledge/constraints.md`, `knowledge/open-questions.md` (heading only), `knowledge/systems.json` (`{"schema_version": 1, "systems": {}}`) and the database. Running it again creates only what is missing and never overwrites.

### CLI
```text
agent-sync init [--root PATH]
agent-sync status
agent-sync session start --agent NAME [--id ID] [--provider P] [--model M]
agent-sync session end
agent-sync sync                    # updates for the session; does NOT acknowledge
agent-sync changes --since N [--limit N]
agent-sync publish FILE|- [--as-user]
agent-sync acknowledge N
```
- Every command accepts `--json` after the command name and then prints exactly one JSON document on stdout.
- Session commands take `--session ID`, falling back to `AGENT_SYNC_SESSION`. `publish` uses a session if there is one; `--as-user` ignores the environment variable and conflicts with an explicit `--session`.
- Errors go to stderr as one line, without a traceback. Exit codes: 0 success, 1 domain error, 2 usage, 3 project not initialized.

## Acceptance criteria and required tests
Use `tmp_path` and real SQLite files; do not mock the database. Cover at least:
1. Root lookup from a subdirectory, the `.git` boundary, a path with spaces, and `AGENT_SYNC_DB`.
2. A real linked worktree (with committed config) resolves to the main worktree's database, also when the project is a subdirectory of the repository.
3. UPDATE and DELETE on events fail at SQL level. A newer `user_version` is refused and left untouched. A failing migration leaves no partial schema.
4. At least 4 separate **processes** publishing 25 events each into one database: no errors, 100 events, IDs 1-100. Also, several processes opening a not yet created database at once all succeed.
5. Idempotent retry, conflicting reuse of a key, and the same key published concurrently.
6. All cursor rules in D6 and D7.
7. Validation: each rule in the table, including unknown fields.
8. CLI through `subprocess` with `python -m agent_sync`: every command, `--json`, all exit codes, a BOM-prefixed file, and non-ASCII text through stdin and stdout.
9. `init` twice preserves edited files.

`python -m pytest` passes for your test files.

## Handoff
`Docs/Handoffs/TASK-001.md`: files changed, exact test command and its real output summary, deviations, limitations, open questions. Report failures as failures.
