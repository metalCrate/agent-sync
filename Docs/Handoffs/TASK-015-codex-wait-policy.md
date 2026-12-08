# TASK-015 handoff — Opt-in longer Codex wait and caller guidance

Status: **complete (implementation + tests).** Implements TASK-012's
coordinated wait recommendation (R1) with the skill policy (R2), adapted to
this task's requirement that the default stays compatible: the generated
config keeps `tool_timeout_sec = 300` and the server keeps its 270 s maximum
unless the user explicitly opts in. No real Codex, Claude/provider session,
model or API key was started; AgentSync made no network or LLM call.

- Task: `Docs/Tasks/TASK-015-codex-wait-policy.md`
- Base revision: `5adca7b` (`Add AgentSync web hub and delegation workflow`),
  plus uncommitted concurrent work in the same tree (see §10).
- Environment: Windows 11 (10.0.26200), CPython 3.13.2, pytest 7.4.3.
- Read: `Docs/Architecture.md` (D25, D28), `Docs/Tasks/TASK-015-...`,
  `Docs/Handoffs/TASK-012-codex-wait-efficiency.md`, `src/agent_sync/mcp_server.py`,
  `completion.py`, `cli.py` (mcp parsing/dispatch, guide, finish),
  `src/agent_sync/data/codex_skill.md`, `tests/test_mcp.py`,
  `tests/test_delegate.py` (skill tests, `_clean_env`), `pyproject.toml`.

## 1. What was implemented

### Server wait cap from the environment (`mcp_server.py`)

- New constants: `WAIT_LIMIT_ENV = "AGENT_SYNC_MCP_MAX_WAIT"`,
  `SAFE_MAX_WAIT = 270`, `LEGACY_TOOL_TIMEOUT = 300`, `MIN_WAIT_LIMIT = 30`,
  `MAX_WAIT_LIMIT = 14400` (4 h, like the CLI wait default),
  `LONG_MAX_WAIT = 3540`, `LONG_TOOL_TIMEOUT = 3600`.
- `_parse_wait_limit(raw)` accepts **ASCII digits only** (surrounding
  whitespace tolerated), value in `30..14400`. Absent, empty, malformed
  (signs, decimals, exponents, underscores, non-ASCII digits, over-long
  digit strings) or out-of-range values **fall back to 270** — never clamp
  upward, so a bad env value cannot push the server past a legacy client.
- `MAX_WAIT = _parse_wait_limit(os.environ.get(WAIT_LIMIT_ENV))` at import;
  `DEFAULT_WAIT = MAX_WAIT` (was 240). Omitting `timeout_seconds` now gets
  the full supported window instead of a shorter one (TASK-012 R1). With no
  env var the default wait is 270 s, still 30 s below the legacy 300 s
  client timeout, so old tables keep working.
- `TOOLS` is now built by `_build_tools(max_wait)`; the `wait` schema's
  `maximum` and `default` both follow the cap. `_SCHEMAS`, validation,
  handlers, threading, cancellation and the protocol loop are unchanged.
- `wait` tool description and `INSTRUCTIONS` now state that a blocked wait
  uses no model tokens, every returned wait is a new model turn, and the
  user can run `agent-sync wait ID` in a terminal instead.
- The `timeout` note no longer encourages reflex re-calls: *"Call wait again
  only if the user asked you to wait for completion; otherwise the user can
  run agent-sync wait ID in a terminal, which uses no model tokens."*
  The result document shape (`outcome`, `event`, `note`) and the four
  outcomes (`finished`, `ended`, `not_started`, `timeout`) are unchanged.

### Config opt-in (`mcp_server.config_snippet`, `cli.py`)

- `config_snippet(*, long_wait=False)`. The default output is
  **byte-identical** to the previous version (verified against `git show
  HEAD:src/agent_sync/mcp_server.py`, §7). `long_wait=True` prints
  `tool_timeout_sec = 3600` plus a literal
  `env = { AGENT_SYNC_MCP_MAX_WAIT = "3540" }` and two comment lines saying
  the values are a pair. `env_vars`, `startup_timeout_sec = 30`, command and
  args are unchanged; no secret values are ever printed.
- CLI: `agent-sync mcp --config --long-wait`. `--long-wait` without
  `--config` is a usage error (exit 2, `mcp: --long-wait requires --config`);
  it never starts a server. Only the mcp argument definition and dispatch
  were touched in `cli.py`; the guide text was left alone (out of scope).

### Caller guidance (`data/codex_skill.md`)

- New "Waiting for a report" section: wall time vs model turns, one wait at
  the schema maximum when the user asked for completion, no narration, no
  re-asking on every timeout, re-wait only if the user asked to stay until
  the report, otherwise hand over the zero-token terminal wait
  (`agent-sync wait <delegation>`) or `agent-sync hub`; `ended` /
  `not_started` handling; POSIX rule (do not wait until the user confirms
  the printed command is running); all waits for several delegations in one
  assistant turn; independent work before a long wait.
- The opt-in is documented with its exact command and the 3600/3540 pair,
  and states that installed-Codex behavior for a one-hour tool timeout is
  **unverified**, with fallback to the default table.
- Procedure step 9 updated to match. All previously required phrases and
  the verbatim sections shared with `delegate_skill.md` are preserved
  (enforced by the extended content test).

## 2. User-facing opt-in syntax

```text
agent-sync mcp --config              # unchanged legacy table: 300 s client, 270 s server
agent-sync mcp --config --long-wait  # opt-in: 3600 s client, 3540 s server
```

The opt-in prints (command/args/env_vars as before):

```toml
# Add this to your ~/.codex/config.toml
# Opt-in long wait: tool_timeout_sec and the env value below are
# a pair. Keep them together, re-copy the table and restart Codex.
[mcp_servers.agent-sync]
command = "…python.exe"
args = ["-P", "-m", "agent_sync", "mcp"]
env_vars = ["QWENCLOUD_API_KEY", "CLAUDE_CODE_GIT_BASH_PATH", "AGENT_SYNC_DELEGATED"]
startup_timeout_sec = 30
tool_timeout_sec = 3600
env = { AGENT_SYNC_MCP_MAX_WAIT = "3540" }
```

The user copies the table into `~/.codex/config.toml` and restarts Codex.
The server reads `AGENT_SYNC_MCP_MAX_WAIT` from its process environment at
startup; the generated `env` table supplies it. Hand-editing is possible
(digits only, 30..14400) but the two values belong together: cap above the
client timeout gives a client-side tool error; client timeout above the cap
only gives shorter waits. Anything invalid falls back to 270.

## 3. Compatibility

| Combination | Behavior |
| --- | --- |
| Old table (300 s, no env) + new server | cap 270, default wait 270; schema advertises 270. Unchanged safety margin. |
| New opt-in table + new server | cap 3540, default wait 3540, client timeout 3600 (60 s margin). |
| New opt-in table + old server | old server ignores the env var, keeps 270; safe. |
| Old table + env var set by hand | mismatch is the user's responsibility; invalid values fall back to 270. |
| `--long-wait` without `--config` | usage error, exit 2; nothing starts. |

Preserved as required: JSON-RPC methods, tool names, outcome schema,
cancellation (`notifications/cancelled`, EOF), duplicate-id rejection,
stdout isolation, and POSIX behavior (`completion.py` untouched;
`not_started` remains Windows-only).

## 4. Waiting time vs model turns (the guidance this task asked for)

- While `wait` blocks, wall-clock time passes and the server polls local
  state (0.5 s); **zero model tokens** are generated.
- Every *returned* wait starts a new Codex sampling request that re-sends
  the conversation: one model turn per returned wait, regardless of how
  long it blocked. Longer waits reduce turns, not local polling.
- When the user asked to wait for completion: **one** wait at the schema
  maximum (270 legacy, 3540 opt-in). At 3540 s a 2-hour task needs ~3 waits
  instead of ~27 (arithmetic from TASK-012 §3, not a measurement).
- When the user did not ask the model to stay engaged: **one background
  monitor** — the user runs `agent-sync wait <id>` in a terminal (CLI
  default 4 h) or watches `agent-sync hub`. Zero model turns, no Codex
  context growth. The skill, tool description, instructions and timeout
  note all point at this option.

## 5. Files changed

- `src/agent_sync/mcp_server.py` — env cap, parser, `_build_tools`,
  `config_snippet(long_wait=…)`, description/instructions/timeout note.
- `src/agent_sync/cli.py` — only the `mcp` parser (`--long-wait`) and the
  `mcp` dispatch (usage error + `long_wait=` pass-through).
- `src/agent_sync/data/codex_skill.md` — step 9 + "Waiting for a report".
- `tests/test_mcp.py` — new tests (§7) and extended assertions.
- `Docs/Handoffs/TASK-015-codex-wait-policy.md` — this file.

Not touched: README, `Docs/Architecture.md`, `completion.py`, `delegate.py`,
the installed `.agents` skill copy (read-only per task), and every file
outside the allowed list. No commit, no `agent-sync publish`, no delegation,
per the task's explicit prohibition (this overrides the session hook's
publish guidance).

## 6. Updating the installed skill copy (read-only here)

`.agents/skills/agent-sync-delegate/SKILL.md` was byte-identical to the
packaged skill before this change and now differs. It is read-only in this
workspace, so it was **not** updated. To update it from the packaged skill,
either copy `src/agent_sync/data/codex_skill.md` over it, or run
`agent-sync skill install --agent codex --force` in the project (plain
`install` refuses because the installed bytes differ from the new package
copy). No test asserts equality of the checked-in copy with the packaged
skill, so the divergence breaks nothing; it must be resolved before release.

## 7. Tests run (actual)

Focused suites (pytest resolves the working tree via `pythonpath = ["src"]`
in `pyproject.toml`):

```text
$ python -m pytest tests/test_mcp.py tests/test_completion.py -q
159 passed, 2 skipped in 25.97s

$ python -m pytest tests/test_cli.py tests/test_delegate.py -q
198 passed, 3 skipped in 37.64s
```

New/extended coverage in `tests/test_mcp.py`:

- `TestWaitLimit.test_parse_wait_limit` (20 cases): absent/empty/whitespace,
  malformed (`abc`, `270.0`, `1e3`, `0x10e`, `-5`, `+3540`, `3_540`,
  non-ASCII digits, 5000-digit string), out-of-range (0, 29, 14401) → 270;
  valid 30/270/3540/14400 and padded `  3540  ` → value.
- `TestWaitLimit.test_build_tools_bounds`: schema `minimum` 1, `maximum` and
  `default` follow the cap for 270 and 3540; `_check_arguments` accepts the
  cap and rejects cap+1.
- `TestWaitLimit.test_module_defaults_follow_the_env`: `MAX_WAIT`,
  `DEFAULT_WAIT` and the live schema agree with the env parser.
- `TestWait.test_env_opt_in_raises_the_cap`: real subprocess with
  `AGENT_SYNC_MCP_MAX_WAIT=3540`; `tools/list` advertises 3540/3540; a wait
  with `timeout_seconds: 3540` is accepted (ended session answers at once);
  3541 → `-32602`.
- `TestWait.test_absent_or_invalid_env_keeps_the_legacy_cap` (4 cases:
  absent, `not-a-number`, `29`, `14401`): subprocess advertises 270/270 and
  rejects 271.
- `TestWait.test_env_wait_blocks_and_cancels`: with env 3540, a 3540 s wait
  blocks while `ping` and other calls stay responsive;
  `notifications/cancelled` drops it without a response and frees the id;
  an ordinary 1 s wait then returns `timeout`.
- `TestConfig.test_default_table_keeps_the_legacy_pair`: 300, no `env` key.
- `TestConfig.test_long_wait_opt_in_pairs_the_values`: subprocess
  `mcp --config --long-wait` parses as TOML; 3600,
  `env == {"AGENT_SYNC_MCP_MAX_WAIT": "3540"}`, env value < client timeout,
  `env_vars` unchanged, no key plaintext, home directory untouched.
- `TestConfig.test_long_wait_requires_config`: exit 2, stderr names
  `--config`.
- `TestSession`: timeout note now also asserts the `agent-sync wait` hint.
- `TestSkill.test_codex_skill_content`: additionally requires the new
  section heading, "no model tokens", "call `wait` once", "schema maximum",
  `agent-sync wait`, `agent-sync hub`, `mcp --config --long-wait` and the
  POSIX confirmation rule, beside all previously required phrases.

Manual checks (working tree, `PYTHONPATH=src`):

- Default `config_snippet()` output compared byte-for-byte with the function
  extracted from `git show HEAD:src/agent_sync/mcp_server.py`: identical.
- `python -m agent_sync mcp --config --long-wait` prints the table above
  (exit 0); `python -m agent_sync mcp --long-wait` exits 2 with the usage
  error.

The full suite was **not** run: the task asks for focused pytest, and other
agents were concurrently editing unrelated files in the same working tree
(§10), which would make full-suite results ambiguous. The four suites run
cover every consumer of the changed code (`mcp_server` is imported only by
`cli.py` and `tests/test_mcp.py`).

## 8. Unverified installed-client behavior (explicit label)

**Unverified.** No real Codex was run. In particular, all of the following
remain unverified against the installed client (TASK-012 §8 lists the full
validation plan):

- That the installed Codex accepts `tool_timeout_sec = 3600` and keeps a
  tool call alive for up to 3540 s without an undocumented cap.
- That it accepts both `env` (literal values) and `env_vars` (pass-through
  names) on a stdio server table, and that `env` reaches the server process.
- Cancellation on interrupt/timeout, late-reply handling, parallel
  `readOnlyHint` waits, and protocol-version negotiation.

What **was** verified locally: the server-side contract (env parsing, schema
bounds, acceptance/rejection of long timeouts, blocking, cancellation,
legacy fallback) over real pipes in subprocesses, and the generated TOML.
The skill itself labels the one-hour client timeout as unverified and tells
the model to fall back to the default table if a long wait fails.

## 9. Architecture notes

No architectural conflict found; nothing in `Docs/Architecture.md` was
changed (not allowed). D25's "uses no tokens" remains accurate server-side;
the skill now makes the client-turn distinction explicit. D28's three-tool
list is preserved. The documentation gap TASK-012 noted (D28 should record
the client-timeout coupling and that server notifications are not
model-visible in Codex) still stands, as does the README update describing
the opt-in — both are outside this task's allowed files and need a follow-up.

## 10. Limitations and unresolved issues

- **Concurrent edits in the same tree.** During this task the working tree
  contained uncommitted work from other agents: TASK-011D (hub/web/README)
  and TASK-016-related changes to `completion.py` (a read-only `find_report`
  lookup and an extracted `_is_report` helper), `locks.py`, `delegate.py`,
  `test_completion.py`, `test_delegate.py`. I did not touch them. The wait
  loop semantics in `completion.py` are unchanged by that work, and all four
  focused suites passed with it present.
- **Installed package is stale.** `agent-sync` on PATH runs a non-editable
  site-packages copy (0.1.0) that predates this change; it rejects
  `--long-wait` until the package is reinstalled. Tests and manual checks
  used the working tree. Reinstalling was not done: it modifies the shared
  environment and is outside this task's scope. Deployment of the opt-in
  requires an updated install (and the generated config's `command` points
  at that install's interpreter).
- **Default wait changed 240 → 270** (legacy) per TASK-012 R1; still below
  the 300 s client timeout. The `timeout` note text changed (shape did not).
  Both are intentional and covered by tests.
- A full-length 3540 s blocking wait was not exercised end-to-end (it would
  take an hour); acceptance, blocking, cancellation and short timeouts under
  the env cap were tested over real pipes. The pass-through of
  `timeout_seconds` to `completion.wait` is pre-existing, tested code.
- No token or wall-time measurement was made; turn-count claims are
  arithmetic, not benchmarks.
- The checked-in `.agents` skill copy diverges until updated (§6); skill
  reinstallations need `--force`.
- Hand-edited env/config pairs cannot be enforced by the server; the
  generated table keeps them consistent and invalid values fall back safely.
- R3–R6 of TASK-012 (result ergonomics, aggregate wait, progress
  notifications, stale-waiter policy) were **not** implemented; they are
  outside this task's scope.

`agent-sync finish` is run as the final step to report this handoff.
## Integration follow-up

The generated MCP configuration also forwards the optional console auto-close setting by name. Both launcher opt-ins are documented in README.md. Automatic approval review rejected synchronization of the protected checked-in skill because it would change persistent agent instructions outside the allowed write scope. The packaged skill contains the new wait guidance.

