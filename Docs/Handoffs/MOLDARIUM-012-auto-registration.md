# Workspace self-registration handoff

Moldarium checks the machine's registry on initialization, normal
project CLI commands, project-bound MCP startup, and successful report
copy. It announces a missing workspace without an agent tool call.
Already-registered workspaces leave the registry untouched. Concurrent
registration updates use an OS file lock and atomic replacement.

`moldarium workspace registration` reports `is_registered` from the
machine registry. `--disable` persists the workspace's opt-out and removes
its entry. Global search checks the workspace policy before returning
records, including when a stale entry survives. `--enable` restores
registration.

The Windows registration, MCP and importer suites passed 31 tests with
two POSIX-only skips. A fresh bound launch registered the live coding and
research workspaces and an unbound MCP search found the existing research
portability record. The project and global Codex configurations now both
forward `MOLDARIUM_AUTO_REGISTER`.
