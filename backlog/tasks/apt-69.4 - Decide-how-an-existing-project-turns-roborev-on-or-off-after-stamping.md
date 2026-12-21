---
id: APT-69.4
title: Decide how an existing project turns roborev on or off after stamping
status: To Do
created_date: 2026-12-21 20:45
labels:
- wayfinder:grilling
parent_task_id: APT-69
dependencies:
- APT-69.1
- APT-69.3
updated_date: 2026-12-21 20:45
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Turning roborev off later has to undo what roborev init did: the git hooks and the repo's registration with the daemon. The layer's stamp code removes gated files on copier update, but nothing removes hooks today.

Question:

- When a project flips the roborev answer on copier update, what runs to install or remove the hooks, and who runs it: the stamp CLI, a mise task, or the user by hand?
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Answer recorded: the on and off paths for an already-stamped project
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
