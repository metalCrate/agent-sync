# TASK-043 Approximate token usage from local transcripts

Expected handoff: Docs/Handoffs/TASK-043-transcript-token-usage.md

## Objective

Add an offline, read-only reader that sums the token counts Claude Code already
writes to its local transcripts, and expose them in the metrics. This is option
R1 of `Docs/Handoffs/RESEARCH-001-token-rate-estimation.md`. The hub display is
a later task.

## Relevant files

- `src/agent_sync/main_session.py` (`_has_conversation`: where transcripts are)
- `src/agent_sync/metrics.py` (`compute_metrics`, `LIMITATIONS`)
- `src/agent_sync/delegate.py` (read-only: `load_providers`, `profile`, `_home`)
- `tests/test_metrics.py`

Verified on this machine: transcripts are at
`<profile>/projects/*/<session_id>.jsonl`, where the profile is `~/.claude` or a
provider's `profile` (`~/.claude-qwen`). Lines with `"type": "assistant"` have
`message.id`, `message.model` and `message.usage` with `input_tokens`,
`output_tokens`, `cache_read_input_tokens` and `cache_creation_input_tokens`.
Several lines repeat the same `message.id`; use the last one.

## Architectural constraints

- `Docs/Architecture.md` D2, D12, D24, D29. No network, no database writes.
- Python 3.11+ stdlib only at runtime; Windows and POSIX compatible.

## Allowed modifications

- `src/agent_sync/usage.py` (new), `tests/test_usage.py` (new)
- `src/agent_sync/metrics.py`, `tests/test_metrics.py`
- `Docs/Handoffs/TASK-043-transcript-token-usage.md`

## Prohibited modifications

- Every other file. TASK-041 and TASK-042 may be running in this checkout at
  the same time; leave their changes alone.
- Do not open real transcripts. Tests use made-up files in a temporary home.
- Do not run git commands that change files or the index.
- Do not commit or delegate further.

## Acceptance criteria

1. `usage.py` returns, for a session ID, input, output, cache-read and
   cache-creation token totals, the number of messages and whether the result is
   partial; or None when there is no transcript or no usable count.
2. Only `type`, `timestamp`, `message.id`, `message.model` and `message.usage`
   are used. No transcript text is stored, returned, logged or put in an error.
3. Each `message.id` counts once. Counts must be non-negative integers (not
   booleans); malformed or half-written lines are skipped.
4. Session IDs are validated before they reach a path or glob pattern. Files
   that resolve outside the profile's `projects` directory are ignored.
5. Reads are bounded per line and per file. A file over the limit gives a
   partial result marked as such, never a guess.
6. A small bounded, thread-safe cache makes repeated calls cheap: an unchanged
   file is not read again, and a file that only grew is read from where the last
   read ended. A replaced or shrunk file is read again from the start. The hub
   will call this every 5 seconds.
7. `compute_metrics` takes an opt-in argument that supplies the reader. With it,
   the result has totals per session, delegation, route and model, labelled
   approximate and read from local transcripts, with the number of sessions that
   had no transcript. Without it, the output and the existing no-token-keys test
   stay unchanged. `LIMITATIONS` stays accurate in both cases.
8. Nothing is estimated. Sessions without a transcript, such as Codex and
   Antigravity ones, report none, not zero.

## Required tests

- `python -m pytest tests/test_usage.py tests/test_metrics.py`

## Stop conditions

- If a criterion needs a change outside the allowed files, stop and report it.
- Finish with
  `agent-sync finish "<brief summary>" --handoff Docs/Handoffs/TASK-043-transcript-token-usage.md`.
