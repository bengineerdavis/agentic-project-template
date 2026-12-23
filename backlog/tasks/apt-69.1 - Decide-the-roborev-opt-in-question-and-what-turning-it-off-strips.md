---
id: APT-69.1
title: Decide the roborev opt-in question and what turning it off strips
status: In Progress
created_date: 2026-12-21 20:45
labels:
- wayfinder:grilling
parent_task_id: APT-69
assignee:
- opencode
updated_date: 2026-12-23 02:41
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
roborev is stamped into every project with no copier question. include_lore, include_backlog and include_git_ai already gate their files through CONDITIONAL_PATHS and strip helpers in stamp.py, so a gate for roborev has a pattern to follow.

Question:

- Should copier.yml gain include_roborev, what is its default, and which stamped pieces does false remove: fragments/tools/roborev/ (mise pin, tasks, .roborev/ ignore, AGENTS.md bullet), the roborev lines in the mise-layer install task, the review-findings skill, and roborev mentions in ai-rules, glossary, task-workflow and references docs?
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Answer recorded: the flag name, its default, and the full list of what false removes
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
Q1 answered 2026-12-22 (author picked option a): copier.yml gains include_roborev, default true. Existing projects keep roborev; matches include_backlog. Rejected: (b) default false, because every project stamped today would have to opt back in; (c) no question, because it keeps roborev on machines without the daemon and only fixes warnings. Open: Q2, the full list of what false removes.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
