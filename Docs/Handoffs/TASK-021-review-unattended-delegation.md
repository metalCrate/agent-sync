# TASK-021 Review: opt-in unattended delegation (TASK-020)

Reviewer: external agent (deepseek-v4.1-flash-1017).
Date: 2026-12-08.
Scope: static defensive review of the TASK-020 implementation against the task,
`Docs/Architecture.md` D24/D25, and the existing tests. No implementation
changes, no configuration or architecture edits, no commits, no publishing, no
further delegation, no live model sessions.

## Verdict

No critical or high-severity correctness or security defect was found. The
explicit opt-in default, deny-on-prompt permission policy, exact-root trust
preflight, JSON purity, slot-on-exit behavior, and the no-nested-delegation
guard are implemented as the task requires. Low-severity side effects and
documented limitations are listed below. The main completeness gap is that the
TASK-020 handoff itself is absent from the working tree, so its recorded test
results and limitations could not be checked.

## Exact working-tree state reviewed

- `git rev-parse HEAD` = `5adca7b3a95efbb4e36efcb56f2256dc47f08414`
  ("Add AgentSync web hub and delegation workflow").
- The TASK-020 changes are uncommitted in a cumulative working tree. Reviewed
  files (all reported modified by `git status`):
  - `src/agent_sync/delegate.py` (sha256 prefix `782077e24babdba2`)
  - `src/agent_sync/cli.py` (`85b799af561e27dc`)
  - `src/agent_sync/mcp_server.py` (`ef5b2d73ba638236`)
  - `tests/test_delegate.py` (`07b75c292b204629`)
  - `tests/test_mcp.py` (`aacf7e3ed61dd724`)
  - `README.md` (`6db5f37e7945bcbb`)
  - `Docs/Architecture.md` (`1548afb41c60f314`)
- `Docs/Handoffs/TASK-020-unattended-delegation.md` **does not exist**. Per the
  task's contingency ("if Qwen4's handoff is still being written, start with
  the source, then identify the exact working-tree state"), this review is
  based on the source and tests. Other modified files in the tree (e.g.
  `completion.py`, `locks.py`, `hub*.py`) belong to earlier tasks and were only
  read where they bear on this review.

## Findings by severity

### Medium

1. **TASK-020 handoff is missing.** The required deliverable
   `Docs/Handoffs/TASK-020-unattended-delegation.md` is not present, so its
   recorded actual pytest results, opt-in/approval semantics, integration risks
   and live-verification limitations cannot be verified. The code and tests
   themselves are present and were reviewed and run directly. This is a
   process/completeness gap, not a code defect. If the file appears later it
   should be reconciled with this record.

### Low

2. **The trust copy writes to the provider profile during preflight, including
   paths that do not launch anything.** `delegate.prepare()` calls
   `copy_folder_trust()` when the run is unattended
   (`src/agent_sync/delegate.py:839-846`). `copy_folder_trust` performs an
   atomic rewrite of `<provider-profile>/.claude.json`
   (`delegate.py:412-448`, write at `:438-446`). Because this happens inside
   `prepare()` — before `launch()` and before the `--json` branch
   (`delegate.py:908-911`) — a non-launching call such as
   `agent-sync delegate --unattended --json` on POSIX, or an MCP `delegate`
   call, still mutates `~/.claude-<provider>/.claude.json` even though the
   result says `"launched": false`. It does **not print** during preflight (the
   note is discarded at `:845`; only `_print_trust` at `:564-569` prints, and
   that runs only in `run_here`), so stdout stays pure. The write is bounded to
   copying trust the user already granted in the main profile; it cannot create
   trust and is not a privilege escalation. Severity is low because it is a
   documented-intent side effect, but it is a real mutation on a preview path.

3. **A never-created provider profile cannot be trusted automatically.** The
   copy path opens the target `.claude.json` for reading
   (`delegate.py:429-430`), so when the provider profile has no config file the
   copy fails and `prepare()` ignores the returned note; `require_folder_trust`
   then raises "cannot read folder trust"
   (`delegate.py:468-475`). This is correctly fail-closed, but the user-facing
   message and README ("trust ... is copied into the provider profile as
   usual", `README.md:94-98`) overstate it: a fresh provider profile must first
   be created by an interactive launch before unattended delegation can start.
   Usability/documentation issue only.

4. **POSIX exact matching is strict but can false-negative.** `require_folder_trust`
   compares `os.path.normcase(str(Path(project).resolve()))` against stored keys
   (`delegate.py:459-485`; `_find_project_key` at `:406-409`). On POSIX
   `os.path.normcase` is the identity, so matching is exact string equality —
   this is the desired "exact root" behavior and means a parent/sibling can
   never satisfy it. Because `Path.resolve()` follows symlinks, a project
   reached through a symlink whose stored key is the symlink path, or a case
   difference on a case-insensitive POSIX filesystem (macOS), fails closed
   rather than matching. Safe, but a possible false negative; documented here as
   a limitation, not a bug.

### Informational / limitations

5. **Child runs the installed package, not the working tree.** `here_command`
   runs `sys.executable -P -m agent_sync ... --unattended`
   (`delegate.py:488-501`). `-P` keeps a planted package off `sys.path`, but it
   also means the spawned/returned launcher imports the *installed* agent-sync.
   If an installed version predates `--unattended`, the child fails with an
   argparse error after the parent already prepared/copied trust. This fails
   closed (nonzero exit, no report, console kept) but is a stale-install
   integration risk, not new to TASK-020.

6. **Exit 0 + any report can auto-close a task the agent says it failed.** The
   unchanged gate `may_skip_pause` closes only on `exit_code == 0 and
   has_report` (`delegate.py:572-586`), while the prompt instructs the agent to
   `finish` "also if you could not complete" (`delegate.py:74-78`). TASK-020
   deliberately left the gate in place (D24/TASK-016), so this is a residual
   risk amplified by unattended mode, not a defect against this task.

7. **`dontAsk` / `--permission-prompts none` were not live-verified here.**
   TASK-019 recorded that Claude Code 2.1.339 supports `-p/--print`,
   `--permission-prompts`, and `--permission-mode dontAsk`
   (`Docs/Handoffs/TASK-019-live-console-auto-close-diagnosis.md:187-203`). The
   tests assert only the argv shape with a mocked `claude`. If a version rejects
   either flag, print mode exits nonzero with no report, so the console is kept
   and the slot released (fail closed), but the run does not work. Re-verify
   live when model sessions are permitted.

## Requirement trace

### CLI / MCP launch and shared validation
- CLI exposes `--unattended` (`cli.py:393-398`); `--list --unattended` is
  rejected as a usage error (`cli.py:973-980`).
- `AGENT_SYNC_UNATTENDED` is honored only when exactly `"1"`; any other value
  or absence keeps the interactive default (`delegate.py:96-100`). This rule is
  shared by CLI and MCP because both go through `prepare()`
  (`delegate.py:818-846`; MCP `_delegate` at `mcp_server.py:307-333`).
- The MCP `delegate` tool takes no `unattended` argument (`mcp_server.py:115-131`);
  an attempt is rejected as `unknown argument` (`:263-284`, test
  `test_unattended_is_not_a_tool_argument`).
- The Codex table forwards `AGENT_SYNC_UNATTENDED` by name
  (`mcp_server.py:211-215`) and instructions/README state the opt-in is the
  user's, not the calling model's (`mcp_server.py:76-79,109-113`;
  `README.md:179-183`).

### Windows child and POSIX command
- `here_command` carries `--unattended` into both launchers
  (`delegate.py:488-501`); `launch` passes it to the Windows `CREATE_NEW_CONSOLE`
  child and into the returned POSIX result (`delegate.py:858-884`).
- Env opt-in also reaches the child via the inherited environment
  (`launch`, `:874-878`), and the flag is passed explicitly when it came only
  from `--unattended`. Tests: `test_windows_child_argv_carries_the_flag`,
  `test_env_opt_in_reaches_the_windows_child`, `test_posix_command_carries_the_flag`.

### Opt-in defaults
- Interactive is the default: `unattended_requested(False)` is false unless the
  env is exactly `"1"` (`delegate.py:96-100`); the interactive argv contains no
  `-p` and no permission flags (test
  `test_interactive_default_has_no_print_or_permission_flags`). Parameterized
  resolution covers `None/0/""/true/yes` and flag-over-env
  (`tests/test_delegate.py:1839-1854`).

### Exact root trust
- Enforced in `prepare()` before any launch (`delegate.py:839-846`) and again in
  `run_here()` immediately before `_run_claude` (`delegate.py:654-658`), so the
  actual launcher re-checks after the POSIX command (or Windows child)
  re-enters `delegate`.
- `require_folder_trust` reads the profile claude will use — the provider
  profile, or the main profile for a `native` provider
  (`delegate.py:451-456,459-485`). Read failures (`OSError`, invalid JSON,
  bad encoding) raise; a non-dict `projects`/entry or any value other than a
  literal `true` raises; a parent's trust does not cover a child
  (`tests/test_delegate.py:1908-1995`).
- Main profile is never modified (`copy_folder_trust` reads only
  `~/.claude.json`; test `test_main_profile_untouched` and
  `test_prepare_copies_main_trust_then_verifies` assert byte-identity).
- A provider profile equal to `~/.claude` is rejected at config validation
  (`delegate.py:206-210`).
- **Preflight print/write (task priority):** no print during preflight; the
  copy **does write** during preflight (finding 2).
- **JSON machine-readability (task priority):** `prepare`/`launch` are silent;
  on `--json` the only stdout is the JSON document (`delegate.py:908-911`),
  and failures go to stderr via `_fail` (`cli.py:1182-1185`). One pre-existing
  gap unrelated to unattended: `delegate --here --json` prints human text, not
  JSON, because the `--here` branch returns before the JSON check
  (`delegate.py:896-907`).
- **POSIX normalization (task priority):** exact (`os.path.normcase` is the
  identity on POSIX), so no over-broad match; symlink/case/Unicode variants
  fail closed (finding 4).

### Permission prompts / approval semantics
- Print-mode argv is `-p <prompt> [search args] --permission-mode dontAsk
  --permission-prompts none ... --allowedTools FINISH_TOOLS`
  (`delegate.py:626-632,635-638`). No `bypassPermissions` /
  `--dangerously-skip-permissions`; tests assert their absence
  (`tests/test_delegate.py:2035-2060`).
- The only pre-approved tool is `Bash(agent-sync finish *),PowerShell(agent-sync finish *)`
  (`delegate.py:79-80`); writes, shell and unrelated tools are not broadly
  authorized. Existing user-approved rules are retained by `dontAsk` as the
  task requires, so unattended runs depend on the profile's existing allow
  rules (`README.md:87-92`).
- No `--allowedTools` is added when there is no delegation
  (`test_without_delegation_no_pre_approval`), so the finish pre-approval is
  scoped to runs that can report.
- `AGENT_SYNC_UNATTENDED` is stripped from claude's environment by
  `build_claude_env` (`delegate.py:299-303`); tests assert it is absent
  (`:2060,2240`).

### Report / exit semantics and "no termination after report"
- `run_here` waits for the process (`_run_claude(...).wait()`, `:552-561`) and
  never terminates Claude after a report; there is no timeout/kill path.
- The report is read only in the `finally`, after the process has exited and
  after the `with tracked, slot` block has released its lock/slot
  (`delegate.py:651-669`). `completion.find_report` opens the database
  strictly read-only and never migrates (`completion.py:241-256`).
- Exit 0 + report skips the pause; nonzero exit, exception (`code is None`), or
  missing report keeps the console open (`delegate.py:660-669`;
  `tests/test_delegate.py:2084-2140`). A failed trust preflight leaves the
  console inspectable and releases the slot (`:2084-2103`).
- The finish instruction is appended only when a delegation ID exists
  (`delegate.py:623-624`).

### Provider capacity
- `_session_slot` holds the provider's slot (`delegate.py:519-533`); it is
  entered inside `with tracked, slot` before `_run_claude` and released when
  the process exits (`:653-659`). On Windows the child holds it; the parent
  returns after spawning. A trust failure inside the block releases the slot
  (`tests/test_delegate.py:2084-2103`).

### No nested delegation
- `_refuse_nested` runs first in `prepare` (`delegate.py:772-777,827`), and the
  delegated process receives `AGENT_SYNC_DELEGATED=1` from `build_claude_env`
  (`delegate.py:304-305`). The MCP server uses the same `prepare`, so a nested
  CLI or MCP delegation is refused (`tests/test_mcp.py:712-714`). The
  unattended opt-in is not re-forwarded to claude (stripped), so it cannot be
  used to start a second unattended session.

### Old call sites / config behavior
- `run_here` has one production caller (`delegate.run`, `:901-907`); `prepare`
  has two (`delegate.run` `:892-895`; `mcp_server._delegate` `:307-312`); no
  caller is missing the new parameter. `here_command` has one caller
  (`launch`, `:862-864`).
- `copy_folder_trust` still reads the main profile read-only and rewrites only
  the provider profile atomically; a locked/unreadable target becomes a note
  (and, if trust is still absent, a fail-closed error). Concurrent writers can
  lose a concurrent update because the copy reads then rewrites the whole
  document, but it only ever sets an existing user trust decision.

## Tests run (actual results)

Environment: Windows 11, Python from the project venv, `python -m pytest`.

- `python -m pytest tests/test_delegate.py tests/test_mcp.py -q`
  → **349 passed, 4 skipped in 46.58 s**.
  Skips (all platform-conditional, none indicating failures):
  - `tests/test_delegate.py:556` — POSIX executable bit
  - `tests/test_delegate.py:599` — symlinks not permitted on this system
  - `tests/test_delegate.py:1330` — POSIX prints the `--here` command
  - `tests/test_delegate.py:2345` — POSIX prints the `--here` command
    (the POSIX unattended-command test)
- Unattended-focused subset
  (`-k "unattended or Unattended or folder_trust or print_argv or print_mode or permission or env_opt_in"`)
  → **46 passed, 1 skipped, 306 deselected in 6.40 s**.

No test was added or modified by this review.

## Limitations of this review

- No live model session was started, so the real Claude Code acceptance of
  `-p`, `--permission-mode dontAsk`, and `--permission-prompts none` was not
  exercised here (it rests on TASK-019's help-output finding). The mocked tests
  verify argv shape and fail-closed wiring only.
- No POSIX runtime was available; POSIX behavior is verified by static reading
  and the POSIX-conditional tests, which are skipped on Windows.
- The TASK-020 handoff is absent, so this review could not audit the
  implementer's own test/limitation record.
- The working tree is cumulative and uncommitted relative to `HEAD`, so
  attribution of individual hunks to TASK-020 versus earlier tasks was done by
  reading the code; only the TASK-020-relevant behavior was reviewed.

## Unresolved issues / recommendations (no changes made)

- Clarify in the code/README that `--unattended` (including `--json` and the
  POSIX non-launch path) may rewrite the provider profile's `.claude.json` to
  copy already-granted main-profile trust (finding 2).
- Improve the fresh-profile message so it says an interactive
  provider-profile launch must exist before trust can be copied (finding 3).
- Consider documenting the symlink/case false-negative behavior of exact POSIX
  matching (finding 4).
- Re-verify the three Claude flags live once model sessions are permitted
  (finding 7).

## Conclusion

The TASK-020 implementation matches the task and D24's new unattended
exception: explicit opt-in only, exact-root trust fail-closed before print
mode, deny-on-prompt with only the narrow finish pre-approval, no bypass, no
post-report termination, slot release tied to process exit, JSON-free
preflight stdout, and no nested delegation. The remaining items are a missing
handoff, a bounded preflight write side effect, documentation gaps, and
live-verification limitations — no critical or high-severity defect was found.
## Integration after review

The implementation handoff arrived before integration. Codex removed the unattended preflight trust write, retained the actual launcher trust check, and updated the tests and documentation to require existing trust in the execution profile. The installed package and live provider behavior are separate from the checkout tests.

