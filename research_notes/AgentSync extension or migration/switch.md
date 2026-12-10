# Adoptable cross-project coding memory

## What can a local Basic Memory pilot replace?

### Takeaway

Basic Memory is the best candidate when the primary need is human-readable coding knowledge that agents can search and link across repositories. A pilot can point at dedicated folders of Markdown, register a local MCP server, and leave the AgentSync database in place.

### Cited Findings

- Local Basic Memory runs an MCP server and keeps notes in designated local folders. A project can be registered against an existing directory, including a repository's documentation folder. For a curated pilot, use a dedicated directory within each repository so scope is explicit. [Install](https://docs.basicmemory.com/local/local-install) · [Code project documentation](https://docs.basicmemory.com/how-to/project-documentation/)
- Search can span a supplied list of project names or IDs, or all projects, returning results ranked together and identified by project. Project-prefixed memory URLs and `project::note-path` relation targets support direct cross-project note links. Routing is available on each call and a call without `project` falls back to the default. [MCP tools](https://docs.basicmemory.com/reference/mcp-tools-reference) · [Memory URLs](https://docs.basicmemory.com/concepts/memory-urls#cross-project-references-in-links) · [Assistant guide](https://docs.basicmemory.com/reference/ai-assistant-guide)
- Codex integration docs show a local stdio subprocess for CLI, and localhost streamable HTTP for the app. A pilot therefore needs the local package or `uvx`, one client connection, and project registrations. Desktop HTTP adds a process to keep running. This machine's actual connector path was not tested. [Codex integration](https://docs.basicmemory.com/integrations/codex/)
- AgentSync exports records to JSON and imports that format back into AgentSync. Basic Memory's local project onboarding takes Markdown folders. The inspected docs do not describe an AgentSync-native importer. [AgentSync knowledge export](https://github.com/metalCrate/agent-sync#knowledge) · [Basic Memory local onboarding](https://docs.basicmemory.com/local/getting-started)

### Inferences

- Project setup effort is low for existing Markdown. For structured AgentSync records, export JSON, select a representative set of current accepted records and emit Markdown to a scratch pilot folder. Keep source record ID, revision, status, and anchor metadata in machine-readable fields and an origin link. Record source IDs in a manifest to make conversion repeatable. Keep AgentSync authoritative during the pilot and omit writeback or full migration.
- Note links address the note and expose its latest contents through the documented read path. The audited docs establish neither immutable AgentSync revision semantics nor automatic source-file freshness revalidation or equivalent user-only acceptance through local Basic Memory. The origin pointer allows AgentSync to supply those semantics when required.
- Try both same-title notes across projects and a changed evidence file. Compare the number of calls, correct originating project, returned context size, and whether source evidence status stays visible. Real adoption should follow workload results.

### Gaps

- Documentation was verified. Installation, relative-path behavior after note moves, latency, and migration were not executed.

## When is Engram a better fit?

### Takeaway

Engram is a reasonable trial for session-driven coding memory with compact search and local CLI/TUI. Basic Memory is a closer fit when linked, inspectable Markdown is the main deliverable.

### Cited Findings

- Engram documents MCP `mem_search(all_projects: true)`, CLI `--all`, HTTP `all_projects=true`, and explicit current-project resolution. MCP can also enumerate known projects. Managed clients adopt local servers only when identity matches. [MCP search](https://github.com/Gentleman-Programming/engram/blob/main/DOCS.md#mem_search) · [Official setup](https://github.com/Gentleman-Programming/engram/blob/main/docs/AGENT-SETUP.md)
- Engram's current backup format preserves observations, prompts and relation judgments and has atomic native import. Agent-side `mem_judge` can act on conflict candidates. This authority model differs from AgentSync user acceptance. The docs describe Engram-format import and explicit project mapping within an Engram store. [Export/import](https://github.com/Gentleman-Programming/engram/blob/main/DOCS.md#export--import) · [Conflict judgment](https://github.com/Gentleman-Programming/engram/blob/main/DOCS.md#mem_judge)

### Inferences

- It has the more direct harness/session workflow, but importing AgentSync as observations still requires an adapter and does not recreate source-anchor or revision semantics. Test explicit project selection from the actual harness before considering migration.

### Gaps

- No installation, migration, or workload validation was performed.
