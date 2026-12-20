---
id: APT-65
title: Design worktree-close cleanup and session artifact accounting
status: To Do
created_date: 2026-12-20 21:46
dependencies:
- APT-64
labels:
- design
- state-management
- worktrees
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Worktrunk branch close or merge leaves loose and temporary session files with
no mechanism to report, confirm, or clean them. A session can also write
outside its worktree without a record, and `.gitignore` does not distinguish
deliberate long-term ignored state from temporary debris.

Ship:

- Grilling design for a worktree/branch-close lifecycle using worktrunk hooks
  or a companion wrapper with Python context-manager semantics: what is
  inspected, cleaned, confirmed, or reported on close, and what feedback the
  closer receives.
- Design for declaring session-created artifacts and their fate: tracked vs
  ignored long-term paths, temporary or loose files, out-of-worktree write
  records or allowlists (if allowed), and artifact types such as handoff files
  by scope.
- Spec and architecture decisions plus an implementation follow-up task split,
  including the boundary between worktrunk hooks, agentic CLI/scripts, and
  user-level dotfiles.

Constraints:

- Grilling/design task only; split implementation into follow-up tasks after
  decisions.
- Distinguish disposable paths from durable evidence; never silently delete
  another session's work (name leftovers, never auto-delete).
- Require confirmation before destructive cleanup; reuse worktrunk and
  existing tooling before inventing a new engine; keep the mechanism
  tool-agnostic where possible.
- Coordinate the state taxonomy with APT-64 and the handoff artifact contract
  with APT-66.

Agreed with the maintainer 2026-12-20: branch-close cleanup should automate
confirmations and feedback, and loose or temporary session files need a
declared or recorded fate.
Session reference: OpenCode `ses_e86d17045ffe1HLPEq3DR0VSi1` (2026-12-20,
copier-cat workspace) — originating discussion of temporary handoffs,
leftover artifacts, worktree-close cleanup, state management and concurrency,
inter-repo forwarding, and lore's replaceable knowledge loop. Session
context/evidence map:
`/home/bdavis/.cache/tmp/opencode/handoff-agentic-template-handoff-lifecycle-2026-12-20.md`
(temporary; delete after use).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Branch-close lifecycle behavior (inspect, clean, confirm, report, feedback) and tool/ownership split are recorded in durable decisions/spec.
- [ ] #2 Session artifact declaration, ignored-path purpose, out-of-worktree write record/allowlist, and handoff scope boundaries are defined or explicitly declined with reason.
- [ ] #3 Implementation follow-up task(s) with acceptance criteria and blocking edges are created; no implementation is performed in this design task.
- [ ] #4 uv run backlog-py board shows APT-65 with its full description and acceptance criteria.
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
