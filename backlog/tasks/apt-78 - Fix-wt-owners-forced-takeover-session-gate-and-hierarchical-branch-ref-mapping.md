---
id: APT-78
title: Fix wt-owners forced-takeover session gate and hierarchical branch ref mapping
status: To Do
created_date: 2026-12-28 23:43
labels:
  - roborev
  - security
  - worktrees
priority: high
references:
  - roborev job 1809
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

Why: The origin/main reconciliation merge (1f4df95) brought in `template/scripts/wt-owners.sh`; roborev job 1809 reviewed the merge and found two Medium defects in the script's branch-ownership enforcement. (1) The documented forced-takeover override `wt-owners release <branch> --force --reason ...` succeeds without `--session`, writing a replacement claim with an empty session and `harness: none`; `session_is_live` treats an empty session as dead, so subsequent checks by any session pass and ownership silently stops protecting the branch. (2) The sed expression mapping branch names to ref names uses basic regex where `+` is literal, so slashes are not collapsed: claiming `feature` creates `refs/wt-owners/feature`, and claiming `feature/x` then exits 128 because git cannot create a ref beneath an existing file ref; unclaimed branches pass `check`, so the second branch loses commit protection.

Ship:

- Require a non-empty session ID before a forced takeover may replace a claim, and include `--session <ID>` in the suggested override command; preserve the agent, reason, and terminal gates; a refusal leaves the original claim unchanged.
- Fix the branch-to-ref mapping so hierarchical branch names coexist, e.g. `sed -E 's#[/ ]+#-#g'` (or equivalent parameter expansion), keeping valid, readable ref names.
- Regression tests: follow the printed recovery flow and verify another session stays blocked afterward; prove claims for `feature` and `feature/x` can coexist.

Constraints:

- `template/scripts/wt-owners.sh` and `tests/test_wt_owners.py` are origin-maintained harness files; make the minimal behavioral change and keep their existing test conventions.
- Use TDD for the two behavioral regressions; run `mise run test` before landing.
- Findings recorded from roborev job 1809; the merge commit is the parent where these were surfaced.

Suggested skills (call when grabbed):

- `tdd` — red-green for the two regressions.
- `commit-hygiene` — before committing.
- `reconcile-workflow` — if worktree or ownership state is unclear before claiming.

Manual-step reminder: when the session reaches a user-invoked step (such as `to-spec`, `to-tickets`, `implement`, `handoff`, or `retro`), stop and remind the user which manual step is ready and why this session chose it (1–2 sentences); the model cannot invoke it.

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria

<!-- AC:BEGIN -->

- [ ] #1 Forced takeover requires a non-empty `--session`; refusal leaves the original claim unchanged, and the suggested override command includes `--session <ID>`.
- [ ] #2 Branch names with hierarchical components map to sibling ref names (e.g. `feature` and `feature/x` can both be claimed and both protect their branches).
- [ ] #3 Regression tests cover both behaviors and pass with `mise run test` (full suite green).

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
