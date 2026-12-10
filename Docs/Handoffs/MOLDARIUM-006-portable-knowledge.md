# Phase 5 knowledge portability handoff

Export format 2 includes original file fingerprints for every saved revision.
Import validates their format and cited paths before the transaction, then
restores revisions and anchors together without reading destination files.
Version 1 archives still import with no anchors.

The round-trip regression verifies both revisions, multiple cited files,
byte-identical re-export, and review flags for changed and missing evidence.
Malformed anchor input leaves the target unchanged. The affected Windows
suites passed 299 tests.

JSON transfers knowledge history and records a local import event. Preserve
the entire original event timeline and sessions with a SQLite-consistent
backup. Move the cited files separately. The research pilot records the
[format 2 result](../research/export-evidence-v2.md) at revision 2.
