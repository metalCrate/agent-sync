# Workspace search telemetry handoff

The MCP server logs calls to `search_registered_projects` with raw query
text by default. The `MOLDARIUM_SEARCH_TELEMETRY` override accepts
`metrics` to omit the text or `off` to disable logging. The database is
`~/.moldarium/search-telemetry.db`, with one row per logged call in
`search_calls`. The [setup guide](../Moldarium.md#measure-search-usage)
includes the client setting and an aggregate SQL query.

The caller type is optional and self-reported. MCP client name and version
come from initialization. The database distinguishes hits, empty results,
partial availability, tool errors and invalid arguments. It records
elapsed time, workspace and result counts, and UTF-8 bytes for a single
copy of the tool payload. The token column uses bytes divided by four
and rounded up. The MCP server cannot measure downstream tokenizer usage.

The search performs its normal reads against project databases. The MCP
server writes telemetry after sending the reply, with a short SQLite
busy timeout. The automated test registry and telemetry database use
temporary locations.

A bound server queried the real research workspace using a temporary
registry and wrote one telemetry row with the original query, caller and
client metadata, and one research hit. A separate launch through the
machine-wide unbound MCP registration logged a labeled verification
query to the live database with no environment override.
The Windows MCP and knowledge-index suites passed 255 tests.
