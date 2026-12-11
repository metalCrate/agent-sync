# Opt-in workspace search handoff

Moldarium exposes `search_registered_projects` on bound and unbound MCP
servers. The user lists workspace paths in `~/.moldarium/workspaces.json`
and labels each as a project or research workspace. The registry is read
on each request. A missing registry has no entries.

The tool returns at most three active records per workspace and at most
the requested overall limit. It merges candidates by local rank, with the
current workspace first on ties. The result labels the scope, type and
locator for each source and lists workspaces whose reads failed. Search
uses live matching when the indexed record set or digests differ from
the current database snapshot. The record revision comes from that
snapshot and the review flag accounts for evidence at the source locator.

The [setup guide](../Moldarium.md#search-across-workspaces) explains
registration and how to open a result with `knowledge_get`. The bound MCP
endpoint still takes the current workspace from its startup configuration.
Cross-workspace search accepts a query and limit, and the server-owned
registry determines the sources. A database override disables this tool
because it would otherwise direct different workspace paths to one database.

A live Windows smoke test used a temporary registry and found the existing
research export finding at revision 2 as `other_project` / `research`, and
the coding checkout decision at revision 1 as `this_project` / `project`.
The registry is opt-in. The smoke test left the user's actual registry alone.

The configured Codex MCP launch command lists the tool in a fresh process.
The Moldarium MCP and knowledge-index suites passed 55 Windows tests,
including unregistered and removed workspaces, partial availability, and
stale index candidates.
The full Windows suite passed 1,806 tests with 15 skips.
