# AgentSync extension paths

## What cross-project substrate can be reused?

### Takeaway

AgentSync already discovers and reads multiple local projects through its Hub. An opt-in search across existing indexes can start without a global content database or knowledge migration.

### Cited Findings

- At local HEAD `3ef08f7e253edca165cea5c2d457d5ec33093988`, Hub uses user-level `~/.agent-sync/hub/projects.json`. Its version-1 JSON accepts only a list of paths, rejects malformed input, canonicalizes and deduplicates roots, and uses locked atomic writes for explicit add/remove. `--all` selects registry entries, repeatable `--project` selects explicit roots, and the default resolves the current project. [Registry implementation](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/hub.py#L139-L339)
- Hub canonicalizes database paths, deduplicates linked worktrees and handles an `AGENT_SYNC_DB` override that can point all selected roots to the same database. Its web server maps opaque IDs back to known projects and can open a previously resolved database read-only. The opaque ID is the first 16 hex digits of a hash of the normalized database path, so a filesystem move changes the ID. [Grouping and project IDs](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/hub.py#L787-L876) · [Read-only open and project index](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/hub.py#L878-L939)
- The per-project index lives next to the state DB and exposes read-only `search_index`, using FTS5 with BM25 or substring fallback. Results carry projected status, local source ref, score and snippet. FTS scores come from each workspace's own corpus. `check_index` recomputes expected entries, so a full check for every query can be costly. The current MCP `knowledge_search` is given a project and defaults to record-only; its current `knowledge_get` resolves a record ID to its latest revision. [Index path](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge_index.py#L47-L55) · [Index check](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge_index.py#L337-L377) · [Ranking and result shape](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge_index.py#L397-L436) · [MCP handlers](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/mcp_server.py#L649-L681)

### Inferences

- Prototype as an AgentSync extension or thin companion. Intersect Hub roots with an explicit knowledge-sharing allowlist, search only those DBs, start with records, return capped hits per project and independent per-source errors, and hydrate shortlisted IDs from current rows before emitting snippets. Hub enrollment is monitoring consent, so it should never alone authorize cross-project knowledge discovery. Use explicit aliases for initial scope selection and reject ambiguous multi-project `AGENT_SYNC_DB` mappings. Canonicalize the evidence root separately when linked worktrees share a DB.
- Start with source-grouped result lists, or merge by bounded per-source rank and deterministic tie-breaks. Raw FTS BM25 and substring scores differ across corpora and retrieval modes. Add projection watermarks and staleness disclosure only when query cost or missed current matches warrants it. A common index gains comparable global BM25 ranking at the cost of content replication, revocation invalidation, and synchronization.
- Use CLI first and optional on-demand MCP after scoping is proven. Preserve current project-local defaults.

### Gaps

- Source inspection only for this pass. No cost, latency or relevance measurements for multi-project fan-out.

## Where should relations and personalization live?

### Takeaway

Use the existing project store for authority. Add durable cross-workspace references and opt-in user policy only as the pilot requires them.

### Cited Findings

- AgentSync can return ordered knowledge revisions but the get API selects current. Existing graph construction links contradictions, supersession, files and systems from records and events. Relation input for contradiction and supersession is resolved only by local record ID during a write. [History API](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge.py#L461-L482) · [Local reference validation](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge.py#L278-L292) · [Derived graph](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge_graph.py#L174-L304)
- Pulled MCP context reads fixed hand-written per-project knowledge files `project.md`, `constraints.md`, `open-questions.md` and uses existing project records to render a bounded snapshot. Hub's strict registry schema is path-only, and the checked provider profiles concern routing and Claude settings. Neither surface carries a user knowledge profile. [MCP context files and snapshot](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/mcp_server.py#L604-L704) · [Registry schema](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/hub.py#L182-L223) · [Provider profile config](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/delegate.py#L458-L515)
- AgentSync's portable export retains content and authors but omits event IDs and evidence anchors. Import checks internal references and assigns a replacement event. A scoped search extension avoids moving those records. A future adapter that does move them would need evidence-preserving portability and clear handling of imported authority. [Export](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge.py#L569-L621) · [Import](https://github.com/metalCrate/agent-sync/blob/3ef08f7e253edca165cea5c2d457d5ec33093988/src/agent_sync/knowledge.py#L658-L819)

### Inferences

- Add a stable locally assigned workspace UUID plus explicit rebind/move. Anchor it to the authoritative workspace state or a durable manifest so that changing paths cannot change identity, and make duplicate IDs from copied workspaces detectable. Extend bounded reads with direct `(workspace_uuid, record_id, revision)` resolution. Store explicit authored relations, with source and target refs and a narrow kind such as `references` or `applies_to`, in one workspace-owned table or a durable user-owned overlay. Add edge provenance and validate visibility separately for both endpoints. Keep edges outside any rebuildable index.
- For personalization, start with user-edited presets of allowed/preferred scopes, facets, and budgets, isolated from project content and provider profiles. Scope is a hard prefilter, while preference is a second-pass ranking signal with explicit explanation. If recalled personal preferences become a feature, store them as an explicitly selected private workspace and never project or prepend them automatically. Read project notes inside the existing local context path.
- Reserve a standalone archive for proven use cases that need non-AgentSync sources, portable authority, or independent lifecycle. Make the first comparison between a local-only baseline and narrowly scoped fan-out, using durable revision links, a moved workspace, stale evidence, and revocation as acceptance cases.

### Gaps

- No implementation, compatibility migration, or user profile experiments were performed in this pass.
