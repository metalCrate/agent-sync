# TASK-011A Local web hub server and history API

Expected handoff: Docs/Handoffs/TASK-011A-web-hub-server.md

Implement the server, CLI and bounded history backend from TASK-011-web-hub.md.
Read its requirements and repository instructions. Limit exploration to relevant
hub, core and CLI functions, then implement. Do not edit frontend assets. The
other agent builds them independently using the contract below. Own changes
only in src/agent_sync/cli.py (hub area), core.py (reads only), hub.py, new
hub_web.py, and new dedicated backend tests. Preserve the existing working
tree and legacy CLI output. Do not change docs beyond your handoff, install,
commit, run the full suite, or delegate. The integrator runs browser checks.

## Fixed browser contract

GET / serves index.html. GET /app.css and /app.js serve matching fixed files.
GET /api/overview returns {"projects":[{"id":"opaque project key","root":"display path","roots":[],"db_status":"ok","error":null,"revision":0,"sessions":[],"delegations":[],"activity":[]}]}. Use existing hub row structures and state values, bounded to at most 24 rows per section. The arrays may be empty. An errored project has the same shape. Delegations may have report and review; verification is self-reported, lineage is outside this task.

GET /api/history?project=<id>&kind=tasks|sessions|events&q=<text>&cursor=<opaque>&limit=25 returns {"items":[],"next_cursor":null}. Omit the cursor for the first page, pass next_cursor as returned. Task and event items are existing Event.to_json dictionaries (task filters type task_completed server-side). Task rows may carry an additional review object if available; the report references contain handoff:<relative path> and delegation:<id>. Session rows contain session_id, agent, provider, model, started_at and ended_at. API errors use {"error":"message"}. Browser text must be safe and no action changes data.

Reuse root selection and read-only opens. Serve only loopback, strict Host and
foreign-Origin validation, fixed routes/assets, no outbound calls or writes.
Use keyset pagination and bounded parameterized queries. Refresh overview
independently of event revision. Reuse snapshot rows without fetching all
history on each poll. Add focused tests and run them. First deliver runnable
server and API, then tests and handoff. Write only the named handoff as your
report and run agent-sync finish "TASK-011A web hub server ready".
