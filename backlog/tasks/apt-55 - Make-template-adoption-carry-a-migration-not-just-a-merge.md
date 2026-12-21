---
id: APT-55
title: Make template adoption carry a migration, not just a merge
status: To Do
created_date: 2026-11-19 18:57
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->

Stamping a template onto an existing project is a **merge**, but some changes
are not merges at all — they are migrations. The distinction surfaced on
2026-11-19 while moving `copier-mise-sandbox` from a root `opencode.json` to
`.opencode/opencode.json`: the template can ship the new file, but an existing
project keeps its old root file, so the stamped project ends up with **both**.
A merge cannot express "delete the old one"; only a migration can.

**Copier already has the mechanism, and no template here uses it.** Verified
against the docs (`copier.readthedocs.io/en/stable/configuring/#migrations`)
and by grepping every `copier.yml` in `personal/templates/`:

- `_migrations` accepts a list of commands, each with an optional `version`
  (PEP 440) and `when` condition.
- **A migration runs only when `new version >= declared version > old
  version`** — so it fires exactly once per project, on the update that crosses
  the boundary, not on a fresh copy and not on every later update.
- Stage variables are available as Jinja and as env vars: `$STAGE`
  (`before`/`after`), `$VERSION_FROM`, `$VERSION_TO`, `$VERSION_CURRENT`, plus
  PEP 440-normalised forms.
- Migrations are **not** skipped by `--skip-tasks`; they are the update path,
  not a task.
- `agentic-project-template/copier.yml` declares only `_subdirectory` and
  `_answers_file`. **Zero `_migrations` across all templates checked.**

**Why this matters beyond one file move.** A stamped project can only be
brought forward by `copier update` if the template describes the transition.
Anything that is a *removal, a rename, or a shape change* — exactly the class
that Copier's three-way merge handles worst, because the file no longer exists
on one side — needs a migration entry. Without one, the update silently
succeeds and leaves the project in a state the template never intended.

**Some of this work is only practical with an agent.** Enumerating every
stamped project's current shape, deciding which transitions need a migration
versus a merge, and writing the migration command for each is per-project
archaeology. It is a good fit for an agent driving the repository, and a poor
fit for a human editing YAML by hand. The task should assume an agent executes
the inventory; the decisions stay with the author.

Ship:

- **A migration convention for this repo**, stated once: which classes of
  template change require a `_migrations` entry (removal, rename, path move,
  format change) and which are pure merges (additive key, new file with no
  predecessor). The boundary is the deliverable, not a list of migrations.
- **`_migrations` declared in `agentic-project-template/copier.yml`** with at
  least the `opencode.json` → `.opencode/opencode.json` transition as the
  worked example, version-pinned so it fires once.
- **The same for `copier-mise-sandbox`'s template**, since it shipped the same
  path move and an already-set-up project has the same problem.
- **A stamped-project inventory**: which projects carry which template version,
  recorded as data an agent can refresh — the input that decides which
  migrations are still owed.
- **A verification step per migration**, so a migration that silently no-ops is
  detectable: after `copier update`, assert the new path exists *and* the old
  one is gone.

Constraints:

- **A migration is not a merge.** Do not express a removal as a template
  deletion; Copier excludes locally-deleted paths from updates, so a deleted
  template file is indistinguishable from a local deletion and will not
  propagate.
- **Never hand-edit `.copier-answers.yml`.** Copier documents it as unsupported
  and it breaks the smart-diff algorithm; a migration must not require it.
- Migrations must be **idempotent in effect**: they run once by version gate,
  but a re-run (e.g. after a partial failure) must not destroy state.
- Do not invent a parallel migration runner. Copier owns this; the task wires
  what exists.
- Destructive migrations need an explicit author decision per case, not a
  blanket policy.
- Record honestly which projects were actually migrated and which were assumed:
  the inventory is measured, the expectation is not.

Scoped loose deliberately. The author's framing: template adoption needs
migration addressed as part of adoption, and some of this is only practical
with an agent.

Decision 2026-11-19: a template change that removes, renames, or moves a path
is a migration, not a merge. Adoption must carry the migration or the stamped
project silently diverges.

<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->

- [ ] #1 A migration convention is stated once: which template changes need a _migrations entry (removal, rename, path move, format change) and which are pure merges
- [ ] #2 agentic-project-template/copier.yml declares _migrations, with the opencode.json to .opencode/opencode.json transition as a version-pinned worked example
- [ ] #3 copier-mise-sandbox's template declares the same transition, since an already-set-up project has the same duplicate-file problem
- [ ] #4 A stamped-project inventory exists as refreshable data: which project carries which template version, so owed migrations are knowable
- [ ] #5 Each migration has a verification step that fails when it no-ops: after copier update, assert the new path exists and the old one is gone
- [ ] #6 No removal is expressed as a template deletion; the record states that Copier excludes locally-deleted paths from updates
- [ ] #7 No migration requires hand-editing .copier-answers.yml
- [ ] #8 Migrations are idempotent in effect: a re-run after partial failure destroys no state
- [ ] #9 No parallel migration runner is built; the task wires Copier's _migrations
- [ ] #10 Destructive migrations each carry an explicit author decision rather than a blanket policy
- [ ] #11 The record distinguishes projects actually migrated from projects assumed migrated
- [ ] #12 backlog-py board shows APT-55 with the full description and every criterion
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
