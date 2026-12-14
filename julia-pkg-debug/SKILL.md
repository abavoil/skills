---
name: julia-pkg-debug
description: Resolve Julia Pkg errors that start with "Unsatisfiable requirements detected". Use when add, resolve, up, or instantiate fails with version conflicts or incompatible compat bounds; covers reading the conflict tree, diagnosing root causes, and applying conflict fixes. For proactive dependency and compat health, use julia-deps-audit.
---

# Julia Pkg conflict debugging

Reactive resolver debugging for `Unsatisfiable requirements detected`. Find what the
resolver cannot satisfy, change the smallest thing that restores a valid install, and
verify. Proactive compat and dependency hygiene belongs to `julia-deps-audit`.

## Quick start: read the tree bottom-up

1. Find the package whose line ends in **`— no versions left`** — that is the direct
   conflict, where all constraints intersect to nothing.
2. Trace each branch back to the explicit package requirement or Julia compatibility
   bound that pulls in its restriction.
3. Pick the branch to change and apply the smallest move from the decision flow below.

Each branch is a log of possible versions and restrictions. For anatomy, phrase meanings,
and worked traces, see `references/conflict-tree.md`.

## Decision flow

Try the smallest change that could satisfy the resolver; stop when `Pkg.resolve()`
succeeds. Exact recipes for every move live in `references/resolution-recipes.md`.

| Order | Move | Use when |
|-------|------|----------|
| 1 | Update (`up`, or `up <pkg>`) | Newer compatible releases may exist |
| 2 | Remove (`rm <pkg>`) | A stale or unused direct dependency is in the way |
| 3 | Relax compat | A bound you own is too strict; widen `[compat]` to allow the needed versions |
| 4 | Pin (`pin <pkg>@<ver>`, undo with `free`) | A known-good version unblocks work while upstream moves |
| 5 | Isolate | The default `@v1.x` environment is polluted, or the project needs its own pinned environment |

Prefer widening `[compat]` bounds in packages you control; for dependencies you do not
control, pin or isolate and file an issue upstream. When the branch ends at a Julia compat
bound, upgrade Julia or downgrade the package.

## Verify and finish

Run `Pkg.resolve()`, then instantiate and run the project's tests (or the originally
failing `add`/`up`/`instantiate`).

Completion criterion: `Pkg.resolve()` succeeds in the target environment and the project's
tests (or requested package load) pass; the conflict tree, chosen fix, and any compat or
pin changes are reported.

## Environment hygiene

Most mystery conflicts come from one crowded global environment. Follow the Modern Julia
Workflows guidance:

- Keep the default `@v1.x` environment minimal (for example Revise); give each project
  its own local environment (`julia --project=.` or `Pkg.activate(".")`). See
  [Environments](https://modernjuliaworkflows.org/writing/#environments).
- Activate the right project before `add`/`up`/`resolve`, so the resolver edits the
  intended `Project.toml` and `Manifest.toml`.
- Develop local packages in a dedicated playground environment rather than mixing them
  into `@v1.x`; see
  [Local packages](https://modernjuliaworkflows.org/writing/#local-packages) and
  [Development workflow](https://modernjuliaworkflows.org/writing/#development-workflow).
- Write meaningful `[compat]` bounds for packages you maintain and let dependency
  automation (for example Dependabot's Julia updates) keep them current; see
  [Versions and registration](https://modernjuliaworkflows.org/sharing/#versions-and-registration).

## References

- `references/conflict-tree.md` — conflict-tree anatomy, phrase meanings, worked traces.
- `references/resolution-recipes.md` — Pkg inspection commands, compat/pin/dedicated-env
  recipes, common patterns, tool links.
- Pkg docs: [Interpreting and resolving version conflicts](https://pkgdocs.julialang.org/dev/managing-packages/#conflicts-1),
  [Fixing conflicts via compat](https://pkgdocs.julialang.org/dev/compatibility/#Fixing-conflicts),
  [Working with environments](https://pkgdocs.julialang.org/dev/environments/),
  [API Reference](https://pkgdocs.julialang.org/dev/api/).
