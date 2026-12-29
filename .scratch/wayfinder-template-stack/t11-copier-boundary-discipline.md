# T11 — Copier boundary discipline: the layer's template should stand without the CLI

Type: grilling (HITL) · Blocked by: nothing · Blocks: nothing (constrains T7, T10)
Status: OPEN — frontier · Claimed: nobody

## Why this ticket exists

The maintainer's position (2026-11-09):

> The CLI is adding features the copier project may never want to add, and I
> think might be outside the scope of copier, which is to stamp down a project
> template. We should use the boundaries as defined by the copier project and
> the CLI treats those as an abstraction/black box it can work from. The result
> should be that the copier template can work as is without the CLI, but a lot
> of the additional perks and manipulations wouldn't.

This is a rule about **who extends whom**. Copier owns stamping. The CLI is a
*client* of copier's boundary, not a co-owner of the template. When the CLI is
absent, the template must still stamp a coherent thing — lesser, but not
broken.

Verified before chartering this ticket, so the claim is evidence and not
impression:

1. **The CLI already treats copier as a black box.** `cli.py` and `stamp.py`
   import only `copier`, `copier.run_copy`, `copier.run_update`, and
   `copier.errors.UserMessageError`. `copier.__all__` is `['Phase',
   'Settings', 'VcsRef', 'load_settings', 'run_copy', 'run_recopy',
   'run_update']` — no private module is touched. **The principle is the
   existing practice; it had simply never been written down.**
2. **The CLI does add things copier will not.** `merge.py` (399 lines) and
   `stamp.py` (430 lines) exist because copier renders files but has no *merge*
   primitive. Composing into shared files (`mise.toml`, `prek.toml`,
   `AGENTS.md`, `.gitignore`) is outside a template renderer's scope. This part
   of the CLI is legitimate and stays.
3. **The layer's template does not work without the CLI.** This is the
   violation. A bare `copier copy` of the layer produces
   `.agentic-answers.yml`, `agents.toml`, `.alint.yml`, `docs/`, `scripts/`,
   `.agents/`, `.context/`, `.opencode/`, `.lore.md` — and **no `mise.toml`,
   no `prek.toml`, no `AGENTS.md`, no `backlog/`**. `fragments/` sits outside
   `_subdirectory: template`, so copier never sees it; `template/` carries only
   `agents.toml.jinja`, `docs/`, `.lore.md.jinja`, `scripts/`.

So the layer currently ships **a partial template plus a post-processor**. That
is the specific thing this ticket fixes — not the CLI's existence, which is
legitimate, but the CLI doing work the template should have carried.

## The question

**What must move into `template/` (or be reachable from it) so that a bare
`copier copy` of the layer produces a coherent project, and what remains the
CLI's irreducible job?**

The constraint that forces the answer: copier has **no merge primitive**. So a
self-sufficient template and a composable template pull in opposite directions:

- A **layer-only** stamp can be self-sufficient — `template/` ships a complete
  `mise.toml`.
- A **layer + base** stamp cannot be — both want to own `mise.toml`, and there
  is no merge in copier to reconcile them.

Any answer has to say which of those two the layer's `template/` is for, and
what the divide is between "the template ships it" and "the CLI merges it".

Sub-questions this ticket must settle:

1. **Where do the fragments live?** Today `fragments/` is outside `template/`
   and is applied by `apply_fragments()`. Options sketched, not chosen:
   (a) keep the split, accept that the layer is not standalone; (b) move
   `fragments/` inside `template/` so copier renders something, and have the
   CLI merge rather than invent; (c) `template/` ships complete default files
   and `fragments/` becomes overlay deltas only.
2. **What is the layer-alone artifact?** A complete `mise.toml`, `prek.toml`,
   `AGENTS.md`, `.gitignore`, `backlog/` — or a documented reduced one? If the
   former, the CLI's merge becomes "overwrite the default with the composed
   version", which is strictly simpler than today's "create from fragments".
3. **Is the reduced standalone artifact honest?** If bare `copier copy` yields
   a project with a `mise.toml` but no backlog wiring, or vice versa, say so in
   a comment at the top of the rendered file rather than letting the user
   discover it. Wrong-and-silent is the failure mode this ticket exists to
   prevent.
4. **Does anything need `_tasks`?** Verified 2026-11-09: `_tasks` run on
   `copier copy` but **not** on `copier update` (a task does fire during update,
   but `_copier_operation` still renders `copy`, so a copy/update guard cannot
   be written on it). They also require `--trust` or they silently do not run.
   So `_tasks` are **not** a fix for the update path — see the relationship to
   T7 below.

## Relationship to T7 (not a dependency, a constraint)

T7 (meta↔base composition contract) owns **variable flow** between the meta and
a base, and T7's blockers (T3 resolved, T8 in progress) are unrelated to this
ticket. This ticket **does not block T8** and is not blocked by it.

The one place they meet: a bare `copier update` of a layer-stamped project
fails outright, because copier looks for `.copier-answers.yml` while the layer
writes `.agentic-answers.yml` (`copier/_main.py:1231` hardcodes the default when
building the Subproject; only the render path at line 692 consults
`_answers_file`). The invocation proceeds only when told
`-a .agentic-answers.yml`, which is what `cli.py:133-139` already passes.

That asymmetry is a **copier limitation, not a layer design choice** — it
affects *any* template using a custom `_answers_file`, so it is upstream
territory, and the two-answers-files design (spec: base's
`.copier-answers.yml` + layer's `.agentic-answers.yml`, so each layer is
independently updatable) is what makes it visible here. The honest options for
the update path are: pass the flag every time (works today), rename to
`.copier-answers.yml` (collides with the base's file — rejected), or patch
upstream. **This ticket records the finding; it does not undertake the fix.**
If F3 (below) proves the update path must work CLI-free, it graduates into its
own ticket.

## What this ticket explicitly is not

- Not a rewrite of `merge.py`. The merge logic is legitimate black-box work.
- Not a demand that the CLI disappear. The maintainer's own words: "a lot of
  the additional perks and manipulations wouldn't" work without it. Perks are
  allowed; *incoherence* is not.
- Not T10's problem. T10 asks what an agnostic **base** contains. This asks
  what the layer's **own template** must carry. They share a principle — a
  stamped thing should stand on its own — and neither blocks the other.

## Facts this ticket established (verified 2026-11-09)

| Claim | Where verified |
|---|---|
| CLI imports only copier's public API | `cli.py:13,16,37,133`, `stamp.py:20,62,64,79` |
| `copier.__all__` contains `run_copy`, `run_update` | `python -c "import copier; copier.__all__"` |
| Bare layer `copier copy` omits `mise.toml`, `prek.toml`, `AGENTS.md`, `backlog/` | test stamp in a scratch dir, `ls -a` |
| `fragments/` is outside `_subdirectory: template` | `copier.yml` `_subdirectory: template`; `ls template/` |
| `template/` carries no `mise.toml` | `ls template/` → `agents.toml.jinja`, `docs`, `.lore.md.jinja`, `scripts` |
| `_tasks` run on copy, not update | toy-template test: copy log 1 line, update log 2 lines but `_copier_operation` renders `copy` both times |
| `_tasks` require `--trust` | copier prints "Template uses potentially unsafe feature: tasks" and skips them |
| Bare `copier update` fails on a custom `_answers_file` | "Cannot update because cannot obtain old template references from `.copier-answers.yml`" |

## Answer

_Open._
