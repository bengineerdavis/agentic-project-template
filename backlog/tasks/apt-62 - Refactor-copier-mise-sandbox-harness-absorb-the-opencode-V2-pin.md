---
id: APT-62
title: Refactor copier-mise-sandbox harness; absorb the opencode V2 pin
status: To Do
created_date: 2026-12-19 16:35
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
copier-mise-sandbox's working tree carries uncommitted edits that replace
its opencode 1.18.30 pin with the V2 http-backend pin proven in
agentic-project-template (fragments/tools/opencode/mise.toml). The pinned
1.18.30 is not installed on this machine, so mise shim resolution for
opencode fails in that repo today. The repo has no backlog store, so the
hub tracks this work. The maintainer plans a harness refactor.

Ship:

- The uncommitted http:opencode pin changes landed so the sandbox and its
  stamps resolve opencode 2.0.32
- The refactor scope decided with the maintainer and recorded with an
  owner and a date

Constraints:

- copier-mise-sandbox has no backlog store; init one only if the refactor
  calls for it, otherwise this task tracks the work from the hub
- HANDOFF.md carries the sandbox's provenance convention; keep it in step
- The pin pattern to absorb: version, all four URLs, and all four
  checksums bump together (agentic fragments/tools/opencode/mise.toml)
- tombi formats all *.toml; mise task names use hyphens, never colons

Decision record: Agreed with the maintainer 2026-11-03: the sandbox is
probably going to be refactored; the pin lands inside the refactor rather
than as a standalone commit.

Related: APT-21 (Done) diagnosed the V1/V2 clash and produced the pin
pattern this task absorbs; apt-5 (Done) is the earlier sandbox-sourced
port. No duplicate exists — these are the only sandbox-touching tasks in
the store.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 copier-mise-sandbox git status is clean with the http:opencode pin present in mise.toml and template/mise.toml.jinja
- [ ] #2 mise exec -- opencode --version reports 2.0.32 in copier-mise-sandbox
- [ ] #3 The refactor scope is recorded with an owner and a date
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
