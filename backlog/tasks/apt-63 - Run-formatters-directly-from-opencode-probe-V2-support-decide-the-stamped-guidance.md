---
id: APT-63
title: 'Run formatters directly from opencode: probe V2 support, decide the stamped
  guidance'
status: To Do
created_date: 2026-12-19 16:36
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
opencode V2's LSP docs recommend running diagnostic CLI tools directly and
documenting the commands in AGENTS.md or skills so the agent knows what to
run (opencode.ai/docs/lsp, verified 2026-12-19). A separate formatter config
section exists: disabled by default, built-ins include ruff for .py, and
entries run after write/edit/patch when enabled (opencode.ai/docs/formatters,
verified 2026-12-19). The layer's agents.md fragment already instructs direct
pyright and alint check runs (apt-10) but says nothing about formatters; the
base template owns the mise format tasks (ruff). Whether 2.0.32 actually
executes the formatter config is unverified — its LSP runtime parses config
but starts no servers.

Ship:

- A probe result stating whether opencode 2.0.32 executes formatter config
  entries after an edit, with the probe method
- A decision record covering the direct-run guidance (yes/no) and stamping a
  formatter section into opencode.json (yes/no)
- The chosen guidance landed in the layer, referencing base-owned tasks

Constraints:

- Division of labor: the base template owns the format tasks (mise.toml
  [tasks.format], ruff); the layer owns agent guidance and references them,
  never duplicates them
- The no-overlap rule: prek already formats at commit time (ruff-format
  hook); the guidance must state what it adds, not claim to replace it
- Every mise task the guidance references must exist in the merged
  mise.toml of a stamped project
- Ambiguity (V2 formatter runtime) is marked with a safe default and an
  owner, not resolved by assumption

Rejected alternatives, for the record: relying on the formatter config
alone (disabled by default, V2 runtime unverified); relying on prek
commit-time formatting alone (feedback arrives at commit, not in the agent
loop).

Related: APT-10 (Done) set the direct-CLI precedent this task extends to
formatters; APT-27 is the LSP-side sibling (re-validate the stanza when V2
restores the LSP runtime — this task is the formatter-side probe); APT-31
is adjacent workflow tooling (commit-time restage), not guidance. No
existing task covers the formatter probe or the guidance decision — this
is new ground, not a duplicate.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A probe result is recorded stating whether opencode 2.0.32 executes formatter config entries after an edit, with the probe method
- [ ] #2 A decision record covers both the direct-run guidance (yes/no) and stamping a formatter section into opencode.json (yes/no)
- [ ] #3 The chosen guidance is landed: the formatter instruction appears in fragments/tools/opencode/agents.md and/or the formatter section appears in the template opencode.json, and every referenced mise task exists in the merged mise.toml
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
