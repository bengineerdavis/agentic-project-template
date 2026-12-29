---
id: APT-26
title: Stamp roborev wiring into projects
status: To Do
created_date: 2026-11-04 07:09
updated_date: 2026-11-13 16:40
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The layer stamps roborev wiring (mise pin, roborev-start/-status/-fix tasks, .roborev/ ignore, AGENTS.md fast-loop bullet) but nothing verifies it end-to-end on a stamped project, and the layer does not yet deliver the roborev operating skill or review guidelines. SCOPE (narrowed 2026-11-08, maintainer 'yes to both'; worktree wiring dropped — v4 post-commit hook verified firing in worktrees Nov 8): deliver (a) the stamped roborev skill (dotagents surface via agents.toml.jinja + template/.agents/skills) and (b) minimal REVIEW.md seeding at stamp time as an overlay-managed block (findings from APT-38's research, docs/research/roborev-hooks.md).

Ship:
- Fresh stamp delivers the roborev skill via the real stamping channels (agents.toml.jinja declaration; skill content under template/.agents/skills) — never fragments/dotagents, which is not a stamping channel
- Fresh stamp seeds a minimal REVIEW.md (overlay-managed block) so reviews get project conventions instead of generic instructions
- Existing roborev wiring (mise pin, tasks, ignore, AGENTS.md bullet) keeps its stamp-matrix assertion coverage

Constraints:
- Stamp-matrix assertion lives in the stamp-matrix fixture, not a one-off script
- Verification runs against a disposable stamp root, never the layer repo
- Skill delivery path follows lore [01a1b81e]: skills reach stamped projects only via template/agents.toml.jinja

Decision record: Agreed with the maintainer 2026-11-04 (verify via stamp matrix + fresh-project smoke, mirroring apt-13); amended 2026-11-08 (scope narrowed to skill + REVIEW.md).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Fresh stamp carries the full roborev wiring: mise pin (github: backend), tasks.roborev-start/-status/-fix, .roborev/ gitignore line, AGENTS.md fast-loop bullet
- [ ] #2 Stamp-matrix assertion covers the roborev fragment merge
- [ ] #3 roborev init + roborev status run on a fresh stamped project with a git repo
- [ ] #4 Fresh stamp delivers the roborev skill via agents.toml.jinja + template/.agents/skills (never fragments/dotagents, which is not a stamping channel)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
SCOPE TRIM (2026-11-08, maintainer 'yes to both' on APT-38): worktree-wiring scope dropped — v4 post-commit hook verified firing in worktrees (Nov 8, post-commit.log). APT-26 narrows to: stamped roborev skill (dotagents, via agents.toml.jinja) + minimal REVIEW.md seeding at stamp time (overlay block).
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
