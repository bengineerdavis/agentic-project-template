---
id: APT-72
title: Gate stamped projects on cross-branch backlog ID collisions
status: To Do
created_date: 2026-12-22 05:41
labels:
- retro
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
backlog-py assigns task IDs from the current checkout only, so two branches can take the same ID and nothing notices until they merge. In copier-cat, PR #19's CCC-51 collided with another session's CCC-51; only copier-cat's local scripts/audit_backlog.py --refs caught it (renumbered to CCC-52 in 390ea34). Stamped projects get the backlog store from this layer but no such check.

Ship:

- A cross-branch backlog ID audit stamped by the layer, ported from copier-cat scripts/audit_backlog.py (CCC-20)
- The audit wired into the stamped project's quality gate through the backlog-py layer fragment
- A stamp-matrix case that seeds a colliding ID on two branches and shows the gate fail

Constraints:

- Shared files (mise.toml, prek.toml) change only through the CLI merge path (fragments/tools/backlog-py/), never by hand in template/
- The audit stays read-only: no store file and no Git ref is modified
- The justifying scenario is the copier-cat CCC-51 collision above; carry it into the spec with the behaviour
- The new check is not trusted until seen to fail
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The audit script ships in stamped projects when the backlog store is enabled
- [ ] #2 The stamped quality gate runs the audit across all refs
- [ ] #3 A stamp-matrix case with a seeded ID collision fails the gate, and passes once the collision is removed
- [ ] #4 mise run test-template passes
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->

<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
