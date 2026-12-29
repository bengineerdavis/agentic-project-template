---
id: APT-77
title: Explore APM for agentic dependencies and track OpenAPM as an open standard
status: To Do
created_date: 2026-12-27 06:38
labels:
  - research
  - standards
  - agent-dependencies
references:
  - https://github.com/cncf/sandbox/issues/552
  - https://github.com/microsoft/apm
  - https://microsoft.github.io/apm/specs/openapm-v100/
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

Why: The CNCF Sandbox vote for Agent Package Manager (APM,
`microsoft/apm`) passed 2026-12-15, and APM has since shipped v1.0.0/v1.0.2
with the OpenAPM 1.0.0 specification (compatibility guarantee; Apache-2.0),
covering declarative manifests (`apm.yml`), lockfiles (`apm.lock.yaml`),
policies, transitive resolution and multi-harness deployment of skills,
instructions, prompts, agents, hooks and MCP servers. The template's
agentic dependency layer declares skills with dotagents
(`agents.toml`/`agents.lock`), and the maintainer wants to build the
templates from APM/OpenAPM once it is an open standard, but no task
evaluates the fit or tracks whether standardization happens.

Ship:

- A primary-source research report under `docs/research/` on APM and
  OpenAPM: manifest/lockfile/policy formats, dependency resolution,
  primitive types and target matrix (including `opencode`),
  audit/policy/SBOM and registry surfaces, licensing, governance and
  adoption evidence; compared with the templates' current dotagents
  `agents.toml`/`agents.lock` plus stamped agent configuration, with
  rejected options and reasons.
- A standardization watch plan: the concrete signals and thresholds that
  would mark APM/OpenAPM as an open standard (CNCF onboarding and neutral
  asset/repo/trademark transfer, spec governance independent of the
  reference implementation, normative registry HTTP API, independent
  implementations and conformance, release/compatibility discipline),
  where to track each (sources and cadence), and adoption gates/decision
  triggers for the templates.
- A durable recommendation: whether and when the templates should build on
  APM/OpenAPM, which template layers consume which pieces
  (skill/package distribution, lockfile, MCP wiring, policy/audit/SBOM),
  the migration or coexistence path from dotagents, and a follow-up task
  split.

Constraints:

- Exploration/research only; no template, CLI, stamped-project, or runtime
  mechanism changes here.
- Compare against the current stack and overlapping formats, not in
  isolation: dotagents, Agent Plugins v1, MCP Registry, AGENTS.md, Vercel
  Labs skills, agentregistry, Git submodules.
- Evidence: primary sources for material claims (CNCF issue #552,
  `microsoft/apm` releases/repo, OpenAPM 1.0.0 spec and conformance pages,
  CNCF onboarding records); attach as-of dates; distinguish shipped
  surfaces from reserved ones (registry API, signing/provenance,
  workspaces, version withdrawal).
- Scope spans the templates workspace; this repo is the hub. Coordinate
  with APT-56 (dotagents MCP projection) and other dependency or
  skills-distribution tasks; do not duplicate their decisions.
- Per `.context/ai-rules.md`, do primary-source reading in the main
  session, not a dispatched research subagent; do not hand-edit `.lore.md`.
- Do not call the `research` skill or dispatch a research subagent: its
  orchestration conflicts with the main-session requirement and can
  reproduce the documented conversation-recapitulation failure (roborev
  job 1520 finding). Run the reading and synthesis directly here; use
  `review-best-practices` for the comparison survey, and reference the
  research skill's report structure as material only.
- Keep the watch plan lightweight: use existing task store, spec, and
  docs; no new schedules or CI jobs unless a follow-up task justifies them.

Agreed with the maintainer 2026-12-26: explore APM for agentic
dependencies and how to track APM/OpenAPM becoming an open standard before
building the templates on it; research only, implementation stays in
follow-ups.
Suggested skills (call when grabbed):

- `review-best-practices` — compare existing tools and standards against the requirement before proposing anything new; record rejected options.
- `writing-for-agents` — governs any spec, decision, rule, skill, or agent-facing document this task writes.
- `backlog-task` — when creating or editing follow-up task records.
- `commit-hygiene` — before committing task or decision changes.
- If the checkout, worktree, or task state is diverged or unclear: `reconcile-workflow` before claiming.
- If the adoption decision needs the maintainer's judgment: `grilling` and `domain-modeling` — the `/grill-with-docs` flow; keep one ticket per session and record decisions in durable spec/decision docs.
- After decisions: `to-spec` then `to-tickets` if the follow-up is a multi-session build; otherwise `implement` here (`tdd` for behavior work, `code-review` before landing, `pr` when publishing). Use `retro` at close if environment learnings surfaced.
- Manual-step reminder: when the session reaches a user-invoked step (such as `to-spec`, `to-tickets`, `implement`, `handoff`, or `retro`), stop and remind the user which manual step is ready and why this session chose it (1–2 sentences) for now; the model cannot invoke it.

Session reference: OpenCode `ses_d49da6261ffeDXc7t5DqE4rIPd` (2026-12-26,
templates workspace) — maintainer requested APM/OpenAPM backlog exploration
from CNCF Sandbox issue #552.

Related: APT-56 (dotagents MCP projection); references:
https://github.com/cncf/sandbox/issues/552,
https://github.com/microsoft/apm,
https://microsoft.github.io/apm/specs/openapm-v100/,
https://microsoft.github.io/apm/specs/conformance/.

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria

<!-- AC:BEGIN -->

- [ ] #1 The primary-source research report exists under `docs/research/` with as-of dates, APM/OpenAPM fit against dotagents and overlapping formats, and rejected options with reasons.
- [ ] #2 The standardization watch plan names signals, thresholds, sources, cadence, and adoption gates/triggers for the templates.
- [ ] #3 The durable recommendation states whether/when the templates should build on APM/OpenAPM, what each template layer consumes, the dotagents migration/coexistence path, and the follow-up task split.
- [ ] #4 `uv run backlog-py board` shows APT-77 with its full description and acceptance criteria.

<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->

2026-12-26 — queued at the maintainer's direction from CNCF Sandbox issue
#552. Created in the local main checkout; the CLI assigned APT-70, which
collides with APT-70 on origin/main and the apt-23/apt-76 worktrees, so
the record was renumbered to APT-77 before publishing (see APT-72).

State snapshot checked 2026-12-26 (re-verify in the research task):
CNCF Sandbox vote passed 2026-12-15 (8 in favor, 0 against, 1 abstain; issue
#552 shows no onboarding update yet). APM v1.0.0 released 2026-12-18 with
OpenAPM 1.0.0 and a compatibility guarantee; latest release v1.0.2
(2026-12-26). The conformance page targets OpenAPM 1.0.0 and regenerates
`CONFORMANCE.md`/`CONFORMANCE.json` from in-tree tests of the reference
implementation. Registry HTTP API, publisher signing/provenance, workspaces
and version withdrawal remain non-normative/reserved. Spec edits still run
through `microsoft/apm` under its maintainers' governance; no standards-body
submission or independent conformance evidence recorded yet.

<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done

<!-- DOD:BEGIN -->

<!-- DOD:END -->
