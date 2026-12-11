# Adversarial review fixes

Registered workspace search checks the whole record projection against the
current database snapshot before using FTS. Missing and changed entries use
live matching, including when the existing index has another valid hit.
An exact registered checkout takes precedence over other worktrees sharing
its database. A JSON decode failure marks its workspace unavailable and
preserves healthy results.

Generated Codex configurations forward `MOLDARIUM_SEARCH_TELEMETRY`. The
existing project and machine-wide Moldarium registrations now forward it
too. On POSIX, telemetry creates database files with mode `0600` and sets
that mode on existing regular database files it owns before opening them
in SQLite. The installer recovery messages point to installing Moldarium
from the checkout.

The Windows MCP, knowledge-index, and installer suites passed 339 tests
with five skips. The POSIX mode cases are included in those skips.
