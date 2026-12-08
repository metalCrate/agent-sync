# TASK-011B handoff — Local web hub browser interface

Status: complete (static verification only; live browser check pending integrator).

## Files created (the only files touched)

- `src/agent_sync/data/web/index.html` — semantic skeleton: top bar with
  connection status, project selector, overview section, history section
  (tablist, search form, tabpanel, pager), honesty footer, aria-live announcer,
  skip link. No inline scripts/styles/handlers (CSP-friendly); references only
  `/app.css` and `/app.js`.
- `src/agent_sync/data/web/app.css` — light, restrained dashboard theme: system
  fonts, white cards on gray, one blue accent, semantic badge tones
  (ok/warn/bad/muted), visible focus outlines, responsive grid that collapses
  to one column under 720px. No external assets, no CDN.
- `src/agent_sync/data/web/app.js` — all logic, plain ES5-compatible-style
  vanilla JS in an IIFE, `"use strict"`. No dependencies.
- This handoff.

No Python, tests, docs, architecture, user data or config were edited; existing
working-tree changes were left intact. Nothing installed, committed or
delegated.

## What was built

- **Overview** (`GET /api/overview`, polled every 5 s regardless of revision):
  per selected project, three cards — Sessions, Delegations, Recent activity —
  rendering the existing hub row structures (`agent_label`/`provider_host`/
  `state` session rows; `id`/`state`/`task`/`report`/`report_count`/`review`
  delegation rows; sanitized `Event.to_json` activity rows). Rows are native
  `<details>` disclosures with full metadata (timestamps, cursor, notified,
  unseen, edits, worktrees; report details, changed files, references).
  Errored projects show a status card (`missing`/`busy`/`needs_migration`/
  `newer`/`error`) with the server's error text; delegations still render
  because lock probing is independent of the DB. Empty sections distinguish
  "none recorded" from "unavailable — database not readable".
- **Honest labels** copied from `hub.py`: "active (no end recorded; liveness
  unconfirmed)", "stale? …", "started (lock held; may be queued)", "ended
  (lock released)", "unknown (no lock file)". Verification is always labelled
  self-reported — even `verified` renders as "verified (self-reported claim)"
  in warn tone, never green; missing verification says "a report is a claim,
  not proof". Reviews render as a separate "Review (separate record)" block
  (outcome pass/needs_changes/blocked, base/target, event ids) with an explicit
  note when the review covers an earlier report. Multi-report delegations note
  "N reports recorded; the latest is shown".
- **History** (`GET /api/history`, on demand only, never polled): tabs Tasks /
  Sessions / Activity with proper `role=tablist`/`tab`/`tabpanel`, roving
  tabindex and Arrow/Home/End keys. Server-side search (`q`) via a native
  search form; `limit=25`. Cursor pagination with a cursor stack: Next uses
  `next_cursor`, Previous refetches the stored previous cursor; neutral
  "Previous/Next page" labels because the contract does not guarantee sort
  order. Task rows render full report evidence plus the optional `review`
  object; session rows show session_id/agent/provider/model/started/ended
  ("no end recorded" badge when `ended_at` is null — never "running"); event
  rows reuse the activity disclosure. Loading, empty (with the active query
  echoed), and error states are distinct; errors show the server's
  `{"error": …}` message and a Retry that replays the exact failed request.
- **Project selection**: native `<select>` rebuilt only when the project list
  signature changes (so polling never disrupts keyboard use); selection is
  preserved across polls; a vanished selection falls back to the first
  project and resets history. Switching projects reloads history page 1 only
  if history was already loaded; otherwise it stays idle until demanded.
- **Disconnect behavior**: a failed poll keeps the last successful snapshot
  and shows "Disconnected — showing the last successful view from HH:MM:SS.
  Retrying…"; recovery announces via the live region. An in-flight guard
  prevents overlapping polls; polling pauses while the tab is hidden and
  resumes immediately on visibility. Stale history responses are discarded
  via a sequence counter.
- **Safety**: every dynamic string goes through `textContent` /
  `createTextNode` / `setAttribute`; zero `innerHTML` use (verified by grep).
  Handoff paths and references are displayed as plain monospace text, never
  links — no filesystem lookup from the browser. Only the two fixed GET
  endpoints are called; nothing changes data. `q`, project id and cursor are
  sent via `URLSearchParams` encoding.

## Verification actually run

- `node --check src/agent_sync/data/web/app.js` (node v24.22.3) → passed.
- Python `html.parser` pass over `index.html` → balanced tags, no duplicate
  ids; every `getElementById` target in `app.js` exists in the HTML.
- Grep: no `innerHTML` usage (one comment mention only), no `http(s)://`
  URLs in JS, no inline event handlers or styles in HTML.
- `git status` confirms only `src/agent_sync/data/web/` (3 new files) and
  this handoff were added by this task.

## Limitations

- **No live browser or server test was possible**: the TASK-011A backend may
  not exist yet and no browser automation is available without installing
  software (forbidden). Rendering, polling, pagination and disconnect
  behavior are verified by construction and static checks only. The
  integrator should smoke-test against the real server.
- History ordering is not specified by the contract; pager labels are
  deliberately neutral. If the backend pages oldest-first, "Next" still
  follows `next_cursor` correctly.
- Pagination is sequential (cursor stack); arbitrary page jumps are not
  possible with a next-cursor-only contract.
- Light theme only; no dark-mode variant.
- Overview assumes at most 24 rows per section as contracted; the browser
  does not re-truncate.
- The agent tree, lineage, and any write actions are out of scope and absent.

## Unresolved issues / notes for the integrator

- Confirm `/api/overview` projects carry the opaque `id` (the browser falls
  back to `root` if absent) and that history `next_cursor` is opaque and
  stable as contracted.
- History session rows use `agent`/`provider` (per contract) while overview
  session rows use `agent_label`/`provider_host` (per hub structure); the
  browser accepts both defensively.
- If the server's CSP forbids `'unsafe-inline'`, these assets comply as-is;
  they need only `script-src 'self'` and `style-src 'self'`.
- Event [17] (README external change) arrived during this task; README is
  outside this task's allowed files and was not touched.
