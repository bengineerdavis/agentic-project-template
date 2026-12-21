---
id: APT-64
title: Define agentic state management and concurrent-session model
status: To Do
created_date: 2026-12-20 21:46
labels:
- design
- state-management
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Stateful sessions create durable, temporary, ignored, outside-worktree, and
cross-repository state, but the agentic spec has no single model for ownership,
scope, lifetime, cleanup, or concurrent multi-repository sessions. `spec.md`
and `ARCHITECTURE.md` cover isolation and task state, not the whole state
lifecycle.

Ship:

- Grilling decisions defining state classes, scope boundaries, ownership,
  lifecycle, cleanup authority, and concurrency rules for agent-created state:
  tracked durable repo files, gitignored or generated state, worktree-local
  scratch, repo-external temp and handoff files, and cross-repo or domain
  knowledge and records.
- Spec and architecture changes recording the model, including whether a new
  layer or updated behaviors are required under the one-concern-per-layer rule.
- Explicit follow-up task boundaries or superseding records for APT-65
  (worktree cleanup), APT-66 (handoffs), APT-67 (inter-repo forwarding), and
  APT-68 (learning pipeline).

Constraints:

- Grilling/design task only; do not implement mechanisms here.
- Read `spec.md`, `ARCHITECTURE.md`, `.context/ai-rules.md`, and existing
  state/decision records before deciding layer placement; mark ambiguity with
  a safe default and owner.
- Preserve boundary owners: base templates own language state; chezmoi owns
  personal/global state; the agentic layer stamps only project-agent concerns.
- Do not duplicate copier-cat C7 (learnings routing), push-it-forward design
  (ballet BAL-11), or ai-prompt-library APL-27; link them.

Agreed with the maintainer 2026-12-20: state management and stateful agent
concurrency across one or more repositories is a first-class agentic-spec
concern.
Suggested skills (call when grabbed):

- `grilling` and `domain-modeling` — the `/grill-with-docs` flow; call the Skill tool twice, keep one ticket per session, and record decisions in durable spec/decision docs.
- `review-best-practices` — compare existing tools and standards against the requirement before proposing anything new; record rejected options.
- `writing-for-agents` — governs any spec, decision, rule, skill, or agent-facing document this task writes.
- `backlog-task` — when creating or editing follow-up task records.
- `commit-hygiene` — before committing task or decision changes.
- If the checkout, worktree, or task state is diverged or unclear: `reconcile-workflow` before claiming.
- If a question needs a runnable answer: `prototype` (throwaway on a prototype branch), bridged with `handoff` out and back.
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
- [ ] #1 State classes, scope boundaries, ownership, lifecycle, cleanup authority, and concurrency rules are recorded in durable spec/decision artifacts.
- [ ] #2 Spec/architecture layer placement is recorded (new or updated behavior, or an explicit decline with reason).
- [ ] #3 Follow-up task edges or superseding records are recorded for APT-65, APT-66, APT-67, and APT-68.
- [ ] #4 uv run backlog-py board shows APT-64 with its full description and acceptance criteria.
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
