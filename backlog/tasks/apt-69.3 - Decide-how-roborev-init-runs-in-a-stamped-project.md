---
id: APT-69.3
title: Decide how roborev init runs in a stamped project
status: To Do
created_date: 2026-12-21 20:45
labels:
- wayfinder:grilling
parent_task_id: APT-69
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The mise-layer install task runs a bare roborev init, which installs git hooks and starts the daemon. roborev v0.79 offers --binary (bake a stable path into hooks, for version-manager shims), --no-daemon (for a daemon run by launchd or systemd; dotfiles DOT-488) and --agent. A worktree blind spot was measured 2026-11-07: branch commits got zero reviews (APT-38).

Question:

- Which roborev init flags does the stamp pass, and does the stamp write a .roborev.toml (agent, review guidelines) or leave it to the project?
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Answer recorded: the init command line and the .roborev.toml stance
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
