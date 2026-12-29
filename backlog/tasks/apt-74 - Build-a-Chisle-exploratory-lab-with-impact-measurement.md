---
id: APT-74
title: Build a Chisle exploratory lab with impact measurement
status: To Do
created_date: 2026-12-23 02:34
updated_date: 2026-12-23 02:35
labels:
- research
- tooling
references:
- https://github.com/JayPokale/Chisle
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chisle (github.com/JayPokale/Chisle, MIT, npm `chisle`) is a token-reduction ruleset for coding agents. It installs rulesets plus tool-output filters into 13 agents, OpenCode among them, and publishes its own benchmark method. Its published numbers come from its author on Claude Code with the maintainer’s prompts, not from this repository’s work, so they do not predict what it would save here. No measurement of agent token cost exists in this repository, so no class of tool in this space — Chisle, caveman, ponytail, or RTK — can currently be accepted or rejected on evidence.

Ship:

- A scratch lab under `.scratch/` holding the investigation: what Chisle installs per agent, which files it writes, what its uninstall path restores, and the same inventory for at least two alternatives.
- A written measurement method that defines the unit of impact, the baseline arm, the number of runs, and what counts as a regression, so a later result is comparable rather than anecdotal.
- A task set drawn from this repository’s own recorded sessions — a stamp matrix run, a merge-logic test run, and a backlog edit — standing in for the use cases the tooling would actually serve.
- Measured before/after figures for each arm on those tasks, with the raw transcripts kept, including runs where the tooling loses.
- A recommendation naming one option, the evidence behind it, and each rejected option with what disqualified it.

Constraints:

- Exploration only: the lab stays in `.scratch/` and stamps nothing. Any adoption is a separate task against a defined layer, since a ruleset that writes agent config files matches no existing layer (L0–L7) until one is defined.
- Do not install Chisle or any alternative into the live OpenCode configuration or the user’s deployed files; confine installs to a disposable sandbox and record the exact paths each one writes.
- Every candidate passes a license check before it is run: a LICENSE file in the repository and, for any skill, a license field in its frontmatter. Chisle is MIT; its bundled rulesets derive from caveman and ponytail under NOTICE, so verify those terms separately.
- Accuracy is the gate, not token count: a reduction that changes a task outcome is a regression, however cheap.
- Treat the published benchmarks as the author’s claims, not as evidence; cite only figures measured here.
- Model calls cost money — agree the arm count and run count with the maintainer before executing the measurement.

Agreed with the maintainer 2026-12-21: explore Chisle and comparable tools, and define how to measure their impact against this project’s own use cases.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A scratch lab under .scratch/ records what Chisle and at least two alternatives install per agent, the files each writes, and what each uninstall path restores.
- [ ] #2 A written measurement method fixes the unit of impact, the baseline arm, the run count, and the regression threshold before any run executes.
- [ ] #3 The task set is drawn from this repository: a stamp matrix run, a merge-logic test run, and a backlog edit.
- [ ] #4 Each arm has measured before/after figures on that task set, with raw transcripts retained including losing runs.
- [ ] #5 The recommendation names one option with its evidence and lists each rejected option with its disqualifying reason.
- [ ] #6 Every candidate has a recorded license check (repository LICENSE, plus frontmatter license for any skill) before it is run.
- [ ] #7 No candidate is installed into the live OpenCode configuration or deployed user files; the exact sandbox paths written are recorded.
- [ ] #8 Any run that changes a task outcome is recorded as a regression regardless of token savings.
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
