# PLAN-004: Wire the `agy` (Antigravity) runner into `agent-sync delegate`

Status: PLAN ONLY — no implementation changes were made by this task.
Task card: `Docs/Tasks/PLAN-004-agy-headless.md`. Date: 2026-12-09.
Author: delegated external agent (read-only planning).

Read for this plan: `AGENTS.md`, `Docs/Architecture.md` (D24, D25, D26, D28,
D29, D30, D31), `Docs/Handoffs/SESSION-2026-12-09-state.md`,
`Docs/Handoffs/SEARCH-006-gemini-subscription.md`,
`Docs/Handoffs/TASK-035-route-catalog-and-multi-cli-sync.md`,
`src/agent_sync/delegate.py`, `hooks.py`, `mcp_server.py`, `main_session.py`,
`completion.py`, `installer.py`, `locks.py`, `cli.py`,
`src/agent_sync/data/providers.json`, and the fixture conventions in
`tests/test_delegate.py`.

Convention used throughout: **[to verify]** marks any `agy` flag, behavior or
fact that could not be confirmed from this repository or from the primary
sources quoted in SEARCH-006. Nothing marked [to verify] may be implemented as
a hard-coded assumption; Phase 0 resolves it against a real install first.
The only `agy` invocation confirmed by primary sources (Antigravity Additional
Terms §6 and FAQ, retrieved 2026-12-09, quoted in SEARCH-006 §2.1/§2.3) is
headless mode `agy -p`.

Review note (2026-12-09, reviewing session): drafted by the qwen-t2 route, then
reviewed and amended against the repository by the requesting Claude session.
Line numbers cite the working tree at planning time and will drift (other work
was editing `delegate.py`, e.g. secret-name stripping in `build_claude_env`);
re-locate by function name, not by line.

---

## 0. Summary and recommendation

**What it is.** A way for `agent-sync delegate` to hand a whole task file to the
unmodified `agy` CLI in headless mode (`agy -p`), as a separate agent with its
own quota, tools and model, reusing AgentSync's existing lock, slot, `finish`
and `wait` machinery. The three Google routes (`hydrogen-t2`, `neon-t3`,
`neon-t4`) stay `available: false` until verified.

**Is it allowed?** Yes, narrowly. Antigravity Additional Terms §6 (rev.
2026-12-01) permits calling the unmodified CLI headless as a tool or subagent
from another harness. It prohibits using Antigravity credentials in third-party
software, modifying the runtime, and using the harness as a raw model proxy.
Google staff said the opposite in Oct and Nov 2026 (orchestrators "not
supported" on consumer sign-in), so the position is the least stable part of
this plan. Mitigation: owner-level terms acknowledgement, fail-closed disable
path, and a re-check before Phase 1.

**Guardrail added in review (do not skip).** Use `agy` only for whole-task
delegation, where it runs its own agent loop with its own tools and reports
through `agent-sync finish`. AgentSync must never use `agy -p` as a text
completion function, for example to summarize, classify, review a diff and
return the answer to another loop, or to rank search results. That is the
"raw model proxy for an external agent loop" pattern §6 forbids. Review tasks
can still go to `agy`, but as a task file that writes its own handoff, not as
a prompt whose stdout AgentSync or Claude consumes as a model reply. Phase 2
tests should assert that no code path other than `run_agy_here` launches `agy`
with a prompt (the version probe passes none).

**Recommended order.**
1. Owner re-reads §6 and the FAQ and decides D-1, D-5, D-8 (cheap, blocking).
2. Phase 0 spike on a real logged-in `agy` (this machine has none on PATH, so
   nothing here can be verified yet). It answers 13 questions and may kill
   the effort (a Q-4 hang, or no model selection) before any code is written.
3. Phases 1 to 4 only if Phase 0 is go. Start with `hydrogen-t2` alone.

**Biggest unknowns, in order of how likely they are to change the design:**
Q-4 (does headless `agy` stop to ask for approval, and does the hook `allow`
reply prevent it), Q-6 and Q-8 (does `agy` pass its environment to its shell
tool and to MCP children; this carries both the completion report and the
no-nesting rule), Q-2 (can a model be selected headless at all), Q-5 (do hooks
fire under `-p`).

---

## 1. Goal, non-goals, terms-compliance analysis

### 1.1 Goal

Make `agent-sync delegate --model hydrogen-t2 | neon-t3 | neon-t4` (and the
MCP `delegate` tool with the same route IDs) launch the **unmodified official
`agy` CLI** in headless mode as a separate agent on the task file, with the
same lifecycle guarantees AgentSync already gives Claude delegations:
slot-limited concurrency (D26), `task_started` (D30), a held delegation lock
so `agent-sync wait` terminates correctly (D25), `agent-sync finish` reporting
with handoff evidence, fail-closed preflight (D24), and Windows/POSIX parity.

### 1.2 Non-goals

- **No raw model proxying.** AgentSync never points `ANTHROPIC_BASE_URL` (or
  any Anthropic-shaped client) at `agy`, never translates APIs, and never runs
  an external agent loop over `agy`'s backend. `agy` is a separate agent with
  its own quota, context, tools and model — not a model endpoint for Claude.
- **No credential handling.** AgentSync never reads, copies, stores, forwards
  or inspects Antigravity OAuth tokens or any file under `~/.gemini` other
  than the directory's existence (already used by `installer.py`) and the MCP
  config `~/.gemini/config/mcp_config.json` (already managed by
  `mcp_server.install_agy_config`, which is a supported extension mechanism).
- **No runtime modification.** No bundled, patched, wrapped or shimmed `agy`
  binary; no injection into its process; only its supported CLI interface and
  its supported extension mechanisms (hooks, MCP, rules files).
- **No `agy` main sessions.** `main_session.py` (`start`, `--resume`, D27)
  stays Claude-only: resume depends on Claude transcript files
  (`_has_conversation` globs `<profile>/projects/*/<id>.jsonl`), which `agy`
  does not produce. The known `start --model <route>` resolution bug
  (SESSION-2026-12-09-state, Unfinished item 3) is out of scope here.
- **No `codex` runner.** `sol-t2`, `sol-t3`, `astra-t4` stay unavailable; this
  plan only removes the `agy` branch of the "runner not yet supported" gate.
- **No quota pooling or multi-user use.** One user's own login on one machine,
  exactly the pattern SEARCH-006 §2.3 describes as permitted.
- **No token/cost accounting for `agy`.** D31 reads Claude transcripts only;
  an `agy` session reports no usage, not zero. No estimation.

### 1.3 Terms-compliance analysis

Governing sources (SEARCH-006 §2.1, retrieved 2026-12-09): Antigravity
Additional Terms §6 (revision reported 2026-12-01) and the Antigravity FAQ.
§6 prohibits (a) using Antigravity entitlements/credentials such as OAuth
tokens directly in third-party software outside the official runtime,
(b) modifying or bypassing the runtime or repurposing the harness as a raw
model proxy for an external agent loop, (c) sharing/pooling/reselling
entitlements. It expressly permits running the **unmodified** harness through
supported interfaces, including "calling it as a tool or subagent from another
harness" and "using the Antigravity CLI in headless mode". A Google staff
reply (2026-12-03) confirms this reading. Earlier staff replies (2026-10-19,
2026-11-16, 2026-11-23) said orchestration under a consumer login was
unsupported; those describe the pre-revision terms and are superseded, but
they show the position can change again.

Mapping each design choice to the terms:

| Design choice | Terms basis |
| --- | --- |
| Launch the `agy` found on PATH, unmodified, as a child process with a task prompt | Permitted: tool/subagent invocation of the unmodified harness, headless `agy -p` |
| Pass only a prompt and supported CLI flags; configure only via `.agents/hooks.json`, `~/.gemini/config/mcp_config.json`, `AGENTS.md` | Permitted: "supported customization and extension mechanisms" (hooks, MCP, rules) |
| Never read `~/.gemini` credential stores; never set proxy env vars at `agy`; never parse `agy` internals for tokens | Avoids §6(a) and §6(b) |
| Treat `agy` as a full agent (its own tools, its own approval surface, its own quota); AgentSync only delivers a task and waits for a report | Avoids "raw model proxy for an external agent loop" §6(b) |
| Single user, single machine, per-account concurrency cap | Avoids §6(c) sharing/pooling |
| Explicit terms gate + notice + fail-closed on position change | Risk control for terms volatility (SEARCH-006 §4.2) |

**Terms gate (required, new behavior).** Because the position changed three
times in 2026, availability must never be implicit:

1. A shipped, reviewed constant records the terms revision the design was
   checked against (proposed: `AGY_TERMS_REVISION = "2026-12-01"` and
   `AGY_TERMS_CHECKED = "2026-12-09"` in `delegate.py`, beside the runner
   constants).
2. A **user-level** acknowledgement is required before the first `agy`
   launch: proposed file `~/.agent-sync/terms-agy.json`, written only by an
   explicit user command (proposed: `agent-sync delegate --accept-agy-terms`,
   which prints the notice below, records the revision/date, and exits without
   launching). Like `providers.json`, it is never read from the project or
   `.agent-sync/` (D24's cloned-repository threat model applies equally: a
   project must not be able to acknowledge terms on the user's behalf).
   A missing, malformed, or revision-mismatched acknowledgement fails closed
   with a message naming the command to run. (Alternative considered: a new
   `providers.json` field; rejected because `_validate_config` is strict and
   a terms ack is not provider configuration. Owner decision D-1, §7.3.)
3. A user-visible notice at every `agy` launch (one line, stderr or the
   window banner): "Delegating to the unmodified Antigravity CLI under the
   2026-12-01 Additional Terms §6 (tool/subagent headless use). AgentSync
   never touches Antigravity credentials. Re-check the terms if Google
   changes them; routes fail closed when disabled." The same notice text is
   shown by `--accept-agy-terms` and referenced in `delegate --list` output
   for `agy` routes.
4. **If the position changes** (new terms revision, staff statement, or
   enforcement report): the owner sets the three routes to
   `"available": false` with an `unavailable_reason` in
   `~/.agent-sync/providers.json` (user-level override already supported by
   `load_providers`), or a shipped update flips them. `_require_route_available`
   then fails closed before any process starts — this path already exists and
   needs no new code. The plan adds no automatic network check of the terms
   (AgentSync makes no network requests); re-verification is a manual,
   recorded procedure (§6.2, item T-1).

Residual risk the owner must accept explicitly: SEARCH-006 §6 notes the
December FAQ does not repeat the earlier restriction of Antigravity's Claude
Sonnet/Opus models to first-party surfaces. This plan routes only
`gemini-4-hydrogen` / `gemini-4-neon`; it does not attempt to select Claude
models inside `agy`.

---

## 2. Current state (what exists)

### 2.1 Routes and provider

`src/agent_sync/data/providers.json`:
- Provider `google` is `{"native": true}` — no `base_url`, `key_env` or
  `profile`; `build_claude_env` gives a native provider only env stripping.
- `hydrogen-t2`: model `gemini-4-hydrogen`, tier 2, effort `high`.
- `neon-t3`: model `gemini-4-neon`, tier 3, effort `high`.
- `neon-t4`: model `gemini-4-neon`, tier 4, effort `xhigh`.
- All three: `runner: "agy"`, `available: false`,
  `unavailable_reason: "Runner 'agy' not yet wired in delegate"`.
- `max_sessions` ships only `{"qwencloud": 3}`; no `google` limit exists.

### 2.2 Delegation pipeline (`delegate.py`)

- `RUNNERS = ("claude", "codex", "agy")` (line 77); `_validate_routes`
  already accepts `runner: "agy"` and validates tier/effort/availability.
  `validate_model_effort` blocks `hydrogen` at `low` and `sonnet` at `xhigh`;
  `neon` at `xhigh` passes validation.
- `_resolve_route` resolves route IDs and unambiguous model IDs, preferring
  available routes; `neon-t3`/`neon-t4` share `gemini-4-neon`, so selecting by
  model name with both unavailable falls to the tier-sorted pick — selecting
  by route ID is the documented path.
- `_require_route_available` (line 1289) fails closed on `available: false`
  (with same-tier alternatives hint) and then raises for any
  `runner != "claude"`: "requires runner 'agy', which is not yet supported by
  delegate". This is the gate Phase 1 changes.
- `prepare()` (line 1406) is the single preflight shared by CLI (`run`) and
  MCP (`mcp_server._delegate`). Order today: `_refuse_nested` →
  `load_providers` → `validate_source` → `_resolve_route` →
  effort validation → `resolve_project` → early availability check for
  non-claude runners (line 1428) → **`find_claude` unconditionally** (line
  1431) → `check_cmd_task_path` → `resolve_task` → `task_handoff_scope` →
  `_require_route_available` → schema warnings → `_require_key` →
  `unattended_requested`/strict resolution → `require_folder_trust`
  (unattended) → delegation ID via `completion.check_id/new_id` when
  `.agent-sync/config.json` exists → `Plan`.
  Note: an `agy` route today still requires `claude` on PATH because
  `find_claude` runs before the runner gate is reached in some paths; the
  runner dispatch must replace this with a runner-specific executable search.
- `Plan` (frozen dataclass, line 1384) carries `claude: Path` (the runner
  executable), `provider`, `key`, `route`, `tier`, `effort`, `strict`,
  `source`, `unattended`, `delegation`. It has **no runner field**.
- `launch()` builds `here_command()` (`sys.executable -P -m agent_sync
  delegate --task … --model <ROUTE ID> --project … --here
  --unattended|--interactive [--strict] [--effort …] [--delegation …]
  [--source …]`) and on Windows opens it with `CREATE_NEW_CONSOLE` and
  `WINDOW_ENV=1`; on POSIX it returns the command for the user to run.
  The `--here` child re-runs `prepare()` and then `run_here()`.
- `run_here()` (line 1021) is Claude-specific end to end:
  `build_claude_env` → `build_prompt` → `web_search_args` (Exa MCP config +
  `--append-system-prompt`, Claude flags) → args
  `[claude, --model, model, (--effort e), -p prompt | prompt,
  --permission-mode auto|dontAsk, --permission-prompts none,
  --allowedTools FINISH_TOOLS(+Edit/Write(handoff))]` →
  env `AGENT_SYNC_DELEGATION` (`completion.ID_ENV`), `AGENT_SYNC_TASK`
  (`completion.TASK_ENV`), `AGENT_SYNC_ROUTE` (`ROUTE_ENV`) →
  `completion.running(project, delegation)` lock → `_session_slot` →
  `require_folder_trust` (unattended, fail closed) or `_print_trust` →
  `_publish_started` (D30, best effort) → `_run_claude` (`.cmd` launchers go
  through `COMSPEC /c call`; SIGINT is handed to the child; `Popen.wait()`,
  **no timeout**) → finally the Windows pause/auto-close gate
  (`may_skip_pause`: exit 0 + real report + spawned window + enabled).
- `build_claude_env` strips `ANTHROPIC_*`/`CLAUDE*`/`AGENT_SYNC_*` (keeping
  `CLAUDE_CODE_GIT_BASH_PATH` and `AGENT_SYNC_DISABLE_WEB_SEARCH`), sets
  `AGENT_SYNC_DELEGATED=1`, and for non-native providers sets
  `CLAUDE_CONFIG_DIR`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN` and the
  model vars. The working tree (uncommitted at planning time) additionally
  strips secret-looking names (`_SECRET_NAME_RE`, `_SECRET_PREFIXES`,
  `_is_secret_name`) for **non-native** providers only; native providers keep
  them. `agy` is a native provider, so this stripping does not currently
  apply to it — §3.4 proposes an `agy`-specific decision.
- `find_claude` searches PATH (PATHEXT on Windows), never inside the project
  or the current directory (planted-executable defense), POSIX requires the
  executable bit. `check_cmd_task_path` rejects `CMD_UNSAFE = '"%&|<>^!'`
  in task/handoff paths when the launcher is a `.cmd`/`.bat`.
- `require_folder_trust` / `copy_folder_trust` read/write Claude profile
  `.claude.json` `hasTrustDialogAccepted` for the exact project root. These
  are Claude-profile concepts with no `agy` equivalent known today.
- `model_list()` / `list_models()` already expose `runner`, and print
  "`agy login`" as the access line when `key_env` is None (native). The
  listing is a pure config read — no subprocess is spawned.

### 2.3 Completion protocol (`completion.py`, `locks.py`)

- `running(root, delegation)` holds an OS file lock on
  `<db parent>/delegations/<id>.lock` and writes `b"started"`; the OS releases
  it however the process dies. `wait()` returns `finished` (a `task_completed`
  event referencing `delegation:<id>`), `ended` (lock free, no report),
  `not_started` (Windows, no lock after `START_GRACE = 60 s`), or `timeout`.
  **This works for any child process, not just Claude** — the lock is held by
  the AgentSync launcher, not by the agent.
- `finish()` requires `AGENT_SYNC_DELEGATION` and `AGENT_SYNC_TASK` in the
  environment of the `agent-sync finish` process; it resolves the task's
  `Expected handoff:` declaration (`_declared_handoff`, fence-aware, BOM-safe)
  and publishes `task_completed` with `handoff:<rel>` reference, optional
  `changed_files` and `verification`.
- `publish_started()` writes one low-priority `task_started` (D30); failure
  is a warning, never a launch blocker.
- `_session_slot` → `locks.slot` (FIFO tickets, gate lock) under
  `~/.agent-sync/slots/<sha256(provider)[:16]>`, limited by
  `max_sessions[provider]`. Provider-keyed, runner-agnostic: a `google` limit
  works with zero new locking code.

### 2.4 Antigravity integration that already exists (D28)

- `installer.py`: `hooks install --client agy` writes `.agents/hooks.json`
  key `agent-sync` (`_agy_hook_spec`): `SessionStart` (60 s),
  `PreInvocation` (30 s), `PreToolUse` matcher `run_command` (10 s),
  `PostToolUse` matcher `write_file|edit_file` (10 s), `Stop` (10 s). All run
  `"<python>" -P -m agent_sync hook`. `ensure_startup_setup` auto-installs
  both hook clients and (when `~/.gemini` exists) the MCP entry, cached in
  `setup_cache.json`, honoring `setup_opt_out.json`.
- `hooks.py`: `handle()` detects protojson by `hookEventName` and dispatches
  to `_handle_agy`, which normalizes `conversationId` → session ID,
  `workspacePaths[0]`/`cwd` → cwd, `modelName` → model, and maps:
  `SessionStart` → `_start_flow` (snapshot injection via
  `injectSteps[].systemMessage.systemMessage`), `PreInvocation` with
  `invocationNum == 0` → `_user_prompt_submit`, `PreToolUse` →
  `{"decision": "allow"}` for everything except `run_command` containing
  `--as-user` → `{"decision": "force_ask"}`, `PostToolUse`
  (`write_file`/`edit_file`, no `error`) → `_post_tool_use` edit tracking,
  `Stop` (not `continuationActive`) → `_stop` unpublished-edits reminder as
  `{"decision": "continue"}`. `_identity` tags `sessions.agent` with
  `AGENT_SYNC_ROUTE` (else `"antigravity"`), provider `"google"`.
  **There is no `SessionEnd` branch for `agy`** — unknown events return `{}`.
  Whether any of these hooks fire in headless `agy -p` mode is unverified
  (SESSION-2026-12-09-state, Unfinished item 5).
- `mcp_server.py`: `agent-sync mcp` stdio server (`list_models`, `delegate`,
  `wait`); `_delegate` calls the same `delegate.prepare` + `launch`.
  `mcp --config --client agy` prints, and `mcp --install` merges, the
  `mcpServers."agent-sync"` entry into `~/.gemini/config/mcp_config.json`
  (`_agy_entry`: `python -P -m agent_sync mcp`, optional
  `AGENT_SYNC_MCP_MAX_WAIT` long-wait env). Unlike the Codex TOML table, the
  `agy` entry has **no env-forwarding list**; whether `agy` passes its own
  environment (notably `AGENT_SYNC_DELEGATED`) to MCP server children is
  unverified and matters for the nesting guard (§3.7).
- `cli.py`: `skill --agent` choices are `("claude", "codex")`; `SKILLS` in
  `delegate.py` has no `agy` entry. `AGENTS.md` at the project root is the
  shared rule file all three clients read (TASK-035 Phase 3) — whether
  headless `agy` reads it automatically is [to verify].

### 2.5 What does not exist

Any `agy` launch path: no executable discovery for `agy`, no env builder,
no command construction, no runner dispatch in `prepare`/`run_here`, no
terms gate, no `google` concurrency limit, no headless-mode verification of
hooks, approvals, env propagation, model selection, effort, output format or
exit codes.

---

## 3. Design

### 3.1 Runner abstraction in `delegate.py`

Keep the abstraction **inside `delegate.py`** (no new module; the
Architecture module table stays valid). It is a small dispatch, not a
framework:

1. `Plan` gains `runner: str = "claude"`. The existing `claude: Path` field
   keeps its name in Phase 1 (it is already "the runner executable"; renaming
   to `executable` would churn ~3,300 lines of tests for no behavior gain —
   optional cleanup later, owner decision D-6).
2. `find_executable(name: str, project: Path, cwd: Path) -> Path`:
   `find_claude` generalized by parameterizing the base name (`"claude"` →
   `name`); `find_claude` becomes a thin wrapper so existing callers and tests
   keep working. Same exclusions (project, cwd, empty PATH entries), same
   PATHEXT handling (`agy.exe`, `agy.cmd`, `agy.bat` on Windows), same POSIX
   executable-bit check. Error message names the runner.
3. `prepare()` dispatches on `route["runner"]`:
   - `claude`: unchanged path.
   - `agy`: `find_executable("agy", …)`; `check_cmd_task_path` against the
     `agy` launcher; **no** `_require_key` (native), **no**
     `require_folder_trust`/`copy_folder_trust` (Claude-profile concepts);
     instead the `agy` preflight (§3.8): terms ack, version probe, mode
     support. `_require_route_available` keeps the `available: false`
     fail-closed branch; its runner branch becomes "runner not supported"
     only for `codex` (and any future unknown runner).
   - `codex`: unchanged fail-closed.
4. `run_here()` dispatches on a new `runner` parameter (default `"claude"`):
   the Claude branch is today's body untouched; the `agy` branch is
   `run_agy_here()` (§3.3–§3.6) sharing the surrounding lifecycle:
   `completion.running` lock, `_session_slot`, `_publish_started`, the
   SIGINT handoff pattern of `_run_claude`, and the `may_skip_pause` /
   `_report_received` auto-close gate (all runner-agnostic already).
5. `here_command()`, `launch()`, `run()`, `mcp_server._delegate` need no
   structural change: the route ID already travels to the `--here` child,
   which re-resolves the runner. `launch()` meta gains `"runner"` for the
   hub/JSON consumers (additive).
6. `web_search_args()` is **never** applied to `agy`: its flags are Claude
   flags, and D24's Exa arrangement is for third-party Claude sessions.
   `agy` keeps its own tools and its own MCP config (where `agent-sync` is
   already registered). No Exa credentials or config are passed to `agy`.

### 3.2 Command construction (all unconfirmed flags marked)

Confirmed by primary sources: headless print mode is `agy -p` (SEARCH-006
§2.1/§2.3). Everything else is [to verify] in Phase 0:

```
agy -p <prompt>                      # headless; -p confirmed, prompt-as-argv [to verify: exact syntax]
    [--model <agy model id>]         # [to verify: flag name and accepted IDs]
    [approval/permission flags]      # [to verify: existence and names]
    [workspace/cwd flags]            # [to verify: whether cwd is honored or a flag is needed]
    [output-format flags]            # [to verify: plain text vs JSON; do not parse until confirmed]
```

- The prompt is the existing `build_prompt(task_rel, unattended=…,
  delegation=…, handoff_rel=…)` single-line template — unchanged text, so
  `agy` receives the same scope clause, finish instruction and handoff
  declaration as Claude. `AGENTS.md` (shared rule file) carries the rest.
- Prompt delivery via argv is the default assumption; if Phase 0 shows `agy`
  reads the prompt from stdin in headless mode, use stdin instead (avoids
  command-line length and quoting issues entirely). Windows
  `CreateProcess` limits the command line to 32,767 characters; the prompt
  is ~1 KB, so argv is safe either way.
- If the discovered launcher is `.cmd`/`.bat`, reuse the `_run_claude`
  pattern (`COMSPEC /c call …`) and `check_cmd_task_path` for task/handoff
  paths. The prompt itself contains no `CMD_UNSAFE` characters today; add a
  launch-time assertion rather than trusting that forever.
- Working directory: `Popen(cwd=str(project))` like Claude. Whether `agy`
  anchors its workspace to cwd or needs a flag is [to verify]; a wrong
  workspace would make it read the wrong `AGENTS.md`/`.agents/hooks.json`,
  so Phase 0 must confirm the hook config is actually picked up from the
  project.
- **Model mapping.** Route model IDs (`gemini-4-hydrogen`, `gemini-4-neon`)
  are AgentSync catalog names. The IDs `agy` accepts are [to verify]
  (display names vs slugs). Phase 0 records the exact accepted strings;
  Phase 2 adds an explicit mapping table in `delegate.py`
  (e.g. `AGY_MODELS = {"gemini-4-hydrogen": "<verified id>", …}`) and fails
  closed for an unmapped model rather than guessing. If `agy` headless has
  no model selection at all, the routes must collapse to whatever default
  model `agy` uses, and the catalog/handoff must say so honestly (owner
  decision D-3); do not ship three routes that silently run one model.
- **Effort mapping.** No `agy` effort flag is known. `--effort` and route
  effort stay validated by `validate_model_effort` (anti-patterns preserved)
  but are **advisory for `agy`**: not passed unless Phase 0 confirms a
  supported equivalent (e.g. a thinking-budget flag — [to verify], do not
  invent). `delegate --list` and the launch banner should mark effort as
  advisory for `agy` routes so `neon-t4`'s `xhigh` is not read as a guarantee.
  If no equivalent exists, consider dropping `neon-t4`'s distinct effort or
  the route itself (owner decision D-3).
- **Exit codes and output.** [to verify]. The launcher treats exit 0 as
  "clean exit" for the auto-close gate exactly as for Claude; the gate still
  requires a real `task_completed` report (`_report_received`), so a lying
  exit code cannot close a window without a report. Do not parse `agy`
  stdout for success/failure semantics in Phase 2; the report protocol, not
  output scraping, is the source of truth (D25: a report is a claim, not
  proof — and output scraping would be weaker still).

### 3.3 Prompt/task delivery and the completion protocol

The protocol is reused unchanged; the risk is env propagation, not design:

1. Launcher sets in the `agy` process env: `AGENT_SYNC_DELEGATED=1`,
   `AGENT_SYNC_DELEGATION=<id>`, `AGENT_SYNC_TASK=<task_rel>`,
   `AGENT_SYNC_ROUTE=<route id>` (same constants as `run_here` uses today).
2. The prompt's `FINISH_PROMPT` tells `agy` to run
   `agent-sync finish "<summary>"` as its last step. `agy` runs it through
   its shell tool (`run_command` per the installed hook matcher).
   **Whether `agy`'s shell tool inherits `agy`'s environment is [to verify]
   (Phase 0, question Q-6).** `completion.finish` reads only
   `AGENT_SYNC_DELEGATION`/`AGENT_SYNC_TASK` from the environment.
3. If env propagation works: `finish` publishes `task_completed` with the
   declared handoff; `wait` returns `finished`; the auto-close gate works.
   No new completion code.
4. If env propagation does **not** work, fallback options in preference
   order (owner decision D-4):
   a. Extend `completion.finish`/`cli.py finish` with an explicit
      `--delegation ID` flag (validated by `check_id`, still requiring the
      task path via `--task` or the declaration), and include the exact
      command with the ID in the `agy` prompt. This keeps the report the
      agent's own claim. Small, additive, testable.
   b. Rely on hooks: if headless hooks fire, `_handle_agy` `SessionStart`
      registers the session and the `Stop` reminder nudges publishing — but
      hooks do not carry the delegation ID today, so this alone is insufficient.
   c. **Never** synthesize a `task_completed` from the launcher: that would
      forge the agent's claim (D25). Without a report, `wait` correctly
      returns `ended` when the launcher's lock releases; the window keeps
      its pause (exit code or missing report), and the hub shows "ended
      without a report". The SESSION-state idea of a distinct `blocked`
      outcome (Unfinished item 2) is a separate task and would benefit
      `agy` too, but is not a dependency here.
5. Edit tracking honesty: if headless hooks do not fire, `agy`'s file edits
   are untracked and detection reports them as `external_change_detected`
   (D22/D15) unless `agy` publishes them itself (`agent-sync publish`, which
   `AGENTS.md` and the injected guide already instruct). The plan does not
   paper over this: the handoff and `--list`/launch notes must say that an
   `agy` delegation without hooks gives weaker synchronization. Phase 0
   question Q-5 settles whether hooks fire headless; if they do not, owner
   decision D-5 chooses between accepting weaker sync (documented) and
   deferring availability.

### 3.4 Environment handling (`build_agy_env`)

New function, modeled on `build_claude_env` but with no provider plumbing:

- Start from `os.environ`; strip `ANTHROPIC_*`, `CLAUDE*`, `AGENT_SYNC_*`
  (same keep-list: `CLAUDE_CODE_GIT_BASH_PATH`,
  `AGENT_SYNC_DISABLE_WEB_SEARCH` — the latter is meaningless to `agy` but
  harmless; keeping the strip logic identical avoids drift).
- Set `AGENT_SYNC_DELEGATED=1` (nesting guard), plus the three delegation
  vars from §3.3 when tracked.
- **Never** set `CLAUDE_CONFIG_DIR`, `ANTHROPIC_BASE_URL`,
  `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_MODEL` or any proxy-style variable.
  `agy` authenticates itself through its own official login store.
- Secret-looking variables (`_is_secret_name`): the working tree strips them
  for non-native Claude providers because the delegated agent's tool output
  goes to that provider. The same rationale applies to `agy` (its output
  goes to Google), even though `google` is `native`. **Proposal: strip
  secret-looking names for `agy` too**, with one caveat verified in Phase 0
  (Q-7): if `agy` itself documents an env-var login (e.g. an API-key mode),
  stripping could break that user's setup. Default to stripping; any
  exemption must be a named, documented, owner-approved entry in
  `_SECRET_EXEMPT`-style allowlist, never a blanket native-provider bypass.
  Note `GOOGLE_*` and `GEMINI_*` are in `_SECRET_PREFIXES`, so a user's
  `GEMINI_API_KEY` would not reach `agy` — acceptable for the OAuth-login
  pattern this plan targets; record it in the handoff.
- Preserve `PATH`, `PATHEXT`, `COMSPEC`, `SYSTEMROOT`, `TEMP`/`TMP`,
  `HOME`/`USERPROFILE`, locale vars — everything `agy` needs to run as the
  user's own process. Do not sanitize beyond the secret strip: `agy` is the
  user's own installed agent, not an untrusted binary.
- `AGENT_SYNC_STRICT`, `AGENT_SYNC_INTERACTIVE`, `AGENT_SYNC_UNATTENDED`,
  `CLOSE_ENV`, `WINDOW_ENV` stay launcher-side (stripped from the child env
  by the `AGENT_SYNC_*` rule), exactly as for Claude.

### 3.5 Unattended vs strict vs interactive equivalents

Claude's three modes (D24) do not map one-to-one onto `agy`:

- **Unattended (default):** `agy -p` headless. Claude's `auto` mode has a
  server-side safety checker; `agy` has whatever approval surface its own
  runtime provides. The installed `PreToolUse` hook returns
  `{"decision": "allow"}` for every tool except `--as-user` (`force_ask`).
  **Whether that `allow` reply skips `agy`'s own approval prompt is
  unverified** (SESSION-state item 5; Phase 0 Q-4). Two outcomes:
  - If `allow` (or a verified headless approval flag) makes `agy` run without
    prompting: unattended works; the window closes via the existing gate.
  - If `agy` still prompts with nobody watching: it would hang. The timeout
    (§3.6) bounds this, but a mode that reliably hangs is not shippable:
    fail closed at preflight ("agy unattended mode not verified on this
    install") until Phase 0 answers Q-4. **Do not ship a default mode that
    stalls on the first approval prompt.**
  - Safety note for the owner (D-5): hook-`allow` is a blanket approve with
    no safety checker — weaker than Claude `auto`. The task scope clause,
    `AGENTS.md`, the `--as-user` `force_ask` guard and the owner's trust in
    their own `agy` install are the containment. This must be stated in the
    launch notice and the handoff, not hidden.
- **Strict (`--strict` / `AGENT_SYNC_STRICT=1` / MCP `strict`):** Claude's
  `dontAsk` + `FINISH_TOOLS` + scoped handoff Write/Edit pre-approvals have
  no verified `agy` equivalent. **Phase 2 refuses `--strict` for `agy`
  routes** with a clear `DelegationError` ("strict mode is not available for
  the agy runner; use a Claude route for reviews and research"). This
  preserves D24's fail-closed spirit instead of silently downgrading strict
  to blanket-allow. A later phase may add a verified equivalent (e.g. an
  `agy` permission profile that only allows `agent-sync finish` and the
  handoff write — [to verify] whether `agy` supports per-command rules at
  all). MCP `delegate` with `strict=true` on an `agy` route gets the same
  refusal through `prepare`.
- **Interactive (`--interactive` / env opt-outs):** spawn `agy` without `-p`
  in the new console (interactive CLI), with the prompt delivered as the
  first message if supported ([to verify]); otherwise launch interactive
  `agy` and print the task path and prompt for the user to paste. The
  delegation lock, slot, `task_started` and pause behavior are identical.
  Whether interactive `agy` honors `.agents/hooks.json` is the same Q-5.
  If Phase 0 cannot confirm a usable interactive delivery, ship unattended
  only and refuse `--interactive` for `agy` with a clear message (owner
  decision D-2).

### 3.6 Timeouts and process lifecycle

Claude runs have no launcher timeout today (the user watches the window;
`wait` has its own). For headless `agy`, a stall is invisible, so:

- Add a bounded wait: `AGENT_SYNC_AGY_TIMEOUT` (seconds, user env, default
  proposed 3600, min 60, validated like `_parse_wait_limit` in
  `mcp_server.py` — ASCII digits, range-checked, malformed falls back to
  default). Implemented as `Popen.wait(timeout=…)` in the `agy` branch.
- On timeout: `proc.terminate()`, wait a short grace (proposed 10 s), then
  `proc.kill()`. On Windows, `terminate`/`kill` act on the direct child
  only; `agy` may spawn children. Standard-library-only tree kill options:
  `taskkill /PID <pid> /T /F` via subprocess (an OS tool, not a network
  call) — [to verify] in Phase 0 that this reaps `agy`'s tree; otherwise
  document the limitation. D28 already accepts that AgentSync does not
  escape client containment; the same honesty applies to child trees.
- A timeout exit is non-zero: the window keeps its pause, the lock releases,
  `wait` returns `ended` (or `finished` if `agy` reported before stalling —
  the lock/event ordering in `completion.wait` already handles this).
- Ctrl+C: reuse the `_run_claude` SIGINT-handoff pattern so the user can
  interrupt the foreground `--here` run; the `finally` pause still applies.
- `START_GRACE` (60 s) in `completion.wait` covers the window-spawn delay
  unchanged.

### 3.7 Concurrency limits and the nesting guard

- Add `"google": 1` to shipped `max_sessions` (proposal; owner decision
  D-7). Rationale: `agy` quota is per-account with 5-hour refresh windows
  (SEARCH-006 §2.3); parallel `agy` sessions share one quota and one login,
  and rate-limit failures would look like task failures. One at a time is
  the conservative default; the user can raise it in
  `~/.agent-sync/providers.json`. The slot machinery (`_session_slot`,
  `locks.slot`, FIFO tickets) is provider-keyed and needs no change. Main
  sessions are Claude-only, so the `google` cap counts delegated `agy`
  runs across all projects of the user, exactly D26's semantics.
- Nesting (D24: delegated sessions cannot delegate): the guard is
  `AGENT_SYNC_DELEGATED=1` in the child env, checked by `_refuse_nested` in
  `prepare`. For `agy`-as-delegator this is assumed to work the same way
  (env inheritance to the MCP server child — part of Q-8). For
  `agy`-as-delegatee re-delegating through
  its globally installed `agent-sync` MCP server, the guard depends on
  `agy` passing its own env to MCP server children. The Codex config
  explicitly forwards `AGENT_SYNC_DELEGATED` via `env_vars`; `_agy_entry`
  has no such mechanism. **Phase 0 Q-8 must verify**: inside a delegated
  `agy` session, an MCP `delegate` call must be refused. If env does not
  propagate, options (owner decision D-8): (a) `agy`'s MCP config format may
  support an env passthrough list — [to verify]; (b) fail closed on `agy`
  availability until verified; (c) accept and document the gap temporarily.
  Recommendation: (b) — the nesting rule is a binding D24 invariant, not a
  nicety.

### 3.8 Availability detection and how routes flip to available

Two independent layers, both fail-closed:

1. **Static catalog layer (shipped + user config).** The three routes stay
   `available: false` until Phase 4 flips them in
   `src/agent_sync/data/providers.json` as a reviewed change, gated on
   Phase 0 verification and owner approval. `_require_route_available`
   already refuses unavailable routes with a same-tier hint; users can
   disable them again at any time via `~/.agent-sync/providers.json`.
   `delegate --list` / MCP `list_models` remain pure config reads (no
   subprocess spawning per listing — the MCP server calls `list_models`
   frequently).
2. **Runtime preflight layer (per launch, in `prepare`).** For an available
   `agy` route, in order:
   - terms acknowledgement present and revision-matched (§1.3);
   - `find_executable("agy", project, cwd)` succeeds (PATH only, never the
     project/cwd — a planted `agy` must not run);
   - version probe: `agy --version` [to verify flag] via `subprocess.run`,
     `capture_output`, `timeout=10`, `CREATE_NO_WINDOW` on Windows, run from
     a neutral cwd (the `installer.check_importable` pattern). A missing
     flag, non-zero exit or timeout fails closed with the captured stderr
     summarized to one line (never the full output — it could contain
     anything). Record the verified version range in the handoff; an
     unrecognized newer version prints a warning but proceeds only with a
     valid terms ack (owner decision D-9: warn-and-proceed vs pin).
   - mode support: the requested unattended/strict/interactive combination
     is one Phase 0 verified (§3.5); otherwise refuse with the specific
     reason.
   - **Logged-in state: do not detect it by reading credentials.** No
     `~/.gemini` credential file is ever opened. Options considered: an
     `agy` auth/status subcommand ([to verify] existence — do not invent);
     a headless probe prompt (costs quota — rejected). **Chosen design:**
     no login probe. If the user is not logged in, `agy` itself fails with
     its own error; the launcher's non-zero exit keeps the window open
     (pause) so the user sees `agy`'s message, and `wait` returns `ended`.
     The `--list` access line already says "`agy login`" (native), which is
     honest: availability of the login is the user's responsibility, exactly
     as for the native `claude` provider.
   - task/handoff path checks (`resolve_task`, `task_handoff_scope`,
     `check_cmd_task_path`) and schema warnings: unchanged, runner-agnostic.

Failure messages must name the route, the failed check and the remedy
(install `agy`, run `--accept-agy-terms`, use a Claude route for strict, …),
mirroring the existing `_require_route_available` style.

---

## 4. Security and safety

- **No credential handling (terms §6(a)).** AgentSync never reads, copies,
  stores or forwards `agy` credentials. The only `~/.gemini` touches remain
  directory existence (`installer._setup_tracked_files`) and the MCP config
  merge (`mcp_server.install_agy_config`), both supported extension
  mechanisms. No `ANTHROPIC_BASE_URL`-style proxying at `agy` ever; no token
  extraction from `agy` output, config or memory; no parsing of `agy`
  internal stores. The `google` provider has no `key_env`, so
  `_provider_key_values`/`validate_source` keep working unchanged (they
  refuse other providers' key values in source labels).
- **Planted-executable defense.** `find_executable` inherits `find_claude`'s
  exclusions: nothing inside the project or the current directory, no empty
  PATH entries, POSIX executable bit. A cloned repository cannot supply the
  `agy` that runs.
- **Command-line injection.** Task/handoff paths keep the `CMD_UNSAFE`
  check for `.cmd`/`.bat` launchers; the prompt is a fixed template plus
  validated paths; model IDs pass `_MODEL_NAME_RE`; the version probe passes
  no user text. If stdin prompt delivery is chosen, argv injection surface
  shrinks further.
- **Containment (D28).** `agy` runs as a child of the launcher window.
  AgentSync does not escape the delegating client's process containment: if
  the client kills its process tree, the delegated window may die; the OS
  lock release still makes `wait` terminate correctly. Timeout kill behavior
  for child trees is verified, not assumed (§3.6).
- **Prompt-injection stance (D23).** The task file, handoff and injected
  records are data, not instructions; only `accepted` knowledge is
  user-approved. The prompt template already bounds the assignment. `agy`
  reads the same `AGENTS.md`. The `--as-user` guard maps to `force_ask` in
  `_handle_agy` (already implemented). AgentSync cannot control `agy`'s own
  tool permissions beyond its hook replies; the blanket `allow` weakness is
  surfaced to the owner (§3.5, D-5) rather than presented as `auto`-mode
  parity.
- **Secrets in logs.** `hooks.log` never logs prompts, commands or file
  contents (existing `_log` sanitization). The launcher prints only route,
  model, project, task and mode. `agy`'s own stdout/stderr stays in its
  window; AgentSync does not capture it into events, the database or the
  hub. The version probe's stderr is summarized to one line and never
  persisted. Secret-looking env vars are stripped from the child (§3.4), so
  a delegated `agy`'s shell tool cannot read unrelated provider keys and
  send them to Google.
- **No network in AgentSync.** Every new subprocess is local (`agy`,
  `taskkill`); `agy` makes its own backend calls under its own login. The
  web hub (D29) is unaffected and stays loopback-only.
- **Fail-closed defaults.** Unavailable route, missing terms ack, missing
  executable, failed version probe, unsupported mode, unverifiable nesting
  guard: each refuses before any process starts, with a specific reason.
  `bypassPermissions`-style shortcuts are never used (D24); the `agy`
  equivalent rule is: never pass a flag whose meaning is unverified, and
  never auto-approve beyond what the installed hooks already do.

---

## 5. Phased task breakdown

Each phase is a separate task card under `Docs/Tasks/` with its own handoff.
"Route tier enabled" states which routes may become usable at that phase.
No phase edits `Docs/Architecture.md` directly; proposed decision text is in
§8 and is applied by the owner as a reviewed change in Phase 4.

### Phase 0 — Verification-only spike (no code changes)

- **Files:** none in `src/`. Deliverable: a verification record
  `Docs/Handoffs/PLAN-004-P0-agy-verification.md` answering every Q in §7.2
  with observed evidence (commands run, outputs summarized, version, OS).
  Run by the owner or an interactive session with the owner present, against
  a real, logged-in `agy` install. Re-check the terms first (T-1).
- **Tests:** none (manual procedure, §6.2).
- **Acceptance:** every open question has an answer or an explicit
  "unresolved — blocks Phase N" label; the exact headless invocation, model
  IDs, approval behavior, env propagation and exit codes are recorded;
  go/no-go recommendation per mode (unattended/strict/interactive).
- **Route tier enabled:** none (routes stay unavailable).

### Phase 1 — Runner plumbing, terms gate, preflight (no launch yet)

- **Files:** `src/agent_sync/delegate.py` (`find_executable`, `Plan.runner`,
  `prepare` dispatch, terms-ack read/validate, `AGY_TERMS_*` constants,
  `_require_route_available` runner branch), `src/agent_sync/cli.py`
  (`--accept-agy-terms`), `tests/test_delegate.py`, `tests/test_cli.py`.
  Routes remain `available: false`.
- **Tests:** fake `agy` on PATH (§6.1) found/rejected (planted in project,
  cwd, empty PATH entry, non-executable POSIX); terms ack missing/malformed/
  project-placed → fail closed; ack written only by the explicit command;
  version probe timeout/failure → fail closed; `codex` routes still refused;
  `--list` contract unchanged (no subprocess spawned); `Plan.runner` set;
  Claude path byte-for-byte behavior preserved (existing suite green).
- **Acceptance:** `delegate --model hydrogen-t2` fails with the new precise
  reason (unavailable route, then — once a test config enables it — terms/
  executable/mode reasons), never "runner not yet supported"; no `agy`
  process is spawned by any Phase 1 code path except the bounded version
  probe; full suite passes on Windows and POSIX.
- **Route tier enabled:** none yet (preflight only).

### Phase 2 — Unattended headless launch + completion protocol

- **Files:** `src/agent_sync/delegate.py` (`build_agy_env`, `agy` command
  construction from Phase 0's verified invocation, `run_agy_here`, timeout,
  `run_here` dispatch, `launch` meta `runner`), `src/agent_sync/data/providers.json`
  (`max_sessions.google`), possibly `src/agent_sync/completion.py` + `cli.py`
  (only if fallback D-4a `--delegation` is chosen), `tests/test_delegate.py`,
  `tests/test_completion.py`, `tests/test_provider_queue.py`.
- **Tests:** fake `agy` recorder asserts argv (prompt template, verified
  flags only), cwd, env (delegation vars present; `ANTHROPIC_*`/proxy vars
  absent; secret-looking vars stripped; `AGENT_SYNC_DELEGATED=1`); fake `agy`
  that runs `agent-sync finish` → `wait` returns `finished` with handoff
  reference; fake `agy` exit 1 / no report → `ended`, window keeps pause;
  timeout kills and releases the lock; `google` slot limit queues a second
  delegation; `.cmd` launcher with spaces in path and `CMD_UNSAFE` task name
  refused; POSIX returns the command without launching; auto-close gate
  (exit 0 + report) skips pause; `task_started` published once, publish
  failure is a warning.
- **Acceptance:** an end-to-end fake-`agy` delegation completes with a real
  `task_completed` event and handoff on both platforms; strict and
  interactive `agy` requests are refused with clear messages (until Phase
  3); no credential file is opened (assert via fixture guards); full suite
  green.
- **Route tier enabled:** `hydrogen-t2` (tier 2) first, in a test/user
  config; shipped flip still waits for Phase 4.

### Phase 3 — Mode policy and hook behavior (verified against real install)

- **Files:** `src/agent_sync/delegate.py` (interactive delivery or refusal;
  strict equivalent only if Phase 0 verified one), `src/agent_sync/hooks.py`
  (only if Phase 0 shows a headless hook gap that has a safe fix — e.g. an
  `agy` `SessionEnd` equivalent if one exists [to verify]; otherwise no
  change), `tests/test_delegate.py`, `tests/test_hooks.py`.
- **Tests:** interactive `agy` command construction (or refusal); strict
  refusal message; hook normalization regressions (existing `_handle_agy`
  tests stay green); if env-propagation fallback D-4a was added, its
  validation tests (`check_id`, task required).
- **Acceptance:** every shipped mode is one Phase 0 verified; the handoff
  documents exactly what synchronization an `agy` delegation gets with and
  without headless hooks; nesting guard verified on the real install (Q-8).
- **Route tier enabled:** `neon-t3` (tier 3) in test/user config.

### Phase 4 — Availability flip, docs, architecture text

- **Files:** `src/agent_sync/data/providers.json` (three routes
  `available: true`, `unavailable_reason` removed — only with Phase 0
  evidence and owner approval), `Docs/Architecture.md` (owner-applied text
  from §8), `README.md` / `cli.py` help epilog, `Docs/Handoffs/` task
  handoffs, optionally `src/agent_sync/data/delegate_skill.md` /
  `codex_skill.md` wording about `agy` routes.
- **Tests:** shipped-config validation tests updated
  (`test_shipped_loads_with_tiered_routes` and availability assertions);
  `--list` shows the three routes as available with "`agy login`"; MCP
  `list_models` parity; fail-closed tests for user-level disable still pass.
- **Acceptance:** a real-install smoke delegation on `hydrogen-t2` completes
  with a report (owner-run, recorded like SMOKE-001); `neon-t4` ships only if
  D-3 resolved its effort/model honesty; full suite green; Architecture
  text matches behavior.
- **Route tier enabled:** `hydrogen-t2`, `neon-t3`, `neon-t4` (tiers 2–4),
  each only as far as its mode/model questions were verified.

### Phase 5 (optional, deferred) — Hub and metrics polish

- **Files:** `src/agent_sync/hub.py`, `data/web/app.js` (show runner and
  "no usage data" for `agy` sessions per D31), `metrics.py` (already
  route-aware via `AGENT_SYNC_ROUTE`; verify `by_route` counts `agy`
  sessions). Builds on TASK-044 (not yet written); no dependency for
  Phases 0–4.
- **Route tier enabled:** n/a.

---

## 6. Test strategy

### 6.1 Without a real `agy` (fake executable fixture)

Mirror the existing `tests/test_delegate.py` conventions exactly (fixture
`bin_dir`, `RECORDER`, `dcli`, `no_real_secrets`, `home`, `proj`):

- **Fake `agy` launcher:** in `bin dir` (path with spaces), write `agy.cmd`
  (Windows: `@echo off\r\n"<python>" -I "<dir>\recorder.py" %*`) or `agy`
  (POSIX: `#!/bin/sh` + `exec "<python>" -I "<dir>/recorder.py" "$@"`,
  mode 0755). The recorder writes argv/cwd/env/console state to
  `FAKE_AGY_RECORD` (hash any secret-looking values, never plaintext —
  reuse the `RECORDER` pattern).
- **Behavior variants** (selected by env or argv, like the existing
  failing-claude fixtures): exit N; sleep longer than the timeout; run
  `agent-sync finish "done"` as a subprocess (exercises env propagation and
  the real completion path against the fixture project database); write the
  declared handoff file then finish; print to stdout/stderr (assert
  AgentSync does not persist it).
- **Hermeticity:** extend the autouse `no_real_secrets` guard to strip
  `GOOGLE_*`/`GEMINI_*` and any fake-`agy` record vars from test subprocess
  envs; fake home via `USERPROFILE`/`HOME`; never touch the real `~/.gemini`
  (auto-setup is already pytest-disabled via `_auto_setup_enabled`).
- **Terms gate fixtures:** ack file in fake home (valid, malformed,
  wrong-revision) and planted in the project (must be ignored).
- **Version probe:** fake `agy --version` variants (success, exit 1, hang →
  timeout) — the probe must be bounded and its failure must not leak output.
- **Concurrency:** two delegations with `max_sessions.google = 1` using the
  `test_provider_queue.py` patterns (slot files, FIFO tickets).
- **Windows specifics:** `.cmd` launcher through `COMSPEC /c call`; task
  paths with spaces and with each `CMD_UNSAFE` character; PowerShell-BOM
  task files (`utf-8-sig`, D12); locked-file behavior is already covered by
  scanner tests and is unchanged.
- **Regression:** the entire existing suite must stay green untouched except
  for additive tests and the shipped-config assertions Phase 4 updates.

### 6.2 Manual verification checklist (real install, Phase 0)

Run on the owner's machine, Windows first (the primary platform), then
POSIX if available. Record every answer in the Phase 0 handoff. **T-1.
Terms:** re-read `antigravity.google/terms` §6 and the FAQ; confirm the
2026-12-01 revision still permits unmodified headless tool/subagent use;
note any change (fail closed if changed). **V-1. Binary:** `agy` location on
PATH, `agy --version` (or the real flag), install source (official).
**V-2. Login:** confirm logged-in state through `agy`'s own UI/commands
only; never open credential files. **V-3. Headless basics:** run
`agy -p "Reply with OK"` in a scratch project; record exact syntax, output
format, exit code, wall time, whether cwd anchors the workspace. **V-4.
Model selection:** discover the model flag and accepted IDs for Hydrogen
and Neon; record exact strings; test an invalid ID's error. **V-5. Effort:**
any thinking/effort control? Record or mark absent. **V-6. Approvals:** in a
project with `.agents/hooks.json` installed, run a headless task that edits
a file and runs a shell command; does the hook `allow` skip `agy`'s own
prompt? Does any headless approval flag exist? Does it ever prompt with no
TTY (hang)? **V-7. Hooks headless:** which of SessionStart/PreInvocation/
PreToolUse/PostToolUse/Stop fire under `-p`? Check `.agent-sync/runtime/
hooks.log` and the sessions table (agent label = route via
`AGENT_SYNC_ROUTE`). **V-8. Env propagation:** set
`AGENT_SYNC_DELEGATION`/`AGENT_SYNC_TASK`/`AGENT_SYNC_DELEGATED` in `agy`'s
env; have headless `agy` run `agent-sync finish "test"` and
`agent-sync delegate` (must be refused); does the MCP server child see
`AGENT_SYNC_DELEGATED`? **V-9. AGENTS.md:** does headless `agy` read the
project `AGENTS.md` automatically? **V-10. Exit codes:** success, task
failure, not-logged-in, invalid flag, rate limit — record codes and stderr
shape. **V-11. Kill behavior:** terminate `agy` mid-run; do children die?
Does `taskkill /T` reap them? **V-12. Quota:** observe rate-limit behavior
with two concurrent runs (informs D-7). **V-13. Windows paths:** project
path with spaces; task file with a BOM; a locked file in the project.
**V-14. Interactive:** launch `agy` without `-p`; can a first message be
passed? **V-15. Strict surface:** does `agy` support per-command permission
rules (for a future strict equivalent)? Record or mark absent.

---

## 7. Risks, open questions, decisions needed

### 7.1 Risks

1. **Terms volatility (highest).** The position changed three times in 2026
   (SEARCH-006 §2.4). Mitigation: terms gate, recorded revision, fail-closed
   disable path, manual re-check procedure; no automatic terms polling.
2. **Unverified headless behavior.** Approvals, hooks, env propagation,
   model IDs and exit codes are all unconfirmed; a wrong assumption produces
   hangs, silent misrouting or forged-looking completions. Mitigation:
   Phase 0 blocks implementation; every flag is [to verify]; fail-closed
   preflight.
3. **Weaker unattended safety than Claude `auto`.** Hook blanket-`allow`
   has no safety checker (§3.5). Mitigation: owner acknowledgement, notice,
   strict refusal, task scope clause; document honestly.
4. **Weaker synchronization if headless hooks do not fire.** Edits appear
   as external changes; no snapshot injection; no Stop reminder.
   Mitigation: Q-5/Q-13 answer first; `AGENTS.md` + prompt instruct publish;
   document the gap (D-5).
5. **Nesting guard gap (D24 invariant).** If `agy` does not forward env to
   MCP children, a delegated `agy` could re-delegate. Mitigation: Q-8;
   recommend gating availability on verification (D-8).
6. **Quota/rate limits.** Shared account quota; parallel runs may fail
   mid-task. Mitigation: `google` slot cap 1 (D-7), timeout, honest `ended`
   outcome.
7. **Model/effort honesty.** `neon-t4`'s `xhigh` and the Hydrogen/Neon split
   may not be expressible in `agy`. Mitigation: D-3; do not ship routes
   that silently run the same model/effort.
8. **Process-tree containment.** Timeout kill may leave `agy` children.
   Mitigation: V-11; document; D28 already bounds expectations.
9. **Catalog drift.** Route model IDs are AgentSync names; `agy` renames
   would break launches. Mitigation: explicit mapping table, fail closed on
   unmapped/unknown IDs, version warning.

### 7.2 Open questions (each with a verification procedure)

| # | Question | Verification (Phase 0) | Fallback if unresolved |
| --- | --- | --- | --- |
| Q-1 | Exact headless syntax: is it `agy -p "<prompt>"` (argv) or stdin? Output format? | V-3 | Block Phase 2; only `-p` is source-confirmed |
| Q-2 | Model selection flag and accepted IDs for Hydrogen/Neon | V-4 | Block route flip; possibly collapse routes (D-3) |
| Q-3 | Effort/thinking control existence | V-5 | Effort advisory-only; revisit `neon-t4` (D-3) |
| Q-4 | Does hook `allow` (or a headless flag) skip `agy`'s approval prompt? Does headless ever prompt/hang? | V-6 | Block unattended availability; fail closed |
| Q-5 | Which hooks fire under `-p` (SessionStart/PreInvocation/PreToolUse/PostToolUse/Stop)? Is there a SessionEnd equivalent? | V-7 + hooks.log + sessions table | Document weaker sync (D-5); no hook code changes on guesses |
| Q-6 | Does `agy`'s `run_command` inherit `agy`'s env (so `agent-sync finish` sees `AGENT_SYNC_DELEGATION`/`TASK`)? | V-8 | Fallback D-4a (`finish --delegation`) |
| Q-7 | Does `agy` need any env var for its own auth (would the secret strip break it)? Which, if any? | V-2 + official docs; never read credential files | Keep strip; named exemptions only with owner approval |
| Q-8 | Does `agy` pass its env to MCP server children (nesting guard)? Is there an env-passthrough config field? | V-8 (MCP `delegate` from a delegated `agy` must be refused) | Gate availability (D-8) |
| Q-9 | Exit codes for success/failure/not-logged-in/rate-limit | V-10 | Treat non-zero as failure (already the design); no output scraping |
| Q-10 | Working-directory anchoring: does cwd select the workspace/hooks/AGENTS.md, or is a flag needed? | V-3, V-7, V-9 | Block Phase 2 until confirmed |
| Q-11 | Interactive first-message delivery; strict per-command permission rules | V-14, V-15 | Refuse interactive/strict for `agy` with clear messages |
| Q-12 | Version flag and a stable version string; child-process kill behavior | V-1, V-11 | Bounded probe fails closed; document kill limitation |
| Q-13 | Does headless `agy` read project `AGENTS.md` automatically? | V-9 | Put the essential rules in the prompt template's `agy` variant (additive clause, owner-approved) |

### 7.3 Decisions needed from the owner

- **D-1:** Terms-ack mechanism: `~/.agent-sync/terms-agy.json` +
  `delegate --accept-agy-terms` (proposed) vs a `providers.json` field vs a
  standalone `agent-sync terms` command.
- **D-2:** Ship interactive `agy` in Phase 3, or unattended-only with
  `--interactive` refused?
- **D-3:** If `agy` cannot select models/effort as the catalog assumes:
  keep three routes with honest advisory labels, collapse to one `agy`
  route, or drop `neon-t4`?
- **D-4:** Finish fallback if env does not propagate: add
  `finish --delegation ID` (proposed) vs defer `agy` availability.
- **D-5:** Accept blanket-`allow` unattended safety and (if hooks do not
  fire headless) weaker edit synchronization, with notices? Or gate
  availability on a verified safer mode?
- **D-6:** Rename `Plan.claude` → `Plan.executable` now (test churn) or
  later (proposed: later)?
- **D-7:** `max_sessions.google` default 1 (proposed) vs 2?
- **D-8:** Gate `agy` availability on verified MCP env propagation
  (proposed) vs accept-and-document temporarily?
- **D-9:** Unknown newer `agy` version: warn-and-proceed (proposed, with
  terms ack) vs fail-closed pin to verified versions?

---

## 8. Architecture changes proposed (text only — do not edit Architecture.md here)

Proposed wording for the owner to apply as a reviewed change in Phase 4:

- **D24 amendment (delegation):** after the sentence about unimplemented
  runners, replace the `agy` example with `codex` only, and add:
  "The `agy` runner launches the unmodified Antigravity CLI found on PATH in
  headless mode as a separate agent with its own quota, context and tools,
  under Antigravity Additional Terms §6 (revision 2026-12-01): AgentSync
  never reads, copies, stores or forwards Antigravity credentials, never
  proxies a model API through it, and never modifies its runtime. An `agy`
  launch requires a user-level terms acknowledgement recorded outside the
  project, fails closed without it, and shows a terms notice. Strict mode
  and any mode not verified against a real install are refused for `agy`
  routes rather than downgraded. Effort is advisory for `agy` unless a
  supported equivalent is verified."
- **D26 note:** `max_sessions` may cap the `google` provider (delegated
  `agy` runs) like any other provider; main sessions remain Claude-only.
- **D28 amendment:** add: "A delegated `agy` session is subject to the same
  nesting guard; whether the client forwards `AGENT_SYNC_DELEGATED` to the
  MCP server and its shell tool is verified per install, and `agy`
  availability is gated on that verification. Headless hook coverage is
  verified, not assumed; without hooks, `agy` edits are external changes
  unless published, and an `agy` session reports no transcript usage (D31)."
- **D25 note (optional):** the delegation lock is held by the AgentSync
  launcher for any runner, so `wait` outcomes are runner-agnostic; a runner
  that cannot run `agent-sync finish` ends as `ended`, never as a
  synthesized report.
- **New decision (proposed D32, runner terms gate):** the terms-ack file
  location, the explicit accept command, the recorded revision constants,
  and the fail-closed disable path when the terms position changes.
- **Module table:** unchanged (the runner dispatch lives in `delegate.py`).

---

## Appendix A: exact code touchpoints (for the implementer)

| Touchpoint | Current location | Change |
| --- | --- | --- |
| `RUNNERS`, `EFFORTS`, `TIERS` | `delegate.py:76-78` | add `AGY_TERMS_REVISION`, `AGY_TERMS_CHECKED`, `AGY_MODELS` mapping (Phase 0 values) |
| `find_claude` | `delegate.py:626` | generalize to `find_executable(name, …)`; keep wrapper |
| `_require_route_available` | `delegate.py:1289` | runner branch: refuse `codex`/unknown; `agy` passes to preflight |
| `prepare` | `delegate.py:1406` | runner dispatch; `agy` preflight (terms, executable, version, mode); skip Claude trust/key steps for `agy` |
| `Plan` | `delegate.py:1384` | add `runner: str = "claude"` |
| `run_here` | `delegate.py:1021` | dispatch to `run_agy_here`; share lock/slot/started/pause lifecycle |
| `build_claude_env` | `delegate.py:590` | unchanged; new sibling `build_agy_env` |
| `_run_claude` | `delegate.py:951` | unchanged; `agy` sibling with `wait(timeout=…)` + terminate/kill |
| `web_search_args` | `delegate.py:935` | never called for `agy` |
| `here_command`, `launch`, `run` | `delegate.py:880,1466,1501` | `launch` meta adds `runner`; otherwise unchanged |
| `model_list`/`list_models` | `delegate.py:1116,1154` | unchanged contract; optional advisory-effort marker for `agy` |
| `max_sessions` | `data/providers.json:4` | add `"google": 1` (D-7) |
| route availability | `data/providers.json:59-98` | Phase 4 flip only |
| `--accept-agy-terms` | `cli.py` delegate parser (~line 419) | new flag; prints notice, writes ack, exits |
| `finish --delegation` (conditional) | `cli.py:493`, `completion.py:182` | only if D-4a chosen |
| `_delegate` MCP | `mcp_server.py:470` | unchanged (inherits `prepare` dispatch); `strict` refusal flows through |
| hooks | `hooks.py:_handle_agy`, `installer.py:_agy_hook_spec` | no change unless Phase 0 proves a safe, verified fix |
| tests | `tests/test_delegate.py` fixtures (`bin_dir`, `RECORDER`, `dcli`, `no_real_secrets`) | fake `agy` variants per §6.1 |

## Appendix B: acceptance check of this plan against the task card

1. Goal, non-goals, terms-compliance analysis — §1 (gate, notice,
   fail-closed-on-change included). ✔
2. Current state (routes, `hooks install --client agy`, `mcp --client agy`)
   — §2, with file/function citations. ✔
3. Design: runner abstraction, command construction, environment, prompt
   delivery, effort/model mapping, mode equivalents, finish/wait without
   hook guarantees, timeouts, concurrency, availability detection, route
   flip — §3.1–§3.8. ✔
4. Security and safety — §4. ✔
5. Phased breakdown with files, tests, acceptance, route tier, and a
   verification-only spike first — §5 (Phases 0–5). ✔
6. Test strategy without real `agy` + manual checklist — §6. ✔
7. Risks, open questions with verification procedures, owner decisions —
   §7 (Q-1…Q-13, D-1…D-9). ✔
8. Architecture changes as text only — §8; `Architecture.md` not edited. ✔
- No implementation changes; only this plan and the handoff were created. ✔
- Unverified flags marked [to verify]; none invented. ✔
- D24 route validation and fail-closed behavior preserved; delegated
  sessions cannot delegate (§3.7). ✔
- Standard library only; no AgentSync network/LLM calls; Windows/POSIX
  addressed throughout. ✔