# Explicit personal preferences for coding agents

## What should carry personal preferences across projects?

### Takeaway

Start with a short, user-edited profile for stable workflow defaults. Keep project context in each repository and keep coordination records in AgentSync. Use an opt-in preference store only if plain files become hard to maintain across harnesses.

### Cited Findings

- Codex loads user-level instructions from `$CODEX_HOME/AGENTS.override.md` or `AGENTS.md` and collects project instructions along the path from the project root. [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- Claude Code distinguishes user-authored instructions and Claude-authored auto memory. Its global `~/.claude/CLAUDE.md` is intended for preferences across projects. Auto memory is scoped per repository and shared across worktrees. Claude supports `@path` imports, with behavior depending on session and file location. [Claude Code memory](https://code.claude.com/docs/en/memory)
- Mem0 `add` has an inferred path that extracts key facts and a direct import path with `infer=False`. In OSS, the latter skips system messages, retains role and optional actor metadata, and still embeds the literal text into the vector store. The docs caution that mixing insertion modes with the same content can yield duplicates. A supplied literal and a user confirmation are distinct. [Mem0 implementation](https://github.com/mem0ai/mem0/blob/main/mem0/memory/main.py#L3614-L3672) · [Mem0 add docs](https://github.com/mem0ai/mem0/blob/main/docs/core-concepts/memory-operations/add.mdx)

### Inferences

- For bookkeeping, start with ordinary instructions files. If already using both harnesses, keep one small local source and maintain two thin loader or generated copies where supported. Verify project overrides against the relevant harness. Treat a repo-specific exception as repo scope, and keep personal profile content outside repositories and shared handoffs.
- If adding software support later, make confirmed preferences explicitly authored or adopted with visible scope, and provide list, update, and forget. A user correction can produce an optional proposal and takes effect globally only after adoption. A minimal shape is key, value, scope, confirmed date, and optional source. Stable preferences and project handoffs have different lifetimes and outputs.
- Consider retrieval or synchronization only when the file-based approach fails a concrete workflow. Mem0 is a precedent for explicit versus inferred writes, though even its direct insert carries vector infrastructure.

### Gaps

- Documentation and source were inspected without running the harnesses against a common profile. Import behavior and precedence can vary by surface, and private machine preferences should remain in a user-owned location.
