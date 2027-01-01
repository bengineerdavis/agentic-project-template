---
id: APT-82
title: Record December's session-reliability observations (restart kills, identity forks, edit resurrection)
status: Done
created_date: 2027-01-01 18:02
updated_date: 2027-01-01 20:20
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

December's work surfaced three reliability observations with no durable home; APT-65's session-artifact accounting owns their design surface.

Ship:

- a recorded evidence bundle in this record: the harness restart kills foregrounded long commands (one update died three times in-row; a detached launch was interrupted as well), restart forks session identity (proud-meadow → nimble-comet rows for one lineage), and the edit tool resurrected pre-edit content twice on tests/test_stamp.py during the apt-23 revival (a deterministic shell rewrite was the workaround)
- disposition per observation: attributed to its owning design surface (APT-64 identity, APT-65 accounting, APT-31 commit wrapper), or filed upstream as an opencode V2 bug where the surface is the harness itself

Constraints:

- observations are evidence, not requirements: no behavior change rides this record
- harness-versioned facts noted where they matter for reproduction

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria

<!-- AC:BEGIN -->

- [x] #1 Evidence bundle recorded in this record with all three observations (restart kills, identity forks, edit resurrection) at reproducible detail
- [x] #2 Each observation carries a disposition: owning design surface named (apt-65, apt-64, apt-31) or upstream-file verdict

<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->

Evidence bundle (recorded 2027-01-01; incidents span 2026-12-19 → 2026-12-29, opencode 2.0.32 V2 + roborev 0.72.0):

1. Restart kills foregrounded long commands — the redge layer update died three times in-row (Dec 20) at the same point; a `setsid nohup` detached relaunch was interrupted as well. Recovery was clean only because the pre-state (answers `_src_path` edit) was committed/discarded deliberately. → owning surface: apt-65 (session-artifact accounting: a killed command's partial writes are exactly the artifact class it must cover).
1. Restart forks session identity — one continuous work lineage appears as two session rows (proud-meadow → nimble-comet), each inheriting the directory; a third fork (tidy-island/cosmic-squid lineage) behaved as a separate writer while sharing the store. → owning surface: apt-64 (concurrent session model: identity continuity across restarts).
1. Edit-tool content resurrection — during the apt-23 revival (Dec 26), two edits to tests/test_stamp.py silently reverted to pre-edit content (verified: grep showed the compact style present after checkout, gone after the edit; a restyled blob reappeared in the committed tree). A deterministic python rewrite through the shell was the workaround. → owning surface: the harness itself (opencode V2 snapshot/restore suspected) — file upstream; locally relevant to apt-31 (commit wrapper) because a formatter restage plus resurrection would compound.

No behavior change rides this record; dispositions only.
Record is the deliverable; observations + dispositions captured 2027-01-01.

<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done

<!-- DOD:BEGIN -->

<!-- DOD:END -->
