---
id: APT-59
title: Verify a PR head updated by the branch sync
status: To Do
created_date: 2026-12-17 04:23
updated_date: 2026-12-17 05:25
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Why: branch-sync updates behind PRs through `PUT /pulls/{n}/update-branch` with the repository `GITHUB_TOKEN`. GitHub does not create new workflow runs for events the token raises; the one that appears is a pull_request synchronize run in approval-required state, which executes no job until a writer approves it. So the merge commit the sync pushes to a PR head gets no executed CI (dotfiles PR #203 head 256ddc6da: run 48994547750, zero jobs), and the PR keeps the check belonging to the previous head. On 2026-12-12 that let PR #203 in bengineerdavis/dotfiles merge after the sync had updated its branch with a duplicated task id: main's DOT-406 and the branch's DOT-406 both landed, `tests/backlog` went red on main (`Duplicate task id DOT-406`), and the duplicate was renumbered to DOT-418 in 759388ffa.

Ship:

- Verification of the head the sync produces: the task-store integrity check runs against the updated head, or the sync declines the update when it cannot be verified.
- Stamped guidance that the merge gate reads checks for the current head SHA, naming the 2026-12-12 duplicate-id case as the failure it prevents.

Constraints:

- Clean merges only: no rebase, no force-push, no PR code execution (APT-32 boundary).
- A synced PR must stay cheap to keep current; the fix may not replace a clean merge with a manual loop.
- The change lands with APT-32's branch-sync work (PR #4): `template/.github/workflows/branch-sync.yml`, `template/scripts/sync-pr-branches.py`, `template/docs/branch-sync.md.jinja`, and their tests.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A PR head updated by the sync carries its own check result, or the sync declines to update that PR.
- [ ] #2 The check fails on a tree holding two task files with one id and passes on unique ids, seen failing before the fix.
- [ ] #3 Stamped guidance names the stale-head failure and the 2026-12-12 DOT-406 case.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
Background from dotfiles (DOT-434): local stopgap PR #217, commit `3990bdee`. `scripts/sync-pr-branches.py` waits for the updated head after `update-branch` (202 Accepted) and dispatches `tests.yml` via `workflow_dispatch` with `inputs.base`; `tests.yml` accepts `workflow_dispatch` with that input; `branch-sync.yml` gains `actions: write`. This task supersedes that patch when the template ships the fix.
Measured after the stopgap merged in dotfiles (2026-12-17, `c74f876af`): the sync dispatched Tests via workflow_dispatch for 9 PRs; #216's run completed success on the updated head `41b7dc8e`. The check run exists on the commit API but does not appear in the PR statusCheckRollup / gh pr checks (empty on #216, #209, #208, #207). A template fix should also surface the result on the PR — for example a credential other than GITHUB_TOKEN so the pull_request synchronize run auto-executes, or an explicit commit status.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
