---
id: APT-70
title: 'Fix roborev-start: roborev start and serve no longer exist'
status: To Do
created_date: 2026-12-21 20:45
labels:
- bug
- roborev
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
fragments/tools/roborev/mise.toml defines roborev-start as 'roborev start 2>/dev/null || roborev serve 2>/dev/null || true'. Measured 2026-12-21 on roborev v0.79.0: both subcommands fail with 'unknown command', so the task exits 0 without starting anything. The current command is roborev daemon start.

Ship:

- roborev-start runs roborev daemon start and surfaces its failure
- the stamp-matrix test asserts the stamped task text

Constraints:

- Shared files change only through the CLI merge path (fragments/), never in template/
- If merge.py keeps a list of previous layer-authored task bodies, add the old body so existing stamps update cleanly
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 roborev-start runs roborev daemon start and a failure exits non-zero
- [ ] #2 Stamp-matrix test asserts the new roborev-start text and is seen to fail against the old text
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
