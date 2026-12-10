# Storage authority and cross-workspace search

## What does enzodevs agent-memory actually enforce?

### Takeaway

It already provides explicit cross-project search and disposable indexes. Search fans out through per-root catalogs over editable Markdown, with path-based identity and root-local relationship resolution.

### Cited Findings

- Normal search resolves one root. The global search flag switches to the selected or current project, built-in global memory root and registered roots, deduplicated and filtered to existing indexes. The home project root identifier incorporates the canonical checkout path hashed with SHA-1, and worktrees resolve through Git's common directory. [Search orchestration](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/service.py#L712-L761) · [Project identity](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/store.py#L107-L150) · [Root enumeration](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/store.py#L288-L303)
- The lexical search path calls `sync()` on each per-root catalog before querying, rebuilding projected memory rows, sections, FTS postings and typed edges from Markdown. The write of replacement rows is handled in a connection transaction. FTS5-unavailable roots fall back to Python BM25, and hits are normalized together. The catalog records a hash of the Markdown text and any declared source hash as separate fields. [Catalog sync](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/catalog.py#L143-L224) · [FTS fan-out](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/catalog.py#L362-L408)
- The catalog uses root plus relative path for memory rows and resolves frontmatter relationship targets by case-folded relative path or title within that root. It stores the raw target when resolution fails. The application allows overwriting, renaming or deleting Markdown. Lexical filtering interprets status, validity and active supersession from metadata. [Catalog construction](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/catalog.py#L143-L224) · [Mutation operations](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/service.py#L625-L703) · [Lexical eligibility](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/agent_memory/lexical.py#L122-L169)
- The source test includes a cross-root lexical case, separate from ongoing retrieval quality claims. [Multi-root test](https://github.com/enzodevs/agent-memory/blob/b96dbe14b2f7e977a55a718deb528315172d0763/tests/test_lexical.py#L90-L102)

### Inferences

- Explicit global query is established prior art. A path-independent workspace ID and an exact revision citation that survives rename or catalog rebuild are a materially different contract. Root registration controls discovery in the CLI path and should be treated as distinct from access control.

### Gaps

- Static inspection of commit `b96dbe14b2f7e977a55a718deb528315172d0763`. No runtime or performance measurements, and no claim that the current root selection guards direct filesystem reads.

## What does Schist actually enforce?

### Takeaway

Schist has separate storage and query paths. The Git Markdown vault feeds a rebuildable SQLite note graph. The agent-memory tool writes directly to a separate SQLite store where a shared database groups entries together and explicit alternate paths can isolate them.

### Cited Findings

- Concept creation validates slug and scope, rejects outgoing connections on concept nodes, generates `<conceptDir>/<slug>.md`, and requests an exclusive write. Ingest assigns ordinary vault document IDs from relative paths. Its scope label comes from explicit frontmatter, parent directory or global, in that order. [Concept creation](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/mcp-server/src/tools.ts#L3072-L3180) · [Vault document projection](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/cli/schist/ingest.py#L1240-L1306)
- Vault ingest clears `user_version` before rebuilding the schema, opens one explicit data transaction and treats the final schema stamp as a completion marker. The post-commit hook launches ingest. This is a useful recovery pattern for an index whose inputs remain the vault files. [Ingest transaction](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/cli/schist/ingest.py#L1080-L1119) · [Post-commit hook](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/hooks/post-commit)
- The MCP `add_memory` code sends entries directly to the SQLite reader/writer module, with a shape-validated `related_doc` whose endpoint existence is deliberately unchecked. The MCP `search_memory` parameters include owner, type and date. The owner is a filter, and the SQL filters operate within the opened memory database. The tool explicitly resolves that DB independently of `vaultRoot`. [Direct memory write](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/mcp-server/src/tools.ts#L4920-L4950) · [MCP request scope](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/mcp-server/src/tools.ts#L4730-L4759) · [SQL query](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/mcp-server/src/sqlite-reader.ts#L1467-L1523)
- Git hub pre-receive checks changed paths against the authenticated identity's path write scopes, with a wildcard requirement for root-level files. This is a write gate on the named hub operation, whereas search owner filters are ordinary query selectors. [Hub push gate](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/cli/schist/pre_receive.py#L655-L699) · [Owner filter](https://github.com/yibeichan/schist/blob/b31fa2359949e1dffbbee8c37674f75b8caa9d1d/mcp-server/src/tools.ts#L4737-L4759)

### Inferences

- Schist demonstrates a prior independent graph projection and cross-project reuse, plus the operational value of explicit index-completion detection. Its document path and loose memory-to-vault back-reference differ from a stable, revision-addressable and validated Moldarium citation.
- Avoid conflating a graph note's metadata scope with what a caller is authorized to see or change. Enforce eligibility at projection and dereference boundaries.

### Gaps

- Static inspection of commit `b31fa2359949e1dffbbee8c37674f75b8caa9d1d`. No tests executed. The audit makes no broad claim about permissions on other Schist tools or paths and does not infer a production deployment's ACL configuration.

## What does local-knowledge-graph actually enforce?

### Takeaway

This is the closest precedent for canonical SQLite evidence and a derived, governed graph. Its projection opens against one canonical evidence database and binds to an exact scope and identity.

### Cited Findings

- The schema has stable document IDs and per-document uniqueness for hash and revision sequence. Assertion evidence rows contain revision, anchor, state, metadata and optionally passage coordinates, enforced by composite foreign keys. Assertions separately define entity or scalar object types and attribution is available through the contribution. [Document/revision schema](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/evidence/schema.sql#L51-L83) · [Assertion and evidence schema](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/evidence/schema.sql#L383-L425) · [Assertion graph export](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/knowledge/_graph_export.py#L258-L300)
- Before graph construction, the builder validates the local identity and scope, obtains an observer operation and reads canonical evidence under a context. It writes the resulting projection manifest with both identity and scope. The session verifies the resulting manifest against its own identity, scope and expected coverage, and stores a generation only after validation. [Build and manifest](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/graph/_build.py#L328-L423) · [Session install](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/graph/session.py#L638-L681)
- Session reads refuse unequal scope and old generation. They acquire a canonical observer operation for the read and bind borrowed graph data to that generation. Existing tests explicitly exercise scope mismatch and external canonical write invalidation. The latter expects a dirty state and refresh on the next read. [Read fence](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/src/kg/graph/session.py#L707-L750) · [Scope and external commit tests](https://github.com/markgar/local-knowledge-graph/blob/f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f/tests/test_graph_session.py#L48-L79)

### Inferences

- Broad claims about canonical SQLite, scoped projections, stable evidence coordinates or stale graph detection are already covered by this implementation. The worthwhile Moldarium distinction to test is opt-in discovery *between independently owned workspace databases* with a stable, auditable citation back to the origin and live freshness semantics.
- Keep projection readiness and exact citation resolution separate. A failed or missing catalog can impair discovery without changing the address or history of a workspace revision. Build a minimal read-path check that recovers or discloses a stale projection before returning a fresh-looking card.

### Gaps

- Static inspection of commit `f3b5387f1ef8bd645d9f6b85c81038ef8cbc500f`. No upstream tests or graph backend executed. The audited session path consumes one canonical database, and no repository-wide statement about every potential federation interface follows from that observation.
