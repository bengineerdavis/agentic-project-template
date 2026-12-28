---
id: draft-2
title: Delegate layer fragment merges to copier-cat merger registry
status: Draft
created_date: 2026-11-14 03:42
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
apply_fragments in src/agentic_project_template/stamp.py resolves base-plus-layer overlap for mise.toml, prek.toml, .gitignore and AGENTS.md. It works: the research stamp on 2026-11-12 kept the base python and uv pins beside the layer roborev and dotagents pins. But it is a second merge engine, and copier-cat already ships a pluggable merger registry for TOML, YAML and marked sections.

Two engines for one job means the layer gains no benefit when the cc mergers improve, and a resolution in one is invisible to the other. It also leaves the CLI thicker than the spec intends: deterministic merges are the one thing the CLI owns, so that ownership should be delegation rather than reimplementation.

Ship:

- apply_fragments delegates shared-file resolution to the copier-cat registry instead of the merge.py merge functions.
- The mise backend-move rule (bare-registry pin removed with a warning) is preserved as a merger concern, not dropped in the move.
- The stamp matrix keeps passing, including the hand-tuned mise.toml scenario.
- A cross-layer resolution report becomes available to stamped projects, consumed from cc rather than generated here.

Constraints:

- Blocked by copier-cat CC-6 and CC-7; do not start before the registry can compose and report.
- No behaviour change for stamped projects beyond the added report. A project that stamped correctly before must stamp identically after.
- new and layer keep their current contracts; this changes what they call, not what they promise.
- If delegation proves worse than the local merges, record that and stop rather than forcing the move.

Recorded as a draft because this repo holds another session uncommitted task files; a draft takes no APT id and cannot collide.

Postmortem findings from the same session, smaller and independent of the above:

- layer --non-interactive on an empty directory silently stamps layer-only. An empty destination is the signature of a new project; the guard should say so and point at new or plain copier.
- new --base crashes with a raw copier traceback when the base template requires answers the layer does not collect. author_name and author_email had no defaults and had to be read out of the base copier.yml.
- new refuses a directory containing .git, so the natural git-init-then-stamp order fails. Worth testing whether copier-cat adopt is the documented answer for existing repos rather than extending new.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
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
