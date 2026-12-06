# TASK-007: Delegation for other local agents (Codex) over MCP

## Objective
Let another local agent, first of all OpenAI Codex (CLI, IDE extension, desktop app), delegate work through AgentSync. Provide a stdio MCP server and a Codex skill.

## Relevant files
`CLAUDE.md`, `Docs/Architecture.md` (D12, D24, D25, D28 are binding), `src/agent_sync/{cli,delegate,completion,core,errors}.py`, `tests/test_delegate.py` (reuse its fake home, fake claude and secret guards).

## Allowed modifications
- Create `src/agent_sync/mcp_server.py`, `src/agent_sync/data/codex_skill.md`, `tests/test_mcp.py`, `Docs/Handoffs/TASK-007.md`.
- Extend `cli.py` (including `GUIDE_TEXT`), `delegate.py`, `README.md`.

## Prohibited modifications
- `Docs/Architecture.md`, `pyproject.toml`, existing tests, anything under `~/.codex`, `~/.agents`, `~/.claude*`.
- Do not start a real `claude` or Codex, call a model, or read or print a real API key. No runtime dependencies, no network, no git commits.

## Specification

### Commands
```text
agent-sync mcp                       # run the stdio server
agent-sync mcp --config              # print the config.toml snippet, change nothing
agent-sync skill install   [--agent claude|codex] [--force]
agent-sync skill uninstall [--agent claude|codex]
```
- `--agent` defaults to `claude` (unchanged behaviour). `codex` writes `.agents/skills/agent-sync-delegate/SKILL.md`, UTF-8 without BOM, with the same install/uninstall rules.
- `--config` prints a `[mcp_servers.agent-sync]` table: `command` = absolute `sys.executable`, `args = ["-P", "-m", "agent_sync", "mcp"]`, `env_vars` = the names (never values) of every configured provider's `key_env` plus `CLAUDE_CODE_GIT_BASH_PATH` and `AGENT_SYNC_DELEGATED` (so nested delegation stays refused), `startup_timeout_sec = 30`, `tool_timeout_sec = 300`. Valid TOML for Windows paths with spaces, backslashes, quotes and non-ASCII. It belongs in the user's `~/.codex/config.toml`.

### Server
- JSON-RPC 2.0, one message per line, UTF-8 on the binary streams. Nothing but protocol messages may reach stdout, including from code the server calls. Diagnostics go to stderr.
- Methods: `initialize` (answer protocol `2025-06-18`, or echo an older version you support), `notifications/initialized`, `ping`, `tools/list`, `tools/call`, `notifications/cancelled`. Unknown request: error -32601. Unknown notification: ignore. Bad JSON: -32700. Invalid request or params: -32600 / -32602. No input may crash the server. EOF ends it.
- `initialize` returns `instructions`. Its first line is self-contained and at most 250 characters.
- Tool failures (any AgentSync error, `OSError`, sqlite error) are results with `isError: true` and a one-line message.
- A running `wait` must not block `ping` or other calls. Cancelling it ends it. Writes to stdout are serialized.

### Tools
All take `project`: an absolute path to an existing directory (the server's cwd means nothing). `list_models` takes no arguments. Unknown arguments are rejected.

| Tool | Arguments | Annotations |
| --- | --- | --- |
| `list_models` | none | `readOnlyHint: true`, `openWorldHint: false` |
| `delegate` | `project`, `task` (relative to the project, or absolute inside it), `model` (required) | `readOnlyHint: false`, `destructiveHint: true`, `openWorldHint: true`, so that the client asks the user |
| `wait` | `project`, `delegation`, `since` (default 0), `timeout_seconds` (1-270, default 240) | `readOnlyHint: true`, `openWorldHint: false` |

- Results are JSON in one text content item, with the same facts as the CLI's `--json` output. `delegate` states that completion is not verified; when it did not launch (not Windows), it returns the command, correctly quoted, for the user to run. `wait` states that a report is the agent's claim, not proof; `timeout` means call again.
- `delegate` and the CLI must share one code path for all checks and the launch (refactor `delegate.run`; CLI output stays identical). Nested delegation is refused as in the CLI. The new console must not inherit the server's stdio pipes.

### Codex skill
Frontmatter `name: agent-sync-delegate` and `description`. Same approval flow, task requirements, security rules and responsibility as `delegate_skill.md`, using the MCP tools. State that it needs the MCP server, not the shell, because Codex's shell sandbox can block the window and network. Call `wait` repeatedly only while the session is running and the user wants to wait. Say that on Windows, closing Codex can close the delegated window.

### README
A short section: setup (`mcp --config`, `skill install --agent codex`), tools, approval, key variables, and these limits: on Windows the delegated window may close when Codex exits; on POSIX the user runs the command by hand.

## Acceptance criteria and required tests
1. A subprocess test drives `agent-sync mcp` through initialize, tools/list and every tool; every stdout line is valid JSON-RPC.
2. Malformed input, wrong types, unknown methods, tools and arguments; the server keeps answering.
3. `ping` is answered while `wait` is blocked; cancellation; EOF during a wait exits promptly.
4. `delegate` failures (relative or missing project, outside or missing task, unknown model, missing key, nested) open no window and return `isError`.
5. A launch with a fake claude; the key never appears in any output.
6. `--config` output parses with `tomllib`.
7. Codex skill install, repeat, modified, `--force`, uninstall; Claude skill behaviour unchanged.

`python -m pytest` passes in full.

## Handoff
`Docs/Handoffs/TASK-007.md`: files changed, exact test command and its real output summary, every deviation, limitations, open questions. Report failures as failures.
