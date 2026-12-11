# Browser research importer handoff

`moldarium research import --web` serves bundled HTML, CSS and JavaScript
on IPv4 loopback at an assigned port. Use the complete terminal URL, which
passes a per-run token to the page in its URL fragment. The importer accepts
uploads up to 32 MiB to workspaces chosen by the local launcher. It calls
the same file-copy and indexing logic as the desktop importer.

The browser shows the saved path, distinguishes an already-saved report,
and offers a retry after an index refresh error. It uses no external
assets or network services. The existing Hub has no new write routes.

Windows verification passed 28 tests with two POSIX-only skips and
`node --check` passed. An isolated headless Edge run selected and imported
a real test file, displayed the success message, and verified no horizontal
overflow at a 390-pixel viewport.
