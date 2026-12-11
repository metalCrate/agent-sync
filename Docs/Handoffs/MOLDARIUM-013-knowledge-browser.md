# Handoff · Workspace knowledge visualizations

**Status, 2026-12-11.** Complete and verified on Windows. All 7 research web HTTP/discovery tests pass, both JavaScript files pass `node --check`, the full regression suite passes (`1830 passed, 17 skipped`), and the live browser acceptance walkthrough passed on desktop and mobile (`390x844`) viewports against a disposable fixture. POSIX behavior remains unverified in this Windows session.

## Assignment and checkout

The user wants a tidy way to explore the knowledge Moldarium already holds and switch between representations. Their main workflow is development inside one project. A secondary workflow is finding a previously researched conclusion and checking its sources and revisions before reusing it. The implementation uses one workspace selector, a list or tree for browsing, and one detail panel with connections and history. The user asked for a visualization backbone. The current neighbor view represents explicit relationships as labeled, clickable rows.

- Use the **same working directory**, `C:\Users\PC\Desktop\VsCodePrograms\Z_CCode\moldarium`. Branch at handoff is `main`, HEAD `4a8f179`. The visualization work is uncommitted. A fresh clone of HEAD will miss it and several earlier features it depends on.
- Read [the task](../Tasks/MOLDARIUM-013-knowledge-browser.md), [architecture](../Architecture.md), and the root [agent instructions](../../AGENTS.md). Use Moldarium MCP `project_status` and `context` to resume. D29 covers loopback serving, read-only knowledge access and bounded history. Keep Python runtime dependencies within the standard library.
- Prior uncommitted work includes the importer, registry, telemetry, MCP, CLI and documentation. Several files touched here already contained earlier edits or were entirely untracked. Use `git status --short` along with direct file inspection. A plain `git diff` omits untracked files. Preserve that work when editing or preparing a commit.

## Implementation map

| Location | Current behavior |
| --- | --- |
| [research_web.py](../../src/agent_sync/research_web.py) | Extends the existing research importer server with three packaged library assets, a separate library workspace map, authenticated GET requests, and `discover_workspaces(project)` which enforces `workspace_registry.auto_registration_enabled(root)` on automatic discovery while preserving explicit `--project PATH` local selection. |
| [library.html](../../src/agent_sync/data/research_web/library.html), [library.css](../../src/agent_sync/data/research_web/library.css) | Workspace picker and filter above a two-column browser. List and Tree switch the left pane. Details, Connections and History switch the right pane (`#detail-panel`), with a `#detail-nav` bar for back-navigation and filter notices. Panes stack cleanly on narrow (`<= 680px`) viewports without horizontal overflow. |
| [library.js](../../src/agent_sync/data/research_web/library.js) | Builds DOM nodes using text content. Updates `aria-current` in place without rebuilding `#items` (preserving Tree collapsed state, keyboard focus, and scroll position). Tracks connection-hop history (`← Back to ...`), flags targets hidden by the active filter with a `Show in list` action, disambiguates duplicate workspace names by parent folder, recovers on `hashchange`, and discards late responses via request counters. |
| [index.html](../../src/agent_sync/data/research_web/index.html), [app.css](../../src/agent_sync/data/research_web/app.css), [app.js](../../src/agent_sync/data/research_web/app.js) | Adds shared navigation to the importer, carries the run token in the URL fragment when switching pages, and explains when no import destination exists. The existing report upload form remains at the root URL. |
| [core.py](../../src/agent_sync/core.py), [knowledge.py](../../src/agent_sync/knowledge.py) | Adds optional keyword `latest` to the history reader. Existing calls still obtain chronological history. A limited call selects the newest rows in SQL and returns them in chronological order. The web handler requests 50, and the UI displays newest first. |
| [test_research_web.py](../../tests/test_research_web.py) | Covers upload, authorization, file limits, CLI `--web` (with and without `--project`), selected-workspace isolation, revision ordering, disabled stale registry opt-out + ID-guessing rejection, and independent import vs. library workspace lists. |

### Data and navigation contract

- Start via `moldarium research import --web`. Default launch discovers research import destinations and also adds initialized registered workspaces to the knowledge picker. Explicit `--project PATH` scopes both lists to that path. Import destination IDs and library IDs belong to separate lists. Do not copy IDs between APIs. A registered development project can legitimately appear under Knowledge without appearing in the default import picker.
- Open the complete localhost URL printed by the new process and choose **Knowledge**. Both pages use the same origin. The fragment supplies the existing `X-Moldarium-Import` header for authenticated reads. Avoid saving the printed token in documentation, tests, or commits. The previous chat had an importer running before these edits. Refreshing an old server cannot load new Python routes. Start a fresh process from this checkout when testing.
- `GET /api/library` lists workspace IDs, names and paths. `GET /api/library?workspace=ID` returns the selected workspace's current records, including inactive ones, and relative report paths. `GET /api/library?workspace=ID&record=RECORD_ID` reads up to 50 revisions. Reads use `AgentSync.open_readonly` and check schema compatibility. Report discovery lists supported files directly inside `Docs/Reports` and checks resolved paths. There is no report body download or preview endpoint.
- The list filters locally over statements, IDs, report names/paths, record file references and evidence strings. The tree groups the same filtered items under Workspace → Records / Reports. Switching representation preserves the filter and selected item. Changing workspace clears both.
- Connections use stored `files`, `contradicts` and `superseded_by` fields and derive inverse links within the selected workspace. A report can show all records pointing to it. A known target can be selected. An unresolved file reference appears as text. Free-form evidence is shown in Details. There are no inferred semantic links. History belongs to a selected record. Reports have Details and Connections.
- This version reads the selected workspace on demand. It adds no global knowledge database, filesystem-wide scan, cross-workspace graph, graph layout dependency, telemetry event, or schema migration. The separate legacy hub under `data/web` was outside this change.

## Verification completed

From the repository root on Windows (Python 3.13):

```powershell
& 'C:/Users/PC/AppData/Local/Programs/Python/Python313/python.exe' -m pytest -n 0 -q tests/test_research_web.py
node --check src/agent_sync/data/research_web/library.js
node --check src/agent_sync/data/research_web/app.js
& 'C:/Users/PC/AppData/Local/Programs/Python/Python313/python.exe' -m pytest -q
```

- Focused research web tests: **7 passed** (`tests/test_research_web.py`), covering asset serving, auth/Origin/Host checks, upload limits, selected-workspace isolation, SQL `latest` history ordering, CLI `--web` launch paths, stale disabled registry opt-out (both `project` and `research` entries) with ID-guessing rejection, explicit `--project` override, and independent `/api/workspaces` vs. `/api/library` allowlists.
- JavaScript syntax checks: `library.js` and `app.js` exited 0 with no errors.
- Full regression suite: **1,830 passed, 17 skipped** in 49.38s.
- Live browser acceptance walkthrough (built-in Chromium webview, desktop and `390x844` mobile viewports, disposable scratch fixture with 3 workspaces including duplicate display names, a 2-revision record, explicit `files`/`contradicts`/`superseded_by` relationships, an unresolved file path, Unicode & HTML-like text, and an empty workspace):
  - **Pass:** Import ↔ Knowledge navigation preserves the session fragment and authorization.
  - **Pass:** Duplicate workspace names disambiguate cleanly as `Alpha Research (set_a)` / `Alpha Research (set_b)` with full paths in `title`.
  - **Pass:** HTML-like text (`<b>not-html</b>`, `<b>literal html evidence</b>`) and Unicode (`日本語 café`, `αβγ 'quote'`) render literally with zero injected HTML elements.
  - **Pass:** Filtering, List ↔ Tree switching, and selecting items preserve filter text, selection, and collapsed Tree branches.
  - **Pass:** Connections show directed labels, unresolved paths as plain text, clickable known targets, `← Back to ...` recovery, and `"Hidden by current filter"` + `"Show in list"` when hopping to a filtered-out target.
  - **Pass:** History renders newest first (`Revision 2` above `Revision 1`) and is hidden for reports.
  - **Pass:** Empty workspace, zero-result filter, and unauthorized `/library` (HTTP 403 + disabled controls) render clear states; adding the token fragment via `hashchange` auto-authorizes without a reload.
  - **Pass:** Mobile `390x844` stacks panels vertically with zero horizontal overflow and clean wrapping of long record IDs.

## Remaining notes

- POSIX (Linux/macOS) test and browser runs remain unverified in this Windows session.
- If a workspace grows to thousands of records, evaluate pagination or lazy connection indexing on a representative dataset.
