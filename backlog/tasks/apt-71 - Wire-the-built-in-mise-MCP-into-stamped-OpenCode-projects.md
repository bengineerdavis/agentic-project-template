---
id: APT-71
title: Wire the built-in mise MCP into stamped OpenCode projects
status: To Do
created_date: 2026-12-03 01:26
assignee:
- opencode-mise-mcp
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
mise includes an MCP server that can expose a project's tools and tasks to agents, but stamped OpenCode projects do not declare it. The existing dotagents projection writes an older OpenCode MCP shape, so the native V2 server must not be overwritten during agent installation.

Ship:

- An optional, project-local `mise mcp` server in the stamped OpenCode V2 configuration, enabled by default and running with `MISE_SAFE=1` for inspection only.
- A native V2 `mcp.servers` projection guard that preserves existing project configuration and prevents dotagents from adding a legacy sibling server of the same name.
- Documentation for trust, safe-mode inspection, and the separate approval required to run tasks or install tools.
- Tests proving the stamped server and safe defaults, update idempotence, and protection against the legacy projection.

Constraints:

- Use the installed mise binary; do not add a separate MCP package or a second installation channel.
- Use a project-relative working directory, never a stamped absolute project path.
- Safe mode is the default: agents may inspect tools, tasks, and config, but `run_task` fails and project environment values are not returned. Removing it is an explicit later opt-in.
- Keep OpenCode permissions for task execution and installation on `ask`; never allow unattended installation or teardown.
- Do not modify the live OpenCode configuration or the user's deployed files.
- Keep this change independent of the base template's task-runner work and of the existing dirty local files.

Decision record: Agreed with the maintainer 2026-12-02: the agentic layer owns the built-in mise MCP wiring; the base template owns selectable project commands.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A default stamp declares a project-local mise MCP server using OpenCode V2 `mcp.servers`, a relative working directory, and `MISE_SAFE=1`.
- [ ] #2 Agent installation and template updates preserve project-owned OpenCode JSON and never create a legacy same-named sibling of the native mise server.
- [ ] #3 The template documents safe inspection and the separate trust and approval required for task execution or tool installation.
- [ ] #4 Focused tests fail before the implementation and then prove the server shape, safe defaults, idempotent updates, and legacy-projection protection.
- [ ] #5 The full unit suite and stamp matrix pass on the implementation branch.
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
