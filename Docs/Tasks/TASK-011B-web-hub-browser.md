# TASK-011B Local web hub browser interface

Expected handoff: Docs/Handoffs/TASK-011B-web-hub-browser.md

Build the browser interface for TASK-011-web-hub.md using bundled
src/agent_sync/data/web/index.html, app.css and app.js. Those assets and your
handoff are the only files you may edit. Do not edit Python, tests, docs,
architecture, user data or config. Do not install, commit or delegate.
Use the fixed contract below, so backend code need not exist to begin.

## Fixed browser contract

GET / serves index.html. GET /app.css and /app.js serve matching fixed files.
GET /api/overview returns {"projects":[{"id":"opaque project key","root":"display path","roots":[],"db_status":"ok","error":null,"revision":0,"sessions":[],"delegations":[],"activity":[]}]}. Use existing hub row structures and state values, bounded to at most 24 rows per section. The arrays may be empty. An errored project has the same shape. Delegations may have report and review; verification is self-reported, lineage is outside this task.

GET /api/history?project=<id>&kind=tasks|sessions|events&q=<text>&cursor=<opaque>&limit=25 returns {"items":[],"next_cursor":null}. Omit the cursor for the first page, pass next_cursor as returned. Task and event items are existing Event.to_json dictionaries (task filters type task_completed server-side). Task rows may carry an additional review object if available; the report references contain handoff:<relative path> and delegation:<id>. Session rows contain session_id, agent, provider, model, started_at and ended_at. API errors use {"error":"message"}. Browser text must be safe and no action changes data.

Build a compact overview and a proper searchable history with tabs for Tasks,
Sessions and Activity, meaningful empty/loading/error states, project
selection, pagination, and accessible details with report/handoff/review
evidence. Use a clean, legible responsive desktop dashboard with whitespace,
clear headings and restrained color. Native controls, keyboard access,
mobile layout, no CDN. Use textContent for untrusted text, no innerHTML with
data. Load history only on demand and poll live overview lightly regardless
of revision, retaining the last successful view on disconnect. The agent
tree is outside scope. Use only a few relevant reads and create the assets
promptly. Run safe JS syntax checks where possible and record limitations.
Write the named handoff and run agent-sync finish "TASK-011B web hub browser ready".
