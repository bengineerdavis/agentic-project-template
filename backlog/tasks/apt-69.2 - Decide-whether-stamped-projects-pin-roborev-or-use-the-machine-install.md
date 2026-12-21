---
id: APT-69.2
title: Decide whether stamped projects pin roborev or use the machine install
status: To Do
created_date: 2026-12-21 20:45
labels:
- wayfinder:grilling
parent_task_id: APT-69
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
fragments/tools/roborev/mise.toml pins github:kenn-io/roborev = latest in each project. On 2026-12-21 a stale mise-installed roborev (v0.75) shadowed the machine's v0.79 and the daemon refused to start (database schema 27, release supports 14). One daemon and one database serve every repo on a machine, so a per-project version can break all of them. The dotfiles repo is moving the machine install to mise pipx:roborev (DOT-465).

Question:

- Does a stamped project pin roborev in its mise.toml, require a machine install and check for it, or offer both? How is a version mismatch with the running daemon caught?
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Answer recorded: who installs roborev, and how a version mismatch is detected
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
