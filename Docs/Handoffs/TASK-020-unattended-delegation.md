# TASK-020 — Opt-in unattended delegation

Status: **implemented; focused and full pytest green. No live model session was
run.** Only the task's allowed files were changed; all earlier working-tree
changes were preserved. No commit, no `agent-sync publish`, no install, no
further delegation. The integrator's D24 exception paragraph appeared in
`Docs/Architecture.md` during this run (not edited by this task) and matches
what was implemented.

## What was implemented

An explicit opt-in runs the delegated Claude Code in noninteractive print mode
so it exits on its own after the task; the existing post-exit auto-close gate
then closes a clean, reported console and the provider slot is freed at process
exit. Everything else about delegation is unchanged.

- **Opt-in (shared rule).** `delegate.unattended_requested(flag)` returns true
  for the CLI flag `agent-sync delegate --unattended` or exactly
  `AGENT_SYNC_UNATTENDED=1` in the environment. Any other env value (`0`,
  `true`, `yes`, empty) keeps the interactive default; the flag is not
  cancelled by an env value. The rule is resolved inside `delegate.prepare`,
  so CLI and MCP share one validation path (D28). The MCP `delegate` tool
  schema is unchanged: `unattended` is rejected as an unknown argument — the
  opt-in is the user's environment, never a calling model's request.
- **Propagation.** `Plan` carries `unattended`; `here_command` appends
  `--unattended`, so the Windows new-console child argv and the returned POSIX
  command both carry the mode and the actual launcher re-resolves and
  re-validates it. `launch()` results (CLI `--json`, MCP document) gained an
  `unattended` boolean. `mcp --config` now forwards `AGENT_SYNC_UNATTENDED` in
  `env_vars` (name only), so a user opt-in reaches MCP-launched delegations
  after the table is regenerated.
- **Fail-closed trust check.** `delegate.require_folder_trust(project,
  provider)` reads the `.claude.json` of the profile claude will use (provider
  profile; `~/.claude.json` for a native provider) and requires
  `hasTrustDialogAccepted is True` for exactly the resolved project root, with
  the same case/slash-insensitive exact-folder rule as `copy_folder_trust`
  (a parent's trust never covers a child; only a literal `true` counts; BOM
  tolerated, D12). Missing, locked, corrupt, non-UTF-8 or unusable files and
  any unverified trust raise `DelegationError` — nothing starts. The check
  runs in `prepare` (before a window opens; the usual best-effort trust copy
  from the read-only main profile is attempted first, silently, so `--json`
  output stays pure) and again in `run_here` immediately before claude starts
  (a failure there raises through the unchanged `finally` pause, so a spawned
  console stays inspectable and the slot is released). The main profile is
  never modified by the check.
- **Print mode with deny-on-prompt.** In unattended mode `run_here` invokes
  `claude --model M -p PROMPT [web-search args] --permission-mode dontAsk
  --permission-prompts none [--allowedTools FINISH_TOOLS]`. Both restriction
  flags were confirmed present in the installed Claude Code's `--help`
  (2.1.x): `dontAsk` is a listed permission mode and `--permission-prompts
  none` means anything that would prompt is denied automatically. No bypass
  mode, no broad write/shell/tool authorization, no settings override: the
  user's existing approved profile rules and the single narrow
  `agent-sync finish` pre-approval (only when a delegation ID exists) are
  retained verbatim. `--allowedTools` stays last (it takes several values).
  There is no fallback path: if the installed claude cannot apply these
  restrictions it fails with its own error and a nonzero exit, which keeps
  the console open — a mode that cannot apply the restrictions fails closed.
- **Unchanged.** Interactive default argv/env (byte-for-byte the same
  arguments as before), manual POSIX launch, main sessions (`start`), report
  schema, `finish`/`wait`, slot acquisition/release tied to process exit,
  `may_skip_pause` (exit 0 + matching report + spawned Windows console +
  opt-in), and failure/no-report consoles staying at the Enter pause.
  `AGENT_SYNC_UNATTENDED` is stripped from claude's own env by the existing
  `AGENT_SYNC_*` stripping in `build_claude_env`.

## Opt-in and approval semantics (summary)

| | Interactive (default) | Unattended (explicit opt-in) |
| --- | --- | --- |
| Trigger | none needed | `--unattended` or `AGENT_SYNC_UNATTENDED=1` |
| Claude mode | interactive REPL | `-p` print mode, exits on its own |
| Prompts | human answers | denied (`dontAsk` + `--permission-prompts none`) |
| Pre-approved | user rules + `finish` | user rules + `finish` (identical) |
| Trust dialog | shown by Claude | skipped by Claude → exact-root trust required in the profile, fail closed |
| Slot release | process exit | process exit (unchanged) |
| Console close | exit 0 + report gate | same gate, now reachable because claude exits |

Because prompts are denied rather than bypassed, unattended work depends on
the rules the user already approved in the provider profile; a tool that
would prompt is denied. This is deliberately narrower than
`--dangerously-skip-permissions` and matches the task's approval constraint.

## Files changed

- `src/agent_sync/delegate.py` — `UNATTENDED_ENV`, `unattended_requested`,
  `_profile_config_path`, `require_folder_trust`; `here_command`, `Plan`,
  `prepare`, `launch`, `run_here`, `run` carry and enforce the mode.
- `src/agent_sync/cli.py` — `delegate --unattended` flag; `--list`
  exclusivity includes it; guide text documents the opt-in.
- `src/agent_sync/mcp_server.py` — `env_vars` forwards
  `AGENT_SYNC_UNATTENDED`; instructions and `delegate` description state the
  env-only opt-in; the result note names unattended mode. Tool schemas
  unchanged.
- `tests/test_delegate.py` — 55 new tests (opt-in resolution, prepare
  fail-closed, exact-root trust unit table, print argv/deny flags, trust
  failure never starts claude and keeps the pause + releases the slot,
  auto-close gate unchanged under unattended, Windows/POSIX propagation, CLI
  end-to-end with the fake claude, a real hidden-console Windows test).
  `ns()` gained `unattended=False`; shared `write_trust` helper added.
- `tests/test_mcp.py` — 9 new tests (env opt-in launches with `--unattended`,
  default and non-`1` values stay interactive, POSIX command carries the
  opt-in, `unattended` rejected as a tool argument, untrusted fails closed
  before launch); the two `env_vars` config assertions updated.
- `README.md` — "Unattended delegation (opt-in)" subsection; Codex section
  documents the forwarded variable, the user-only opt-in and the unchanged
  close gate.
- `Docs/Handoffs/TASK-020-unattended-delegation.md` — this file.

## Tests run (actual, Windows 11, CPython 3.13.2, source tree via pytest pythonpath)

```
python -m pytest tests/test_delegate.py tests/test_mcp.py -q
349 passed, 4 skipped in 48.11s

python -m pytest tests/test_completion.py tests/test_installer.py -q
61 passed, 5 skipped in 17.03s

python -m pytest tests/test_cli.py tests/test_sessions.py -q
45 passed in 17.48s

python -m pytest -q            # full suite
1117 passed, 13 skipped in 226.67s
```

All skips are platform-conditional. 64 tests are new in this task; the first
run of the new tests exposed two real defects that were fixed before the green
runs: the trust-copy note printed in `prepare` polluted `delegate --json`
output (now silent there), and the test fake needed to leave real `git`
subprocesses alone (selective Popen fake, as in the existing auto-close tests).

## Integration risks

- **Permission semantics are only as strong as Claude's `dontAsk` +
  `--permission-prompts none` composition.** AgentSync passes the flags; it
  cannot verify from outside that the installed Claude denies every prompt
  while honoring allow rules. An older claude lacking either flag errors out
  (fail closed, console stays open) rather than running weaker.
- **Print mode skips settings-validation dialogs** (per `claude --help`:
  settings files that fail validation are silently ignored in print mode).
  A broken user settings file therefore means *fewer* approved rules, i.e.
  more denials — conservative, but a task may fail closed where interactive
  mode would have shown a dialog.
- **Trust copy timing.** `prepare` attempts the usual copy from the main
  profile before verifying; if the main profile does not trust the exact
  folder, unattended fails closed even though an interactive run would show
  the dialog. Users must trust the folder once interactively (documented).
- **Long-running MCP servers** keep old modules in memory; after installing
  this change, restart the MCP server and regenerate the Codex table so
  `AGENT_SYNC_UNATTENDED` is forwarded (same caveat as TASK-018/019).
- **Partial reports still close the console** when exit 0 + report hold —
  the residual TASK-016 risk is unchanged but now reachable without a human
  watching; the handoff/review flow remains the mitigation.
- The result documents gained an `unattended` field (additive); consumers
  that assert exact key sets would need updating (none in this repo do).

## Live verification limitations

- **No real unattended Claude run was performed** (the task forbids additional
  model sessions). Print-mode behavior with hooks, the in-session Agent tool,
  long-running Bash/poll commands, and actual deny-on-prompt enforcement is
  verified only against the installed `claude --help` text and fake-claude
  argv/env assertions — the same gap TASK-019 flagged.
- The real-console test uses the fake recorder claude in a hidden console;
  it proves propagation, argv and the unchanged Enter pause, not a real
  provider turn.
- `dontAsk` semantics with provider-specific permission backends (QwenCloud
  proxy) were not exercised live.

## Unresolved issues

- First live unattended run should be a bounded hello-world-style task on a
  trusted folder, checking: exit code 0, `SessionEnd` recorded, report
  present, console auto-closed, slot freed, and denied-tool behavior for a
  tool outside the approved rules.
- Whether `--permission-prompts none` alone would suffice (making `dontAsk`
  redundant) is unverified; both are passed deliberately for explicitness.
- The Codex skill data files (`delegate_skill.md`, `codex_skill.md`) are not
  in this task's allowed files and still describe only interactive
  delegation; updating them is follow-up work for the integrator.
## Integration after review

The final unattended path requires the exact project root to be already trusted in the Claude profile that will execute it. Both preflight and the check immediately before launch read the trust file without copying trust from the main profile. Interactive trust setup retains the existing flow. Tests cover a provider profile without trust when the main profile trusts the same root. D24 records the opt-in exception.

