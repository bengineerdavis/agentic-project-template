---
id: APT-61
title: Refactor dotfiles' roborev and hook tests into a template contribution
status: To Do
created_date: 2026-12-17 16:57
labels:
- testing
- hooks
- tooling
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Why: bengineerdavis/dotfiles has tests/hooks/ — test_roborev_hooks.py for the prek roborev pre-commit/pre-push gates added in PR #229, plus test_ansible_lint_entry.py, test_bats_hook_payload_root.py and test_docs_link_checker.py covering hook entries. Stamped projects receive those hooks but not their tests; after PR #229 lands, sort which of these hook tests belong to the template layer and contribute them.

Ship:

- Inventory bengineerdavis/dotfiles tests/hooks/: decide per test whether it is template-layer (roborev hook gates, hook payload scripts) or dotfiles-specific.
- Refactor the template-shareable roborev hook tests and other hook tests into agentic-project-template's template/ or test suite so stamped projects inherit the hook verification.
- Record which tests stay dotfiles-owned and which duplicate entries dotfiles drops after the template ships.

Constraints:

- Wait for dotfiles PR #229 (roborev commit/pre-push hooks) to land before copying its hook tests.
- Test ownership follows the hook definition owner; do not move dotfiles-only tests into the template.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Inventory records template vs dotfiles ownership per tests/hooks/ test.
- [ ] #2 Template-shareable hook tests live in agentic-project-template and pass its test/stamp matrix.
- [ ] #3 Dotfiles drops duplicated tests once the template ships them.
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
