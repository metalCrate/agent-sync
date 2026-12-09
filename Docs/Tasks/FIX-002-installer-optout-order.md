# FIX-002 Installer: hook file and opt-out must not diverge

Expected handoff: Docs/Handoffs/FIX-002-installer-optout-order.md

## Objective

In `src/agent_sync/installer.py`, `uninstall` writes the cleaned hook file
(around line 304) and only afterwards records the opt-out with
`set_setup_opt_out(...)` (around line 305). If recording the opt-out raises
(read-only or locked `setup_opt_out.json`, common on Windows, or a malformed
opt-out file), the hooks are already removed but no opt-out exists, so the
cached startup setup re-installs them on the next command. The install path
(around lines 256-257) has the mirror problem: hooks are written, then the
raise hides the success and skips detection.

Fix: record the opt-out first for uninstall (so a failure leaves the hooks
untouched and the error surfaces), and for install clear the opt-out first,
then write the hooks; if the second step fails, the first must not leave the
project in a state the next startup setup silently undoes. Surface a clear
`error:`-style failure (existing error types) rather than a traceback.

Also, in `_remove_ours` (around lines 221-226), do not delete event lists or
the `hooks` object that were already empty before our removal (user-owned
containers); only delete containers that became empty because we removed our
own entries.

## Relevant files

- `src/agent_sync/installer.py`, tests for the installer under `tests/`

## Architectural constraints

- `Docs/Architecture.md` is authoritative. Python 3.11+, stdlib only; Windows
  (locked files, BOMs) and POSIX compatible.

## Allowed modifications

- `src/agent_sync/installer.py`
- tests for the installer (add tests only)
- `Docs/Handoffs/FIX-002-installer-optout-order.md`

## Prohibited modifications

- Every other file, especially `delegate.py`, `hub.py`, `hub_web.py`, `cli.py`,
  `completion.py`.
- Do not commit or delegate further.

## Acceptance criteria

1. When recording the opt-out fails, `hooks uninstall` leaves the hook file
   unchanged and reports an error; a later startup setup does not re-add hooks.
2. Pre-existing empty `"Stop": []` / `"hooks": {}` survive an uninstall.
3. Regression tests cover both; all installer tests pass.

## Required tests

- `python -m pytest tests/ -q -k "installer or setup or hooks"`

## Stop conditions

- If the fix would change behaviour documented in `Docs/Architecture.md`, stop
  and describe it in the handoff.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/FIX-002-installer-optout-order.md`.
