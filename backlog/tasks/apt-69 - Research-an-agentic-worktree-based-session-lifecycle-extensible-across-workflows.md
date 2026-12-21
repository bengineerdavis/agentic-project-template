---
id: APT-69
title: Research an agentic worktree-based session lifecycle extensible across workflows
status: To Do
created_date: 2026-12-21 15:53
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The DOT-410 semantic-review/closeout retro and the maintainer's direction (2026-12-21) point past the individual design slices: an agentic session lifecycle built on worktrees — start, work, merge, close, artifact accounting — that different workflows can extend, rather than one mechanism per workflow. APT-64 owns the state model, APT-65 the close cleanup, APT-66 the handoff lifecycle, and APT-67 the forwarding; none owns the unifying lifecycle question or the evidence gathering it needs.

Ship:

- A deep-research report on existing worktree and session lifecycle mechanisms (worktrunk, roborev, agent harnesses, practitioner patterns), evidence-ranked, with rejected options and reasons.
- ADHD-mode divergent ideation over the lifecycle design space, scored and clustered, with named traps and recorded survivors.
- A durable recommendation: whether a unified lifecycle design is warranted, which APT-64–68 edges it would change, and the follow-up task split.

Constraints:

- Research and ideation only; nothing is implemented and no new mechanism is built here.
- Coordinates with APT-64 and APT-65 without superseding them; proposed edge changes are recorded as proposals, not edits to those tasks.
- Evidence: current codebase state for system behavior, independent corroboration for material web claims, conditions and unchecked scope attached; merge duplicates and replace superseded evidence.
- Durable findings land in tasks/specs/docs; only the transfer document is temporary.

Requested by the maintainer 2026-12-21: queue the worktree-based agentic lifecycle question as deep-research and ADHD-mode session requests, extensible to different workflows.

Suggested skills (call when grabbed): `research` carries the deep-research session mode; `backlog-task` for the follow-up task split; `commit-hygiene` before committing. ADHD-mode divergent ideation is requested as a session mode; its skill currently has no ai-prompt-library skills/ home (see Implementation Notes).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The research report exists with evidence-ranked options and rejected options with reasons
- [ ] #2 The ideation record exists with scored branches, clustered survivors, and named traps
- [ ] #3 The durable recommendation states whether to proceed, the proposed APT-64-68 edge changes, and the follow-up task split
- [ ] #4 uv run backlog-py board shows this task with its full description and acceptance criteria
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->
2026-12-21 — queued at the maintainer's direction. The `adhd` skill
(parallel divergent ideation) is reachable in the author's opencode
sessions but has no ai-prompt-library `skills/` home — only
`prompts/adhd` material — so it is not declared in `agents.toml` and
cannot be stamped to other machines. If APT-stamped sessions elsewhere
should run ADHD-mode ideation, the skill needs a distribution home
first; that is a maintainer decision.

2026-12-21 — first ADHD-mode run executed early at the maintainer's
request (5 isolated divergent frames, 30 ideas; scored/clustered; top 3
deepened). Distillation:

Clusters by angle: evidence-by-construction (deposit at acquisition,
closeout reconciles rather than reconstructs); refusal-by-default
dispositions (deferral valid only with the owner's recorded acceptance;
lapse is not release; scrap needs a human signature); death-by-
construction artifacts (scratch and handoffs die with the worktree;
promotion is the sole survival path); lifecycle-as-data (session-kind
profiles declare which artifacts and hooks apply); synchronous
detection (the hook enabling a transition is the one verifying it — no
later sweep); inheritance/chain transfer (forks and lease adoption move
state without documents).

Shortlist: (1) born-doomed artifacts — post-remove inventory gate,
promotion into task files as the only survival path, temp-dir pileups
become structurally impossible; (2) disposition-as-commit-trailers —
`Survived:` / `Changed-intent:` / `Deferred-owner:` trailers accumulate
on the branch, roborev goal review reads the trail and treats any
behavior with no trailer as a candidate silent drop, humans arbitrate
residuals; (3) acceptance-gated deferrals — a deferral's acceptance_ref
must resolve to a record authored by someone other than the session,
else it downgrades to silently-dropped with a visible incident.

Traps flagged: reconstructing a reviewable branch at close (the review
certifies only the reconstruction — the audit hole); an "abandoned"
terminal state with an empty checklist (invites gaming); batched sweep
waves (a sweeper engine in disguise, violates the no-second-engine
constraint).

Load-bearing risks: misclassification at promotion is irrecoverable
data loss (mitigate with a hard, human-confirmed inventory gate);
trailer integrity (a false `Survived:` stamp must be treated as a claim
to verify, never evidence); ack fatigue and identity gaming (standing
consents with expiry, borrowed from contract law's duty-to-speak, cap
the request volume).
<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done
<!-- DOD:BEGIN -->
<!-- DOD:END -->
