---
id: APT-73
title: Hand over the merge command only after a review result is recorded
status: To Do
created_date: 2026-12-22 05:41
labels:
- retro
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Stamped projects queue a roborev review per commit, but nothing stops a merge before that review lands. In copier-cat, PR #19 was merged before any review was on record; the review ran afterwards, and copier-cat added a local AGENTS.md merge rule (31cd448) that the agent still did not follow because nothing checked it.

Ship:

- A merge rule in the layer's AGENTS.md fragment: an agent hands over a merge command only once the branch review has a recorded disposition
- A recorded decision between mechanical enforcement (roborev result as a required GitHub status check) and the agent-side rule alone

Constraints:

- AGENTS.md changes only through the CLI merge path (fragments/tools/roborev/agents.md), never by hand in template/
- The justifying scenario is copier-cat PR #19 above; carry it into the spec with the behaviour
- Coordinate with APT-69.1 (roborev opt-in): the rule must be stripped when roborev is turned off
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The roborev AGENTS.md fragment states the review-before-merge-handover rule
- [ ] #2 A decision record states whether a required status check is adopted, and why
- [ ] #3 Stamping with roborev off omits the rule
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
