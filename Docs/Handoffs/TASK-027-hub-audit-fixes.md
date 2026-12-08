# TASK-027 — Fix Web Hub Audit Lows (L1, L2, L6)

**Status:** Complete. All three audit Lows are fixed or explicitly resolved, each with a regression test. Required tests green.

## Changed files

| File | Change |
| --- | --- |
| `src/agent_sync/hub_web.py` | L1: `HubServer.server_close` iterates a snapshot of the cache |
| `src/agent_sync/data/web/app.js` | L2: `hashchange` listener re-reads `#t=` and refreshes |
| `src/agent_sync/hub.py` | L6: eviction comment now matches the real eviction order (no code defect found) |
| `tests/test_hub_web.py` | New L1 and L2 regression tests |
| `tests/test_hub.py` | New L6 eviction regression test |

No other files were modified; `Docs/Architecture.md`, `core.py`, config and skill files are untouched.

## L1 — `server_close` cache iteration race

`hub_web.py:388-398`. `/api/history` resolves `?project=` through `hub.project_index(..., cache=self.server.cache)`, which inserts the cached resolution (`_RESOLUTION_CACHE_KEY`) **without** `_overview_lock`. While `server_close` held `_overview_lock` and iterated the live `cache.values()` view, such an insertion raised `RuntimeError: dictionary changed size during iteration` and leaked the shutdown path.

Fix (`hub_web.py:396`): `for entry in list((cache or {}).values()):` — a snapshot taken before any `close()` runs. A comment records why the lock alone is insufficient.

Regression test `tests/test_hub_web.py:859` (`test_server_close_snapshots_cache_against_concurrent_insertion`): builds a real `HubServer`, installs a `_WebLockDiscovery` subclass whose `close()` blocks on an event, starts `server_close()` in a thread, inserts a cache resolution key while close is blocked, then releases. Verified that the **old** implementation raises `RuntimeError` under exactly this interleaving (scratch reproduction) and the new one completes cleanly.

## L2 — pasted token fragment left the tab on 401

`app.js`. `bootstrapToken()` only ran once in `init()`, so pasting a new `#t=` fragment into an already-open tab changed the URL but kept the old token.

Fix:
- `refreshForTokenChange()` (`app.js:711-724`) re-reads the fragment via `bootstrapToken()`, returns early for unrelated hash changes (e.g. the `#main` skip link), and otherwise resets history, announces the change, and re-polls the overview.
- On the next successful overview poll the previously loaded (or errored) history page is reloaded once (`reloadPending`, `app.js:376` + `app.js:622-625`). If the first poll fails, the flag persists and fires on the next good poll.
- Listener registered at `app.js:815`.

Test `tests/test_hub_web.py:850`: asserts the bundled `app.js` contains the `hashchange` listener and `bootstrapToken`, and contains no `.innerHTML` (text-only DOM contract). This is a static guard, not a browser test (see Limitations).

## L6 — `_WebLockDiscovery` eviction past 256 states

`hub.py:505-512`. `capacity = WEB_LOCK_PROBE_LIMIT * 4` (256). The branch was untested. A test exercising it found **no functional defect**: after refill the cache stays at exactly capacity, ended (`"ended"`) states are evicted before non-ended ones, and within each group the earliest-inserted entry goes first (a successful probe pops and reinserts its entry, so live/unknown locks move to the back). The 20 live locks survive every eviction.

The actual defect was the comment, which claimed recency semantics ("retain the newest observations") rather than the real rule. It now states the order exactly (`hub.py:505-508`): ended history first, earliest-inserted first within each group, probed entries move to the back, live/unknown are last to be dropped.

Regression test `tests/test_hub.py:406` (`test_web_lock_discovery_eviction_past_capacity`): deterministic fake `os.scandir` over `capacity + 100` lock files, fake `_lock_state` marking the newest 20 as live; drives `refresh()` until eviction and live discovery complete. Asserts `len(states) <= capacity` after every refresh, that more ids were observed than retained, that every dropped id was ended history, and that all live ids survive.

Note (bounded, not a defect): once the directory holds more lock files than capacity, an evicted ended entry can be re-probed on a later directory pass. This stays within `WEB_LOCK_PROBE_LIMIT` probes per refresh, so the work remains bounded; it is documented by the test rather than changed.

## Tests

Required: `python -m pytest tests/test_hub_web.py tests/test_hub.py` → **97 passed**.

Full suite (`python -m pytest -q`): **1121 passed, 13 skipped, 3 failed**. The three failures are outside this task and untouched by it:
- `tests/test_mcp.py::TestSkill::test_codex_skill_content` — deterministic, pre-existing mismatch between `data/codex_skill.md` and `data/delegate_skill.md` wording (the TASK-024 L4/P1.1 work; both files are modified in the working tree but were not touched here).
- `tests/test_delegate.py::TestDelegateHereCLI::test_here_records_args_and_env` and `tests/test_provider_queue.py::test_capacity_under_contention` — both pass in isolation and on re-run; they fail only under full-suite load (test-order/timing sensitivity), unrelated to the hub.

`node --check src/agent_sync/data/web/app.js` passes.

## Constraints and limitations

- D29 preserved: loopback-only, read-only, no outbound requests, no database creation/migration/writes. The L1 test only binds a loopback socket and closes it.
- Python 3.11+ stdlib only; no new dependencies. `Path`/`os.scandir` usage is Windows- and POSIX-safe.
- Vanilla JS, `textContent` only; the new test enforces no `.innerHTML`.
- L2 has no real browser/DOM test in this environment (no JS test runner in the project). The handler logic was reasoned through and the bundle statically guarded; a browser smoke check of "paste a new `#t=` → overview/history recover without reload" is still recommended before release.
- No Architecture change was needed; no blocker.
- No commit, no delegation.