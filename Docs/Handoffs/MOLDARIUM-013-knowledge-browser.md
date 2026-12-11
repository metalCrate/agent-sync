# Handoff · Workspace knowledge visualizations

**Status, 2026-12-11.** The first implementation is in the working tree. All five research web HTTP tests pass on Windows, and both JavaScript files pass syntax checks. No browser interaction, visual inspection, full regression suite, or POSIX run has been verified for this change. The next agent should pick up at **Resume here** below.

## Assignment and checkout

The user wants a tidy way to explore the knowledge Moldarium already holds and switch between representations. Their main workflow is development inside one project. A secondary workflow is finding a previously researched conclusion and checking its sources and revisions before reusing it. The implementation uses one workspace selector, a list or tree for browsing, and one detail panel with connections and history. The user asked for a visualization backbone. The current neighbor view represents explicit relationships as labeled, clickable rows.

- Use the **same working directory**, `C:\Users\PC\Desktop\VsCodePrograms\Z_CCode\moldarium`. Branch at handoff is `main`, HEAD `4a8f179`. The visualization work is uncommitted. A fresh clone of HEAD will miss it and several earlier features it depends on.
- Read [the task](../Tasks/MOLDARIUM-013-knowledge-browser.md), [architecture](../Architecture.md), and the root [agent instructions](../../AGENTS.md). Use Moldarium MCP `project_status` and `context` to resume. D29 covers loopback serving, read-only knowledge access and bounded history. Keep Python runtime dependencies within the standard library.
- Prior uncommitted work includes the importer, registry, telemetry, MCP, CLI and documentation. Several files touched here already contained earlier edits or were entirely untracked. Use `git status --short` along with direct file inspection. A plain `git diff` omits untracked files. Preserve that work when editing or preparing a commit.

## Implementation map

| Location | Current behavior |
| --- | --- |
| [research_web.py](../../src/agent_sync/research_web.py) | Extends the existing research importer server with three packaged library assets, a separate library workspace map, and authenticated GET requests. The running server keeps its workspace lists in memory. |
| [library.html](../../src/agent_sync/data/research_web/library.html), [library.css](../../src/agent_sync/data/research_web/library.css) | Workspace picker and filter above a two-column browser. List and Tree switch the left pane. Details, Connections and History switch the right pane. The panes stack on narrow screens. |
| [library.js](../../src/agent_sync/data/research_web/library.js) | Builds DOM nodes using text content. Handles workspace loading, search, selection, directed links, revision requests and empty/error states. Request counters discard late responses after the user changes workspace or record. |
| [index.html](../../src/agent_sync/data/research_web/index.html), [app.css](../../src/agent_sync/data/research_web/app.css), [app.js](../../src/agent_sync/data/research_web/app.js) | Adds shared navigation to the importer, carries the run token in the URL fragment when switching pages, and explains when no import destination exists. The existing report upload form remains at the root URL. |
| [core.py](../../src/agent_sync/core.py), [knowledge.py](../../src/agent_sync/knowledge.py) | Adds optional keyword `latest` to the history reader. Existing calls still obtain chronological history. A limited call selects the newest rows in SQL and returns them in chronological order. The web handler requests 50, and the UI displays newest first. |
| [test_research_web.py](../../tests/test_research_web.py) | Includes the new selected-workspace and history test alongside the existing upload, authorization, file-limit and CLI tests. |

### Data and navigation contract

- Start via `moldarium research import --web`. Default launch discovers research import destinations and also adds initialized registered workspaces to the knowledge picker. Explicit `--project PATH` scopes both lists to that path. Import destination IDs and library IDs belong to separate lists. Do not copy IDs between APIs. A registered development project can legitimately appear under Knowledge without appearing in the default import picker.
- Open the complete localhost URL printed by the new process and choose **Knowledge**. Both pages use the same origin. The fragment supplies the existing `X-Moldarium-Import` header for authenticated reads. Avoid saving the printed token in documentation, tests, or commits. The previous chat had an importer running before these edits. Refreshing an old server cannot load new Python routes. Start a fresh process from this checkout when testing.
- `GET /api/library` lists workspace IDs, names and paths. `GET /api/library?workspace=ID` returns the selected workspace's current records, including inactive ones, and relative report paths. `GET /api/library?workspace=ID&record=RECORD_ID` reads up to 50 revisions. Reads use `AgentSync.open_readonly` and check schema compatibility. Report discovery lists supported files directly inside `Docs/Reports` and checks resolved paths. There is no report body download or preview endpoint.
- The list filters locally over statements, IDs, report names/paths, record file references and evidence strings. The tree groups the same filtered items under Workspace → Records / Reports. Switching representation preserves the filter and selected item. Changing workspace clears both.
- Connections use stored `files`, `contradicts` and `superseded_by` fields and derive inverse links within the selected workspace. A report can show all records pointing to it. A known target can be selected. An unresolved file reference appears as text. Free-form evidence is shown in Details. There are no inferred semantic links. History belongs to a selected record. Reports have Details and Connections.
- This version reads the selected workspace on demand. It adds no global knowledge database, filesystem-wide scan, cross-workspace graph, graph layout dependency, telemetry event, or schema migration. The separate legacy hub under `data/web` was outside this change.

## Verification completed

From the repository root, the following commands succeeded during handoff preparation.

```powershell
& 'C:/Users/PC/AppData/Local/Programs/Python/Python313/python.exe' -m pytest -n 0 -q tests/test_research_web.py
node --check src/agent_sync/data/research_web/library.js
node --check src/agent_sync/data/research_web/app.js
```

Pytest reported **5 passed**. The added test starts a real loopback server and two temporary initialized workspaces. It checks asset availability, rejection of unauthenticated library reads and unknown workspace IDs, isolation of records and reports, and revision ordering. It also checks that a one-revision SQL limit returns the newest revision. The test verifies the source path returned to the frontend. It does not execute the JavaScript that turns the path into a clickable link.

## Resume here

1. **Check discovery and opt-out first.** Default library discovery in `research_web.serve` calls `load_workspaces` and `resolve_workspace`. The federated MCP search also checks `workspace_registry.auto_registration_enabled(root)` before exposing a registered workspace. The library currently lacks that policy check for stale entries. Review [the registration handoff](MOLDARIUM-012-auto-registration.md) and the MCP selector. Align automatic discovery with the intended opt-out, including entries that can also arrive from research destinations. Exercise explicit local selection separately. Add a regression test for a disabled workspace still present in the registry and verify its data cannot be retrieved by guessing a library ID.
2. **Exercise the normal launch path.** The HTTP fixture constructs `ResearchServer(roots)` directly. Cover default discovery with a research and a development workspace, default discovery with only development workspaces, and an explicit project alongside unrelated registrations. Verify the import picker and POST allowlist independently from the library picker. Check that the normal CLI runs this checkout's code if an older installed copy is also on PATH.
3. **Run an end-to-end browser pass on a disposable workspace.** Use two records with an explicit relationship, at least two revisions of one record, and a report referenced by both. Include an unresolved file path and a second empty workspace. Start a fresh server, open its printed URL and walk through the acceptance checks below. Keep fixture records out of the user's real knowledge databases.
4. **Address navigation problems seen in the browser.** Currently selecting an item rebuilds the results list. In Tree view this reopens branches and can lose keyboard focus. Following a connection can also select an item hidden by the current filter. Check keyboard focus, collapsed state, scroll position and where a mobile user lands after selection. Ensure that following an edge gives clear feedback about the new selection and keeps the originating context easy to recover.
5. **Verify scale and safety proportionately.** Each workspace fetch currently materializes all current record payloads, and Connections scans those records when opened. Tree and list rendering are client-side. Try a representative larger workspace before choosing pagination or caching. Report dates and free-form evidence do not imply an edge. Verify that long IDs, statements, Unicode, duplicate workspace display names and filenames containing HTML-like text render clearly as text.
6. **Run regressions and update this handoff.** Run the focused commands above, then `python -m pytest` with the repository's dev dependencies. Check the packaged or installed launch path for the new static assets if distributing this build. Record the browser, viewport, fixture, actual results and any remaining failures. POSIX behavior is still unverified in this Windows session.

### Browser acceptance walkthrough

| Action | Expected result |
| --- | --- |
| Switch Import → Knowledge → Import | Both pages retain access in the same local session. An authorized import still works against the selected destination. |
| Choose one workspace, type a source filename, toggle List / Tree | Matching records and the report remain visible. The same workspace, filter and selection survive the view change. Tree groups communicate where each item belongs. |
| Open a record, follow its report, then use an incoming reference | The record identifies the source, the report lists its referring records, and selecting a neighbor opens the correct detail. Contradictions and supersession show the direction in words. |
| Open record History, then quickly switch record or workspace | Revisions appear newest first and belong to the current selection. An older response cannot overwrite the new pane. History is hidden for reports. |
| Open an empty workspace, filter to zero results, and try an invalid session URL | Each state is understandable. Previous workspace data disappears. Authorization failures offer a route back via the printed full URL. |
| Use keyboard only and a narrow viewport | Controls have visible focus, panels remain reachable, long paths wrap, and the user can tell which workspace, item and view are active. |

The key outstanding deliverables are the discovery policy check, real browser verification, any resulting navigation fixes, and regression results. The HTTP implementation and frontend files are already available to continue from.
