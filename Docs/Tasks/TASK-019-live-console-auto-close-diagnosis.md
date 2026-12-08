# TASK-019 Diagnose live console auto-close

Investigate why live QwenCloud delegations from Docs/Tasks/LIVE-QWEN-coordinator.md and LIVE-QWEN-01 through LIVE-QWEN-04 can remain open after reporting. Identify whether the current behavior comes from an interactive Claude process waiting for another turn, the wrapper's Enter prompt, an unsuccessful report/exit gate, or stale installed code. Inspect Architecture D24–D29, delegate.py, completion.py, the live handoffs and existing tests. Safely confirm with local code and dependency documentation where useful. Do not stop or manipulate running consoles.

Explain the smallest reliable behavioral change if the desired outcome is unattended report-to-exit. Compare preserving interactive supervision, Claude Code's noninteractive mode if supported, and having the wrapper attempt to close a process after a report. Address approvals, partially completed reports, exit codes, provider capacity, and compatibility. Do not implement changes or claim a live test you did not run.

Allowed output only: Docs/Handoffs/TASK-019-live-console-auto-close-diagnosis.md. No source/config changes, unrelated transcript inspection, commits, further delegation, or publishing. Run focused pytest if useful, record results and limitations, and end with agent-sync finish.
