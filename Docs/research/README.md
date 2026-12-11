# Moldarium research workspace

This workspace holds research reports and the small set of conclusions we
want to find and cite later. Each conclusion records its claim, scope,
supporting sources, and the date it was last checked.

| Report | Contents |
| --- | --- |
| [R1](R1.md) | Architecture proposal |
| [R2](R2.md) | Source-code audit and extraction plan |
| [R3](R3.md) | Code-level comparison and AgentSync baseline |
| [Export evidence pilot](export-evidence-pilot.md) | A checked conclusion about preserving evidence when moving project knowledge |
| [Export format 2 verification](export-evidence-v2.md) | Repeat checks after original fingerprints were added to exports |

Use [the browser or desktop importer](../Moldarium.md#import-a-downloaded-research-report)
to copy an external report into this workspace's `Docs/Reports/` folder.

## Find or record a conclusion

From the repository root, open a separate MCP connection to this workspace
with `moldarium mcp --project Docs/research`. In a terminal, run
`moldarium knowledge search QUERY` from this directory. The workspace stores
its own database under `.agent-sync/runtime/`.

Save the full report and a concise conclusion. Include links or citations for
the supporting papers, datasets, or code, a last-checked date, and any caveats
that affect reuse. For scientific claims, recheck newer studies, corrections,
and retractions before relying on an older conclusion. Cite the workspace,
record ID, and revision when you use a conclusion elsewhere.
