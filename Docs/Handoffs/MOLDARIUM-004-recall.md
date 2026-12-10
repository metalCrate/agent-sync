# Moldarium handoff recall

Moldarium MCP tries strict keyword matching first. On a miss, it drops common
question words and ranks partial matches by term coverage, then gives more
weight to matches in record IDs and statements. With Markdown enabled, the
requested result limit includes space for documents alongside records.
Retrieved records expose cited paths as supporting files.

The regression fixture includes several decisions and six overlapping guides.
All three dogfooding queries find the decision in the top three both with and
without a search index. An unrelated query returns no hits.

The affected Windows suites passed 247 tests. The original long question
returned the live project decision first, alongside its four cited files.
The decision remains proposed.
