# Phase 5 knowledge portability

Expected handoff: Docs/Handoffs/MOLDARIUM-006-portable-knowledge.md

Preserve original file anchors in a versioned knowledge export without
revalidating or re-anchoring against the destination's files. Keep
revision content, timestamps, and authorship. Read existing version 1
exports and reject invalid anchors before writing anything.

Allowed files are the knowledge interchange implementation, its tests,
and affected setup, reference, and research documentation. Verify the
round trip against both matching and changed destination evidence.
