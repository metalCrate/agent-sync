# TASK-005: Claude Code hooks (M4)

Model: qwen4-max

## Objective
Make every Claude Code session in a project receive current knowledge and unseen updates automatically, and track its file edits.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (all decisions are binding, especially D6, D8, D15, D18 and D20-D23), `src/agent_sync/*.py`, proposal sections 8 and 9. The hook facts below come from the current Claude Code reference; rely on them.

## Allowed modifications
- Create `src/agent_sync/{hooks,context,installer}.py`, `tests/test_{hooks,context,installer}.py`, `Docs/Handoffs/TASK-005.md`.
- Extend `core.py`, `db.py` (migration 4), `models.py`, `detection.py`, `cli.py`, `__main__.py`.
- In `scanner.py`, only add a public `is_excluded(root, rel, config) -> bool`.
- Existing tests, only where the schema version breaks them. List each change.

## Prohibited modifications
- Migrations 1-3, `Docs/Architecture.md`, `pyproject.toml`, `tests/*_review.py` (report it if one breaks).
- Do not install hooks in this project or any real one, touch `~/.claude*`, start `claude`, or install packages. Tests use `tmp_path` only.
- No messages, task claims, MCP, network calls or runtime dependencies. No git commits.

## Hook facts
- Input is one UTF-8 JSON object on stdin: `session_id`, `cwd`, `hook_event_name`, and `agent_id` inside a subagent, which shares its parent's `session_id`.
- SessionStart: `source` (`startup`, `resume`, `clear`, `compact`, `fork`), optional `model`. UserPromptSubmit: `prompt`. Pre/PostToolUse: `tool_name`, `tool_input`. Write and Edit use an absolute `tool_input.file_path`; NotebookEdit uses `notebook_path`. Bash and PowerShell use `tool_input.command`. Stop: `stop_hook_active`. SessionEnd: `reason`; its output is discarded.
- Context: `{"hookSpecificOutput": {"hookEventName": "<event>", "additionalContext": "..."}}`, at most 10,000 characters. PreToolUse can return `permissionDecision: "ask"` with `permissionDecisionReason`. Stop can return `{"decision": "block", "reason": "..."}`, which makes Claude continue. A top-level `systemMessage` is shown to the user.
- `CLAUDE_ENV_FILE` exists in SessionStart only. Lines must be plain `export NAME=value`.
- With `args`, a hook runs `command` directly without a shell.

## Specification

### Entry point
`python -P -m agent_sync hook` reads the event from stdin. `-P` keeps a project's own `json.py` from being imported. `__main__` handles `hook` before importing the CLI, and the shell guard below must not import the core or open the database. The project is found from `cwd`. Output is ASCII-escaped JSON, or nothing.

### Events
| Event (matcher) | Behavior |
| --- | --- |
| SessionStart | Register the session, append `export AGENT_SYNC_SESSION=<id>` to `CLAUDE_ENV_FILE` (only if the ID matches `[A-Za-z0-9_-]+`), publish stale edits, detect changes, inject the snapshot, set `notified` |
| UserPromptSubmit | Detect changes; inject events beyond both `notified` and the cursor that others authored, plus one line if the session has unpublished edits. Inject nothing if there is nothing new. An unregistered session is handled like SessionStart |
| PreToolUse (`Bash\|PowerShell`) | If the command contains `--as-user`, return `ask` with the reason that this option speaks for the user |
| PostToolUse (`Write\|Edit\|NotebookEdit`) | Track the edited file |
| Stop | With unpublished edits, block **once per session**, asking the agent to publish them or say why not. Never if `stop_hook_active` is true |
| SessionEnd | Publish unpublished edits automatically, then end the session. No scan |

- **Identity.** Agent label and model: `model` from the input, then `ANTHROPIC_MODEL`, then `claude-code`. Provider: host of `ANTHROPIC_BASE_URL`, otherwise `anthropic`. A known session keeps its agent label even if its model changed.
- A `ScanError` or failed detection must not prevent context injection; add one line saying that external changes could not be checked.
- If SessionStart fails altogether, output a short `systemMessage`. Keep `hooks.log` below 1 MB. Never log prompts, commands or file contents.

### Tracked edits (D22)
Migration 4 adds `notified` and `stop_reminded` to `sessions`, and a table `edits`: `worktree`, `path` (same keys as `claims`), `display_path`, `digest`, `session_id`, `updated_at`, with one row per worktree, path and session.
- Track a file only if its own project root uses the same database, and it is neither excluded nor ignored by git (`git check-ignore`). It may be in another worktree than `cwd`.
- Detection treats content equal to a tracked digest like claimed content, but keeps the row.
- An event from a session settles that session's edits of its `changed_files` in the current worktree, in the same transaction.
- Automatic publication: one `implementation_changed` event per worktree, authored by the session, with `verification.status` `unverified` and the summary `N files edited; no explanation was published`. Creating the event and deleting the rows is one transaction. It must not claim current file contents, since someone else may have changed them.
- Stale: the session's latest edit is more than 2 hours old and it is not the session that is starting.

### Snapshot (`context.py`, pure formatting)
At most 9,000 characters in total, always cut at line boundaries, with a line saying how many items were left out and which command shows them. In this order:
1. Project revision, session ID, the D23 statement, and short instructions: publish after each finished unit of work, acknowledge after reviewing updates, details in `agent-sync guide`.
2. Unseen updates: high priority first, then newest; at most 15.
3. Accepted records. 4. Disputed records and those needing review. 5. Other active records.
6. The content of `project.md`, `constraints.md` and `open-questions.md`, if there is more than the heading.

Reserve at least 2,000 characters for accepted records and 2,000 for `project.md` and `constraints.md`, if they need it. Items are one line of at most 300 characters: whitespace collapsed, control characters removed, status and ID always visible. Events show ID, type, author model or kind, summary and up to 5 files. An empty project gets only part 1.

### CLI
```text
agent-sync hooks install      # in the current project
agent-sync hooks uninstall
agent-sync guide              # how agents publish, acknowledge and record knowledge, with examples
agent-sync publish --type T --summary S [--details D] [--system S] [--file PATH]...   # instead of FILE
```
- `install` merges into `.claude/settings.local.json`: `command` is the absolute path of `sys.executable`, `args` are `["-P", "-m", "agent_sync", "hook"]`. Timeouts: 60 s for SessionStart, 30 s for UserPromptSubmit, 10 s otherwise. Preserve all other settings and hooks. Repeating it changes nothing; a changed Python path replaces the old entries. Tolerate a BOM, write atomically, and leave an invalid file untouched with an error.
- Before writing, check in a subprocess, without `PYTHONPATH` and from another directory, that this Python can import `agent_sync`; otherwise fail and suggest `pip install`. Afterwards run one detection, so that the first session does not pay for the initial scan.
- `uninstall` removes only AgentSync's entries, and containers it leaves empty.
- Set `allow_abbrev=False` on every parser, so that `--as` cannot bypass the guard.

## Acceptance criteria and required tests
Run hooks as real subprocesses with JSON on stdin. Cover at least:
1. Two sessions: A edits and publishes; B sees it exactly once, at its next prompt; acknowledging works; after `compact`, B gets the snapshot again.
2. A tracked edit is not reported as external; a later user edit of the same file is.
3. Automatic publication at SessionEnd and for stale sessions, exactly once with several **processes** starting at the same time, and without claiming a file that someone else changed afterwards.
4. Stop blocks once, not after publishing, and never with `stop_hook_active`.
5. The guard for Bash and PowerShell; harmless commands produce no output; no database is opened.
6. Every event with: no project, invalid JSON, a locked or corrupt database, a broken `config.json`. Always exit 0 with valid or empty output.
7. A project containing its own `json.py` and `sqlite3.py`.
8. Linked worktrees; files outside the project; ignored and excluded files; subagent input.
9. Snapshot limits with 500 long records, reserved space, multi-line and control characters, non-ASCII text.
10. Install, repeat, uninstall, with existing foreign hooks, a BOM, an invalid file, and paths with spaces.
11. A version 3 database with data upgrades without loss.
12. Every command in `guide` parses.

Report the wall time of each hook in a project with 5,000 files. `python -m pytest` passes in full.

## Handoff
`Docs/Handoffs/TASK-005.md`: files changed, exact test command and its real output summary, timings, every deviation however small, limitations, open questions. Report failures as failures.
