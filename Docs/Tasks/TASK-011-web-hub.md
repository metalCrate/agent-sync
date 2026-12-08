# TASK-011 Local web hub and history

Expected handoff: Docs/Handoffs/TASK-011-web-hub.md

## Objective

Ship the first two milestones of PLAN-003: a read-only local web dashboard and
searchable task, session, and event history. Implement in the current checkout.
The user approved this loopback-only browser UI. No external network calls,
lineage tracking, agent tree, schema migration, or web actions that change data.

## Read first

AGENTS.md, Docs/Architecture.md, Docs/Handoffs/PLAN-003-local-web-hub.md, README
hub section, and the relevant code/tests. Preserve every existing in-progress
change, especially the completion, review, context and Exa changes. The plan is
a draft: requirements and review corrections below take precedence.

## Required behavior

- Offer agent-sync hub --serve with optional --port and --no-open, sharing
  root selection (--project or --all). Existing hub text/JSON/watch/registry
  semantics remain intact. Browser launch should be optional, port 0 default,
  print the URL, handle Ctrl+C, and avoid moving the project DB or schema.
- The server binds ONLY 127.0.0.1, reads existing project databases read-only,
  and serves only fixed bundled assets and GET routes. Use standard library,
  local HTML/CSS/JS, no CDN. No writes or arbitrary filesystem path lookup
  from browser inputs. Validate Host and reject a foreign Origin, avoid CORS,
  set an appropriate restrictive CSP, and render untrusted text with textContent.
  Handle malformed queries, unavailable databases and unknown routes cleanly.
- Design for a human first: a project selector/navigation, a compact overview,
  and history tabs for task reports, sessions, and activity. Provide genuine
  search, pagination, status labels and drill-down details including handoff
  and review evidence where present. Use semantic accessible controls,
  responsive styling and honest empty, loading and error states. Distinguish
  report, self-reported verification, and separate review records. Never
  imply a lock-held session is certainly running or a report is verified.
- Keep the history views bounded at the backend, with SQL SELECTs in core
  (or a small core read module), independent capped pages and stable cursors
  for tasks, sessions and events. A page may show individual reports with
  their delegation ID, preserving repeated reports. Search relevant text
  fields server-side using parameter binding. Avoid using the recent ten
  activity events as all history. Avoid unbounded history on every browser
  poll; bound the overview too or explain a concrete bound/tradeoff.
- Refresh the live overview with a lightweight periodic request independently
  of event revision. Session, time-based staleness and delegation lock state
  can change without any event. Disconnected refreshes keep the last good
  view. Avoid polling large history pages. Deduplicate project roots sharing
  a DB and retain per-project error isolation.
- Update README with launch and usage. Add focused tests as necessary for
  server/HTTP, browser-data reads, compatibility and SQLite read-only behavior.

## Allowed files and handoff

Edit src/agent_sync/cli.py in the hub area, hub.py, core.py (read methods only),
new hub_web.py or ui_server.py, bundled files under src/agent_sync/data/web,
README hub section, and tests/test_hub.py plus new tests dedicated to this
feature. Leave existing working-tree changes and other files intact. Do not
edit Architecture.md or AGENTS.md; integrator records the scoped decision.
Do not start other agents, commit, or install software.

Run focused hub/web tests and explain actual results. An extra full-suite run
is unnecessary here; the integrator will run regression and browser checks.
Write Docs/Handoffs/TASK-011-web-hub.md only as the report with files, usage,
verification and unresolved limitations. Read it back, then call
agent-sync finish "TASK-011 web hub ready for review".
