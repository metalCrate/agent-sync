# Research report import handoff

`moldarium research import` opens a Tk desktop window. The same command
accepts a source file and `--project` for direct use. The importer suggests
registered research workspaces and an initialized nested research
workspace from the current project.

Reports are stored as source files under `Docs/Reports/` in the destination
workspace. The importer preserves source bytes, reuses identical copies,
and refuses to overwrite a different report. UTF-8 Markdown and plain-text
files use the local Markdown index. Other supported document formats are
preserved for reference. Import leaves the project database read-only and
does not create knowledge records.

The affected Windows suites passed 69 tests with two POSIX-only skips.
A native Tk smoke test used the import button in a temporary workspace.
The copied file matched the original bytes and a project-bound MCP
document search found it.
