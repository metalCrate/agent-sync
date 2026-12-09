# TASK-054 Rewrite README.md to reflect current AgentSync capabilities

Expected handoff: Docs/Handoffs/TASK-054-rewrite-readme.md

## Objective

Rewrite `README.md` so it accurately reflects what AgentSync actually implements today — without underselling its epistemic knowledge engine, security-scoped delegation, Antigravity/MCP support, and web hub, and without overpromising planned features.

Inspect the current `README.md`, `Docs/Architecture.md`, `Docs/Roadmap.md`, `src/agent_sync/cli.py`, `mcp_server.py`, `knowledge.py`, `knowledge_index.py`, `knowledge_promote.py`, `delegate.py`, `hooks.py`, and `hub_web.py` just enough to verify every command, flag, and claim you write.

Ensure the rewritten `README.md` covers:
1. **Strong opening & positioning:** Lead with the two real differentiators:
   - **Epistemic project knowledge that detects staleness:** Append-only revisions, DB-enforced cross-session & user-only verification (D10), content-hash file anchors (`anchor_changed`, D37), disposable FTS5 BM25 recall (`agent-sync index`, `knowledge search --all-docs`, D34), and deterministic handoff promotion (`agent-sync knowledge promote`, D36).
   - **Security-scoped third-party delegation:** Run routed models (`deepseek-v4.1-flash`, `qwen4-max`) inside Claude Code with automatic secret-env scrubbing (`AWS_*`, `GITHUB_*`, `OPENAI_*`, etc.), binary-hijack / symlink / `cmd.exe`-metacharacter guards, route tiers (`1..4`), unattended `auto` & `--strict` (`dontAsk`) modes, deterministic task titles, and `agent-sync progress` / `finish` / `review`.
2. **Feature overview ("What's included"):**
   - **Hooks:** Both Claude Code (`.claude/settings.local.json`) and Antigravity (`.agents/hooks.json`), fail-open (exit 0), bounded context injection, edit tracking, and external-change detection.
   - **MCP server (`agent-sync mcp`):** `list_models`, `delegate`, `wait`, plus read-only `knowledge_search`, `knowledge_get`, and `context` tools (D28, D35) for Codex, Antigravity, and other local MCP clients.
   - **Local web hub (`agent-sync hub --serve`):** IPv4 loopback only, read-only against `state.db` (D29), showing task titles, deterministic live transcript progress (`phase`, turns, edits, last tool), self-reported milestones, approximate transcript token usage (D31), live Messages tab (D33), and opt-in **"Needs you"** permission/question prompt relay for `--interactive` Claude sessions (D32).
3. **Preserve all practical setup & usage sections:**
   - Requirements & editable install (`pip install -e .`, `agent-sync --version` site-packages warning, Python 3.11+ stdlib only, Windows + POSIX).
   - Provider key setup (PowerShell `SecureString` + `read -rs`, never in files/CLI).
   - Quick start (`agent-sync start`, `--resume`), Delegation, Completion evidence & `review packet` / `review record`, Knowledge commands (`index`, `knowledge search/promote/put/accept`), Hub, and MCP config/install.
4. **Honest Supported-Today vs. Planned section:** Link `Docs/Roadmap.md` and state clearly that `claude` runner routes are active today while `agy` and `codex` headless runners are planned (`available: false`).

## Relevant files

- `README.md`
- `Docs/Architecture.md`
- `Docs/Roadmap.md`
- `src/agent_sync/cli.py`, `mcp_server.py`, `delegate.py`, `hooks.py`, `hub_web.py`

## Architectural constraints

- Every command, flag, tool name, and decision cited in `README.md` MUST match the actual codebase and `Docs/Architecture.md`.
- Do not fabricate benchmarks, unimplemented flags, or planned runners as working today.

## Allowed modifications

- `README.md`
- `Docs/Handoffs/TASK-054-rewrite-readme.md`

## Prohibited modifications

- All source, test, config, and other doc files. Do not commit or delegate further.

## Acceptance criteria

1. `README.md` clearly highlights the epistemic knowledge engine (anchors, FTS5 index, promotion, user-only acceptance), security-scoped delegation, Antigravity + Claude hooks, MCP tools, and web hub (including D32 prompt relay and live progress).
2. All setup, editable-install, key-setup, Windows/POSIX, and CLI examples are accurate against `cli.py` and `mcp_server.py`.
3. Supported today vs. planned (`agy`/`codex` runners) is stated honestly with a link to `Docs/Roadmap.md`.
4. Read `README.md` back after saving.

## Required tests

- None (documentation only). Verify any CLI commands/flags mentioned against `src/agent_sync/cli.py`.

## Stop conditions

- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-054-rewrite-readme.md`.
