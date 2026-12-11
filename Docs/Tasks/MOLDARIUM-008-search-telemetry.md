# Evaluate workspace search usage

Expected handoff: Docs/Handoffs/MOLDARIUM-008-search-telemetry.md

Record usage of `search_registered_projects` by default in a separate
local SQLite database. Capture caller attribution, response size and token
estimate, query text, latency, outcomes and counts. Keep explicit overrides
for metrics without query text and for disabling telemetry. Search should
still respond when the telemetry store is unavailable.

Allowed files are the search telemetry module, Moldarium MCP server and
tests, setup guide, and this task's handoff. Verify that other MCP tools
stay outside this logging path and that the project databases remain
read-only during search.
