---
id: APT-66
title: Define temporary handoff lifecycle for intra- and inter-repo work
status: To Do
created_date: 2026-12-20 21:46
dependencies:
- APT-64
labels:
- design
- state-management
- handoff
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Handoffs meant to transfer context between sessions become leftover repo
artifacts: the installed handoff skill saves to temp but never deletes,
repo-root `HANDOFF.md` and tracked `.claude/HANDOFF-*` docs persist, and
`/resume` expects a project `HANDOFF.md`. The maintainer wants handoffs to be
temporary documents both intra-repo and inter-repo.

Ship:

- Grilling decisions defining handoff as a state and artifact type: temporary
  vs durable, scope (session, intra-repo, inter-repo, cross-machine), location
  (such as `$TMPDIR`/agent temp root vs repo), naming, discovery (`/resume` or
  pointer), owner, and delete-after-use or abandonment rule.
- Disposition of existing handoff leftovers and the layer-vs-dotfiles split
  for discovery, permissions, cleanup, and any mechanical guard or check.
- Follow-up implementation/design task(s) for the agentic layer plus explicit
  recommendations and owners for dotfiles/chezmoi surfaces (global `/resume`,
  tmpfiles cleanup).

Constraints:

- Grilling/design task only; record decisions in durable repo artifacts
  (spec, backlog decisions, docs), never in a temporary handoff.
- Do not edit chezmoi, ai-prompt-library, or other repositories from this
  task; report cross-repo recommendations instead.
- Durable findings, contracts, and lessons belong in tasks/specs/docs/issues;
  only the transfer document is temporary.
- Evidence checked 2026-12-20: the installed handoff skill has no delete step;
  chezmoi's `resume.md` reads project `HANDOFF.md`; Linux tmpfiles ages
  `~/.cache/tmp` after 30 days while Darwin cleanup is unhandled. Re-verify
  before acting.
- Do not delete others' leftovers without confirmation; do not hand-edit
  `.lore.md`; stay within existing alint/prek patterns.

Agreed with the maintainer 2026-12-20: handoffs are temporary documents,
deleted after use; durable outcomes live in tasks/specs/docs.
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
- [ ] #1 Handoff state/artifact type, temporary-vs-durable boundary, intra-/inter-repo scope, location, discovery, ownership, and delete-after-use decisions are recorded durably.
- [ ] #2 Existing leftover disposition and agentic-layer vs dotfiles/chezmoi ownership boundaries are recorded.
- [ ] #3 Follow-up implementation task(s) and cross-repo recommendations with owners are recorded; no other repository is modified.
- [ ] #4 uv run backlog-py board shows APT-66 with its full description and acceptance criteria.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
2026-12-21 — live specimens from the DOT-410 retro, for the leftover
disposition work:

- The evidence map this task cites
  (~/.cache/tmp/opencode/handoff-agentic-template-handoff-lifecycle-2026-12-20.md)
  was still present 2026-12-21T05:23Z, a day after it was written — the
  never-deleted-handoff pattern this task exists to end. It stays until the
  three citing tasks consume it, then it is a delete-after-use candidate.
- The retro's own transfer documents live in a dotfiles PR-branch worktree
  (.worktrees/dot-410-version/.scratch/) that goes away when PR #225 closes
  — a second instance of durable findings stranded in temporary locations.
  The durable distillation now sits in APT-64's implementation notes.
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
