# Moldarium phase 3

Expected handoff: Docs/Handoffs/MOLDARIUM-003-bookkeeping-workflow.md

Make the Moldarium entry points and documentation center on local project
bookkeeping. Keep AgentSync compatibility for existing callers and keep
historical sessions, task events, and reviews readable.

Allowed files are the CLI and web Hub, their targeted tests, the setup and
workflow documentation, and retrieval eval references affected by the
documentation move. Follow Architecture D28, D29, D32, and D38.

Verify that a project can initialize, record work, search, and browse history
without a provider or automatic legacy setup. Check that the legacy entry
points still read the same data and serve their existing workflows.
