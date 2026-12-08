# TASK-027 Fix Web Hub Audit Lows (L1, L2, L6)

Expected handoff: Docs/Handoffs/TASK-027-hub-audit-fixes.md

## Objective
Fix the three Low-severity web-hub and hub findings from the TASK-023 audit (`L1`, `L2`, `L6`).

## Relevant files
- `src/agent_sync/hub_web.py`
- `src/agent_sync/data/web/app.js`
- `src/agent_sync/hub.py`
- `tests/test_hub_web.py`
- `tests/test_hub.py`

## Architectural constraints
- `Docs/Architecture.md` D29 (loopback-only, read-only, no outbound requests, no DB creation/migration/writes).
- Python 3.11+ stdlib only; vanilla JS with `textContent` only (never `innerHTML`).
- Must work on Windows and POSIX.

## Allowed modifications
- `src/agent_sync/hub_web.py`
- `src/agent_sync/data/web/app.js`
- `src/agent_sync/hub.py`
- `tests/test_hub_web.py`
- `tests/test_hub.py`
- `Docs/Handoffs/TASK-027-hub-audit-fixes.md`

## Prohibited modifications
- Do not modify any other source, test, config, skill, or `Docs/Architecture.md` files.
- Do not commit or delegate further.

## Acceptance criteria
1. **L1 (`hub_web.py:388-394`):** `server_close` snapshots `cache.values()` (e.g. `list(...)` or under lock) so concurrent `/api/history` resolution insertions cannot raise `RuntimeError: dictionary changed size during iteration`.
2. **L2 (`data/web/app.js`):** Add a `hashchange` listener that re-reads `#t=` from `location.hash` and refreshes so pasting a new token fragment into an open tab does not stay 401.
3. **L6 (`hub.py:505-511`):** Add a regression test exercising `_WebLockDiscovery` eviction past 256 states, fix any defect exposed, and make the eviction comment match the actual eviction order.

## Required tests
- `python -m pytest tests/test_hub_web.py tests/test_hub.py`

## Stop conditions
- If a fix requires changing `core.py` or `Docs/Architecture.md`, stop and document the blocker in the handoff.
- Finish with `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-027-hub-audit-fixes.md`.
