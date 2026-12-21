---
id: APT-69
title: 'Map: per-project roborev opt-in for stamped projects'
status: To Do
created_date: 2026-12-21 20:43
labels:
- wayfinder:map
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Every stamped project gets roborev wiring with no way to leave it out: fragments/tools/roborev/ (mise pin, three tasks, .roborev/ ignore, AGENTS.md bullet) plus an install step that runs roborev init. include_lore, include_backlog and include_git_ai each have a copier question; roborev has none.

Destination:

- A decided design, ready to cut into implementation tasks, for how a stamped project chooses to use roborev or not, and what the layer stamps in each case.

Notes:

- Skills: grilling, domain-modeling, backlog-task. Tracker mapping: this task is the map; decisions are child tasks (--parent); blockers are dependencies.
- Related: APT-26 (verify stamped roborev wiring), APT-38 (roborev hooks skill), dotfiles DOT-464 (daemon as a service), DOT-465 (machine install via mise pipx).

Decisions so far:

- (none yet)

Not yet specified:

- Whether a project can use roborev but skip the post-commit hook (manual reviews only).
- Per-project review guidelines (REVIEW.md, or review_guidelines in .roborev.toml), which roborev doctor flags as missing.

Out of scope:

- How each machine installs and runs the roborev daemon. The dotfiles repo owns that (DOT-464, DOT-465).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every child decision task is closed with its answer recorded
- [ ] #2 Implementation tasks for the decided design exist in backlog/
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
