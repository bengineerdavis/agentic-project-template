---
id: APT-30
title: Guard against copier dirty-template WIP stamps
status: Done
created_date: 2026-11-04 19:58
updated_date: 2026-12-19 17:29
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Uncommitted template edits make copier record an ephemeral WIP-commit SHA from a temporary clone into the stamped .agentic-answers.yml (_commit); every later update fails with 'pathspec did not match' until hand-repaired. Hit twice in the apt-22 session (d12d740, 8b1cce4). Retro 2026-11-04 finding #2.

Ship:

- test-template asserts, after its update scenario, that the recorded _commit resolves via git cat-file -e (fails when the dirty-template trap fired)

Constraints:

- The check lives inside the stamp-matrix task, not a separate manual step
- Keep the failure message naming the trap ('dirty template produced an ephemeral WIP SHA; commit template work before stamping')
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 test-template's update scenario asserts the stamped _commit resolves (git cat-file -e) and names the dirty-template trap in its failure output
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
Taken 2026-12-19: worktree apt-30-dirty-template-guard. Evidence base: 2026-11-03 apt-22 session diagnosis (stamp matrix died at update with 'pathspec did not match'; root cause copier recording an ephemeral WIP SHA from its temp clone when the template tree is dirty).
Guard verified both ways in worktree apt-30-dirty-template-guard (commit b2ffc90): dirty tree (modified tracked file) → matrix fails with the named trap message and the ephemeral SHA; clean tree → full matrix green, update smoke OK. Check placed before the update call so copier's cryptic pathspec error never masks the named failure. Dogfood note: the guard caught its own author's uncommitted mise.toml edit on the first green attempt.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->
## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
