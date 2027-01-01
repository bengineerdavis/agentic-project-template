---
id: APT-81
title: Restore the backlog-init install call when include_backlog toggles back on
status: Done
created_date: 2027-01-01 18:01
updated_date: 2027-01-01 20:21
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

The layer's include_backlog=false strip is one-way: `_strip_backlog_wiring_doc` removes the backlog-init task and the install chain's call, and nothing restores them when the flag returns. `deep_merge` is base-wins, so the destination's stripped install.run wins over the fragment's complete one — backlog-init re-lands as a defined-but-never-invoked task. Found in the apt-22 lore (branch tip, entry `01a1a026…`), recorded nowhere durable.

Ship:

- `stamp.py` restores the install chain's `mise run backlog-init` call when include_backlog is on and the destination's install task lacks it (appended at chain end, mirroring the strip's removal point), with a warning naming the restoration
- a behavior-named test pins the full off→on round trip through `apply_fragments`: off leaves no trace, on restores call + task table, repeated toggles stay idempotent

Constraints:

- the fix is TOML-level and symmetric with `_strip_backlog_wiring_doc` (the update path rewrites destination docs without comments either way)
- a project's own hand-edited install task must not be silently rewritten: restoration appends only the missing call line, never touches other content

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria

<!-- AC:BEGIN -->

- [x] #1 `stamp.py` restores the install chain's call on the off→on round trip, verified by the behavior-named test (off leaves no trace, on restores call + task table, toggles idempotent)
- [x] #2 Full suite and stamp matrix green under the fix

<!-- AC:END -->

## Implementation Notes

<!-- SECTION:IMPLEMENTATION_NOTES:BEGIN -->

Taken 2027-01-01: worktree apt-81-offon-restore. Red first: the off→on round-trip test failed exactly at the restoration assertion (table re-lands, call absent — the trap reproduced on the unfixed engine).

GREEN 2027-01-01: `_ensure_backlog_call` (TOML-level, symmetric with the strip doc-helper) re-appends the call at chain end when the flag is on and the destination's install task lacks it; `_merge_mise` dumps only on change and warns naming the restoration. Targeted toggle tests 3/3; test_stamp.py 46 passed.

<!-- SECTION:IMPLEMENTATION_NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->

Landed: `_ensure_backlog_call` + `_merge_mise` wiring (dump only on change, warning names the restoration); the off→on round trip is pinned by `test_backlog_opt_in_update_restores_install_call` (red-first at the call assertion). Verification: targeted toggle tests 3/3; test_stamp.py 46 passed; full stamp matrix + update smoke green on the clean tree. Full suite carries one unrelated red — tests/test_wt_owners.py — which is apt-78's in-flight forced-takeover fix (red on this base before this change; the fix sits in the apt-78 worktree, not yet landed).

<!-- SECTION:FINAL_SUMMARY:END -->

## Definition of Done

<!-- DOD:BEGIN -->

<!-- DOD:END -->
