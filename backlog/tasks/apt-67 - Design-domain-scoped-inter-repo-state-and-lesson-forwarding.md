---
id: APT-67
title: Design domain-scoped inter-repo state and lesson forwarding
status: To Do
created_date: 2026-12-20 21:46
dependencies:
- APT-64
labels:
- design
- state-management
- inter-repo
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Learnings and state that should leave one repository have no domain or
subject routing model: repositories and tools are subject-matter owners for
different areas, push-it-forward handles upstream contribution, and
copier-cat C7 routes learnings. Shared, split, or refined state has no agreed
destination, tool, or scope metadata.

Ship:

- Grilling decisions defining repository/domain/subject ownership and routing
  rules for inter-repo state and lessons (stay local, shared context, domain
  repository, subject-matter-expert tool repository, or upstream
  contribution), including scope metadata and consent/attribution boundaries.
- Explicit responsibility split between push-it-forward, copier-cat C7, the
  agentic layer, and repository-local task stores, citing existing records
  instead of duplicating them (copier-cat spec C7, ballet BAL-11,
  ai-prompt-library APL-27, agentic APT-49/50/51).
- Follow-up task boundaries for the agentic layer and cross-repo propagation
  that uses the APT-66 temporary handoff contract.

Constraints:

- Grilling/design task only; do not implement a new routing engine or queue.
  Prefer existing tools and standards; record rejected alternatives.
- Do not duplicate work already scoped in copier-cat, push-it-forward, or
  ai-prompt-library; send references or requests to those owners, not edits
  from this task.
- Respect contributor conventions, attribution, licensing/provenance, and
  explicit consent before external publication or target-project changes.
- Keep scope aligned with the state taxonomy from APT-64 and handoff contract
  from APT-66.

Agreed with the maintainer 2026-12-20: route inter-repo lessons and state by
domain/subject ownership using push-it-forward and copier-cat where they fit.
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
- [ ] #1 Domain/subject ownership and routing rules (stay local, shared context, domain repository, subject-matter-expert tool repo, or upstream) are recorded with scope metadata and consent boundaries.
- [ ] #2 Responsibility split among push-it-forward, copier-cat C7, the agentic layer, and local trackers is recorded with references and rejected alternatives.
- [ ] #3 Follow-up tasks for the agentic layer and cross-repo propagation are recorded with owners; no new routing engine or queue is implemented.
- [ ] #4 uv run backlog-py board shows APT-67 with its full description and acceptance criteria.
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
