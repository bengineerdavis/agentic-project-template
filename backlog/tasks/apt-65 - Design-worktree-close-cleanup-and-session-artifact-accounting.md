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
Suggested skills (call when grabbed):

- `grilling` and `domain-modeling` — the `/grill-with-docs` flow; call the Skill tool twice, keep one ticket per session, and record decisions in durable spec/decision docs.
- `review-best-practices` — compare existing tools and standards against the requirement before proposing anything new; record rejected options.
- `codebase-design` — use the seam/module vocabulary for the worktrunk-hook, wrapper, or context-manager boundary.
- `writing-for-agents` — governs any spec, decision, rule, skill, or agent-facing document this task writes.
- `backlog-task` — when creating or editing follow-up task records.
- `commit-hygiene` — before committing task or decision changes.
- If the checkout, worktree, or task state is diverged or unclear: `reconcile-workflow` before claiming.
- If a question needs a runnable answer: `prototype` is the expected detour for the close lifecycle or confirmation flow (throwaway on a prototype branch), bridged with `handoff` out and back.
- After decisions: `to-spec` then `to-tickets` if the follow-up is a multi-session build; otherwise `implement` here (`tdd` for behavior work, `code-review` before landing, `pr` when publishing). Use `retro` at close if environment learnings surfaced.
- Manual-step reminder: when the session reaches a user-invoked step (such as `to-spec`, `to-tickets`, `implement`, `handoff`, or `retro`), stop and remind the user which manual step is ready and why this session chose it (1–2 sentences) for now; the model cannot invoke it.

Session reference: OpenCode `ses_e86d17045ffe1HLPEq3DR0VSi1` (2026-12-20,
copier-cat workspace) — originating discussion of temporary handoffs,
leftover artifacts, worktree-close cleanup, state management and concurrency,
inter-repo forwarding, and lore's replaceable knowledge loop. Session
context/evidence map:
`/home/bdavis/.cache/tmp/opencode/handoff-agentic-template-handoff-lifecycle-2026-12-20.md`
(temporary; delete after use).

Fresh-session pickup: claim this task in a worktree from the current `main`,
read this task and the linked handoff context map, and call the `handoff` skill
when transferring to another session. The task record and repository artifacts
remain authoritative if the temporary map is gone; delete the map once the work
is complete or abandoned.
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
2026-12-21 — candidate behavior contract from the DOT-410 retro; input to
grill, not settled:

1. Worktrunk `pre-merge` runs `roborev review --branch --wait` — aggregate
   review at the integration point; exit 1 blocks the merge.
2. `pre-remove` inspects, reports, and requests confirmation before
   deletion — the destructive-artifact gate.
3. `post-remove` does background, best-effort cleanup.
4. Semantic disposition stays human: roborev reports missing requirements;
   deferral adjudication, ownership, and claim release are HITL decisions.
5. A Python context-manager companion serves in-process callers only; hooks
   remain the lifecycle trigger (SIGKILL, host failure, and another
   session's `wt remove` stay outside its reach).
6. Artifact declaration/fate and the worktrunk-hooks / agentic-CLI /
   user-dotfiles boundary consume this task after APT-64's state classes.

Dotfiles PR #229 already gates commit and push; dotfiles DOT-487 queues the
pre-merge hook patch that extends option E to the integration point.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
