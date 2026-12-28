---
id: APT-60
title: Carry the PR-eligible check rule into stamped guidance
status: To Do
created_date: 2026-12-17 15:52
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Why: in bengineerdavis/dotfiles, a branch-sync workflow updated PR branches under GITHUB_TOKEN and the heads lost PR-visible verification: the pull_request synchronize run waits for approval and executes no job, and a workflow_dispatch job's checks never appear in a pull request's checks section or satisfy required status checks, even on the exact head SHA (GitHub docs, Troubleshooting required status checks, checked 2026-12-17). PR #203 merged on a superseded head and carried a duplicate DOT-406; dotfiles patched around it in PR #217 (dispatch), PR #223 (commit status branch-sync/tests), PR #226 (head-SHA CI check) and .roborev.toml review_guidelines.

Stamped projects inherit workflows and agent guidance from this template; the GitHub Actions eligibility rule is a forge-level truth that applies to any stamped project that adds a sync, automation, or CI gate. It is not yet in the template's guidance.

Ship:

- Stamped guidance (doc fragment or reviewer guidance) stating which events produce PR-evaluated checks (push, pull_request, pull_request_review, pull_request_target, deployment, deployment_status) and that workflow_dispatch job checks never satisfy PR checks or required status checks, naming the PR-eligible alternatives: a commit status via statuses: write, a non-GITHUB_TOKEN credential for the triggering run, or a GitHub App check run.
- A pointer from the branch-sync work (APT-32 / APT-59) to that guidance.

Constraints:

- Fold the branch-sync specifics into APT-59 rather than duplicating its acceptance criteria here.
- Keep the wording from the measured failure (dotfiles PR #203, run 48994547750) so the rule carries its failure shape.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Stamped guidance names the eligible trigger events, the workflow_dispatch exclusion, and at least one PR-eligible alternative (commit status, non-GITHUB_TOKEN credential, or GitHub App check run).
- [ ] #2 APT-32 and APT-59 point at the guidance, or its wording is folded into APT-59.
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
