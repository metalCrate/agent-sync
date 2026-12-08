# TASK-022 Live unattended console auto-close

Ran two real `deepseek-v4.1-flash-1017` jobs on QwenCloud using a dedicated stdio MCP session backed by the checkout. The session set `AGENT_SYNC_UNATTENDED=1` and left `AGENT_SYNC_CLOSE_ON_FINISH` unset to exercise its default. Both agents reported `unattended hello world`.

| Delegation | Report event | Launcher PID | Console host PID | Launcher exit | Console host exit observed after report |
|---|---:|---:|---:|---:|---:|
| `8d7db54e2bc2` | 54 | 20508 | 14280 | 0 | 3.11 s |
| `3959974cc7b3` | 55 | 23828 | 5208 | 0 | 1.90 s |

Observed the launcher and its console host with Windows process handles. Both consoles closed without keyboard input or process termination by Codex. Both console hosts returned 109. The initial test harness incorrectly required an exit code of zero from the console host as well as from the launcher. Using the launcher's exit code and the host's termination as the criteria, the repeated run passed.

The test ran from the checkout through `PYTHONPATH`. It did not change the installed package, user Codex configuration, or AgentSync source.
