# TASK-018 Console auto-close default

AgentSync-owned Windows delegation consoles close after a clean Claude exit and a matching completion report by default. Set `AGENT_SYNC_CLOSE_ON_FINISH=0` to keep the final Enter prompt. An error exit or an absent report still keeps the console open.

`python -m pytest -q tests/test_delegate.py tests/test_mcp.py` passed on Windows with 286 passed and 3 skipped. Tests exercised the default and opt-out through the launcher with a fake Claude process.
