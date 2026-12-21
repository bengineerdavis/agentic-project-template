---
id: APT-68
title: Design vendor-agnostic learning-to-knowledge pipeline (lore fallback)
status: To Do
created_date: 2026-12-20 21:46
dependencies:
- APT-64
labels:
- design
- state-management
- knowledge
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lore's useful retention loop — errors and bugs to session learnings, learnings
to knowledge, knowledge into project principles — is hidden in an
unconfigurable, non-extensible process that cannot be connected to formal
documents. The layer needs the good ideas in tool/vendor-agnostic form with a
fallback when a tool is absent, using legally reversible open source where
gaps remain.

Ship:

- Grilling/research extraction of lore's useful mechanics into requirements:
  configurable, extensible, visible capture; consolidation into formal
  documents, processes, scripts, best practices, policies, and guiding
  principles for humans and agents; attribution/data ownership and plain-file
  fallback.
- A review-best-practices survey of existing open-source solutions against
  those requirements, with source-verified capabilities, a license and
  legal-reversibility check, recorded rejected options, and an adopt/adapt/build
  decision.
- Integration boundary with the agentic layer knowledge tiers (L2 `.context`
  and docs), the task store, and APT-67 inter-repo routing, plus follow-up
  implementation or research tasks.

Constraints:

- Grilling/research task only; do not implement a new system or vendor
  integration here.
- Prefer plain files and existing standards; no irreversible or non-open
  lock-in; record licensing/provenance constraints and fallback behavior.
- Do not hand-edit derived knowledge files or disturb unrelated `.lore.md` or
  lore state; formal docs remain the canonical home for promoted lessons.
- Verify capability claims against installed source, runnable artifacts, or
  documented entry points; do not rely on recall for tool claims.

Agreed with the maintainer 2026-12-20: extract lore's good retention ideas into
configurable, extensible, tool/vendor-agnostic mechanisms with a documented
fallback and legal-reversibility review.
Suggested skills (call when grabbed):

- `grilling` and `domain-modeling` — the `/grill-with-docs` flow; call the Skill tool twice, keep one ticket per session, and record decisions in durable spec/decision docs.
- `review-best-practices` — compare existing tools and standards against the requirement before proposing anything new; record rejected options.
- `writing-for-agents` — governs any spec, decision, rule, skill, or agent-facing document this task writes.
- `backlog-task` — when creating or editing follow-up task records.
- `commit-hygiene` — before committing task or decision changes.
- If the checkout, worktree, or task state is diverged or unclear: `reconcile-workflow` before claiming.
- Do not call `research` or dispatch a research subagent: `.context/ai-rules.md` requires primary-source research in the main session; run the open-source survey here with `review-best-practices`.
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
- [ ] #1 Lore mechanics extracted into requirements, including configurable/visible capture and consolidation into formal documents, processes, scripts, best practices, policies, and principles for humans and agents.
- [ ] #2 Research compares existing open-source options against the requirements, verifies capability claims, checks legal/license reversibility, and records rejected options.
- [ ] #3 Decision covers adopt, adapt, or build a minimal fallback, integration with L2 docs/task store/APT-67 routing, and follow-up tasks.
- [ ] #4 uv run backlog-py board shows APT-68 with its full description and acceptance criteria.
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
