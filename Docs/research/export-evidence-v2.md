# Export format 2 preserves file evidence anchors

**Last checked** December 10, 2026  
**Record** `research.export-evidence-portability` revision 2

The original [pilot](export-evidence-pilot.md) demonstrated that format 1
discarded file anchors. Format 2 exports and restores the original
fingerprints for each knowledge revision.

The repeat tests imported a two-revision record into destinations with
matching, changed, and missing copies of a cited file. Matching evidence
stayed clear of review flags. Changed and missing evidence triggered review.
The exported knowledge files were identical before and after the round trip.
An older format 1 archive still imported, retaining its original lack of
fingerprints.

This covers knowledge transfer. A SQLite-consistent backup remains appropriate
for an entire workspace, including its original events and sessions. Both
approaches require the cited source files to be carried separately.
