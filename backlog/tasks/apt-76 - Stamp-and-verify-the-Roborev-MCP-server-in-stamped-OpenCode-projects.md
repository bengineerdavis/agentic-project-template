---
id: APT-76
title: Stamp and verify the Roborev MCP server in stamped OpenCode projects
status: To Do
created_date: 2026-12-27 00:54
labels:
- roborev
- mcp
priority: medium
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Why: OpenCode has no Roborev Agent Hook profile (`roborev agent hook dump/install --agent opencode` returns `unsupported agent hook profile "opencode"`), so the Roborev MCP server (`roborev mcp serve`) is the only agent-facing surface for querying review data and commenting on or closing findings; review creation/cancellation remain CLI and git-hook operations. The template stamps roborev mise wiring and a review-findings skill, but declares only backlog-py MCP (and APT-71 covers mise MCP); no task stamps or verifies the Roborev MCP server in stamped OpenCode projects, and `roborev doctor` also warns when project review guidelines are missing.

Ship:

- Declare the native OpenCode V2 `mcp.servers.roborev` entry (local command `roborev mcp serve`) in stamped projects, gated by the `include_roborev` answer from APT-69.1 (default true), and strip the server and its guidance when false.
- Ensure the declaration and MCP projection paths preserve the V2 `mcp.servers` shape and never create legacy `mcp.<name>` siblings (coordinate the guards in APT-56 and APT-71).
- Extend the stamped review-findings skill and docs with the MCP query/comment/close workflow, the CLI fallback for creation/cancellation, and the fact that OpenCode has no Agent Hook reminders; keep git hooks as the review enforcement path.
- Add a fresh-stamp behavioral verification in a disposable stamp root (no live home edits) proving the stamped OpenCode config declares the server, survives update/idempotence, is removed with `include_roborev: false`, and that the MCP server initializes/lists tools when roborev is available (or records the explicitly checked gap).

Constraints:

- Coordinate with APT-69/69.1/69.2/69.3/69.4, APT-26, APT-38, APT-56, APT-70, APT-71, APT-73; do not duplicate their decisions or redefine the `include_roborev` contract.
- No live `~/.config/opencode` edits, no hardcoded absolute paths, and no claim that MCP can create/cancel reviews or enforce review completion.
- Shared files change through the CLI merge/fragment path; keep the stamped wiring agent-generic and preserve existing project-owned MCP entries.

Decision record: Agreed with the maintainer 2026-12-26 to stamp and verify the Roborev MCP server as the OpenCode agent integration surface; MCP remains query/comment/close, with git hooks and CLI owning review creation and enforcement.

Related: APT-26, APT-38, APT-56, APT-69, APT-69.1, APT-69.2, APT-69.3, APT-69.4, APT-70, APT-71, APT-73; dotfiles DOT-374 (MCP list-repos prefix bug), DOT-505 (push gate waits), DOT-506 (local REVIEW.md/MCP guidance).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A default fresh stamp (include_roborev true) declares native OpenCode V2 mcp.servers.roborev with roborev mcp serve; include_roborev false omits it and its guidance
- [ ] #2 Stamped config survives update/idempotence, preserves existing project mcp.servers entries, and creates no legacy mcp.<name> sibling
- [ ] #3 Fresh-stamp behavioral probe proves the stamped MCP server initializes/lists tools when roborev is available, or records the explicitly checked gap; no live home edits
- [ ] #4 review-findings skill and docs name the MCP query/comment/close workflow, CLI fallback, and OpenCode's lack of Agent Hook reminders; service/skill docs cross-reference the related tasks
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
