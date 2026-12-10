# Preserving evidence when moving project knowledge

**Last checked** December 10, 2026  
**Record** `research.export-evidence-portability`

Use a SQLite-consistent database backup when moving a Moldarium workspace
that relies on file evidence. Keep the cited files with the workspace so
their references still resolve.

The original [R3 audit](R3.md) reproduced the loss of original anchor digests
through JSON export and import. A repeat check against the current
checkout used two disposable workspaces and one proposed record citing a
local file.

| Check | Record revisions | File anchors |
| --- | ---: | ---: |
| Original database | 1 | 1 |
| JSON export imported into a fresh workspace | 1 | 0 |
| SQLite backup of the original database | 1 | 1 |

This check covers one current export and import path with file-based evidence.
Re-run it if the interchange code changes. A database backup preserves
recorded anchors, and the source files need their own backup.
