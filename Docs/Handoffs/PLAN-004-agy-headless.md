# PLAN-004 handoff: agy headless delegation plan

Task: `Docs/Tasks/PLAN-004-agy-headless.md`
Date: 2026-12-09
Status: complete (plan only). No implementation changes.

## What I did

- Read AGENTS.md, Docs/Architecture.md (D24–D31), the SESSION-2026-12-09
  state handoff, the SEARCH-006 terms research, the TASK-035 handoff, and
  `delegate.py`, `hooks.py`, `mcp_server.py`, `main_session.py`,
  `completion.py`, `installer.py`, `locks.py`, `cli.py`,
  `data/providers.json`, plus the fake-claude fixture conventions in
  `tests/test_delegate.py`.
- Wrote `Docs/Plans/PLAN-004-agy-headless.md`: goal/non-goals and a
  terms-compliance analysis with an explicit terms gate, user notice and
  fail-closed path; current state with file/function citations; a runner
  dispatch design inside `delegate.py` (executable discovery, env builder,
  command construction, mode equivalents, finish/wait reuse, timeouts,
  `google` slot cap, availability preflight and route flip); security
  section; Phases 0–5 (verification-only spike first) each with files,
  tests, acceptance and route tier; a fake-`agy` test strategy and a
  15-item manual verification checklist; 9 risks, 13 open questions each
  with a verification procedure and fallback, 9 owner decisions; proposed
  Architecture.md wording as text only.

## Changed files

- `Docs/Plans/PLAN-004-agy-headless.md` (new)
- `Docs/Handoffs/PLAN-004-agy-headless.md` (this file, new)

No source, test, configuration, architecture or task file was modified.
Note: `src/agent_sync/delegate.py` and `tests/test_delegate.py` already had
uncommitted changes from another session (secret-name stripping in
`build_claude_env`); I read the working-tree state and left it untouched.

## Assumptions

- The only source-confirmed agy invocation is headless `agy -p`
  (Antigravity Terms §6 / FAQ via SEARCH-006). Every other flag or behavior
  is marked [to verify] in the plan; nothing was invented.
- The delegation lock, slot queue, `task_started`, pause/auto-close gate
  and `wait` outcomes are runner-agnostic (verified by reading
  `completion.py` and `locks.py`), so the plan reuses them unchanged.
- The `google` provider stays `native: true` (no key_env); agy authenticates
  itself. The plan proposes stripping secret-looking env vars for agy too,
  with owner-approved named exemptions only if verification shows agy needs
  one.

## Could not verify

- No real `agy` install was available to this session, and the task forbids
  implementation changes, so all runtime questions (headless syntax, model
  IDs, effort control, approval prompts vs hook `allow`, headless hook
  coverage, env propagation to `run_command` and MCP children, exit codes,
  cwd anchoring, AGENTS.md pickup, kill behavior) remain open questions
  Q-1…Q-13 with a Phase 0 verification procedure. I did not run agy, did not
  open any `~/.gemini` credential material, and made no network calls.
- The terms position is as recorded in SEARCH-006 (retrieved 2026-12-09);
  the plan requires a re-check (T-1) before implementation.

## Tests

None applicable: this is a documentation-only task; no code changed, so no
pytest suite is relevant. The plan itself specifies the test strategy for
the implementation phases (fake `agy` executable fixture mirroring
`bin_dir`/`RECORDER`/`dcli`, plus the manual checklist).

## Acceptance check (task card)

- In-depth plan, no code changes: yes.
- All 8 required contents present: yes (plan Appendix B maps each to a
  section).
- Hard constraints respected: terms gate + notice + fail-closed (plan §1.3);
  no credential handling/proxying (§1.2, §4); stdlib only, no AgentSync
  network (§4); Windows/POSIX (§3, §6); unverified facts listed as open
  questions with verification procedures (§7.2); no invented flags; D24
  validation/fail-closed and no-nesting preserved (§3.7, §3.8).
- Only the two allowed files created: yes.
- Both files read back after saving: done before publishing.
- `agent-sync finish "agy plan drafted"`: run as the final step.

## Unresolved issues for the delegating agent

- Owner decisions D-1…D-9 (plan §7.3) are needed before Phase 1; the most
  consequential are D-5 (blanket-allow unattended safety / weaker sync if
  headless hooks do not fire), D-8 (gate availability on verified nesting
  guard) and D-3 (model/effort honesty of neon-t4).
- Phase 0 needs a real, logged-in agy install and the owner present; it
  cannot be delegated to an unattended strict run.