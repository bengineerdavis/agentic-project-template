---
id: APT-23
title: Stamp a contextual new command
status: Done
created_date: 2026-10-26 17:32
updated_date: 2026-11-06 20:17
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

Stamp an OpenCode /new command that overrides built-in session creation with a prompt to rename the current session from HANDOFF.md or other project context, then resume the identified work. This deliberately favors a configuration-only command over a CLI plugin; users invoke it in the session they want to name and resume.

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria

<!-- AC:BEGIN -->

- [x] #1 The stamped .opencode/commands/new.md instructs the agent to read HANDOFF.md first when present, choose a short unambiguous task-specific session title, rename the current session, and resume the work.
- [x] #2 The command supports fallback context and additional user arguments without inventing a title or creating git mutations.
- [x] #3 The stamp matrix proves the command reaches generated projects and repository validation passes.

<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->

Implemented the stamped command and documented its deliberate override of built-in session creation. The fresh-stamp assertion failed before template/.opencode/commands/new.md existed, then passed after it was added. Unit suite: 25 passed. prek all-files: passed.
Committed 067a159. Full stamp matrix (layer-only, with-base, existing, update) passes with the command created and preserved; choices survive the update smoke.
REDESIGNED 2026-12-28 (maintainer, reviving the PR): the stamped command must not override built-in /new — renamed to /handoff so creating a new session stays available natively and grabbing the handoff is a separate act. Mechanics unchanged (rename the current session from HANDOFF.md context, then resume).

<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

Stamped .opencode/commands/new.md overrides /new to read HANDOFF.md or other project context, rename the current session, and resume the work. Added documentation and a fresh-stamp regression assertion. 25 unit tests, prek, and the full stamp matrix pass.

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done

<!-- DOD:BEGIN -->

<!-- DOD:END -->
