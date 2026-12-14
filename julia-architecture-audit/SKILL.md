---
name: julia-architecture-audit
description: Audit Julia package architecture and refactor opportunities without editing code. Use when reviewing module seams and ownership, duplicated or dead code, oversized files, stale TODOs, ext weakdeps extension opportunities, or interface and dispatch consistency.
---

# Julia architecture audit

Read-only structural audit. Return ranked, evidence-backed refactor proposals; leave code untouched to avoid destabilizing refactors.

## Steps

1. **Map structure and ownership.** Trace `src/` includes, modules/submodules, `ext/`, types, and function ownership. Compare documented architecture with actual dependency direction and include graph; flag cyclic or leaky seams.
2. **Find duplication and dead code.** Look for repeated helpers, constants, or branches; unused internal functions/types; unreachable paths; and obsolete `VERSION` shims relative to `[compat] julia` or stale deprecated methods. Verify references before calling code dead.
3. **Size and coupling hotspots.** Measure largest files and functions (`wc -l`, method counts), god modules, and cross-subsystem coupling. Identify seams that can be split with low risk and high clarity.
4. **Audit stale TODOs.** Search for `TODO`, `FIXME`, `XXX`, `HACK`, and `@deprecate`; flag items tied to removed APIs, old versions, or old issue links, and separate live debt from noise. See `references/scan.md`.
5. **Spot extension opportunities.** Identify hard dependencies used only for optional interop (external types, plotting, AD, IO) that fit `ext/MyPkgDepExt.jl` with `[weakdeps]` and `[extensions]` (requires Julia 1.9+ per `[compat] julia`). Note migration implications for `Requires.jl`, tests, and docs; propose only.
6. **Check interface and dispatch consistency.** Compare naming, keyword, return, and error conventions across the API; check `Base` interface implementations (`show`, `==`, `hash`, `iterate`, `length`, `copy`, broadcasting), abstract type hierarchy/traits, and whether methods extend owner functions rather than pirating.
7. **Rank proposals.** Order by value (correctness, maintainability, performance) versus risk and effort. Each proposal cites files/lines, evidence, concrete seam or change, risk, and whether to defer. Prefer small reversible refactors and explicitly recommend no change where risk outweighs value.

Completion criterion: all six areas are addressed with evidence; the report ranks proposals (including explicit no-change calls); no tracked file was modified.

## References

- Tool docs: [Julia manual — Modules](https://docs.julialang.org/en/v1/manual/modules/), [Pkg.jl — Extensions](https://pkgdocs.julialang.org/v1/creating-packages/#Package-extensions)
- Background: [Modern Julia Workflows — Optimizing: Efficient types](https://modernjuliaworkflows.org/optimizing/#efficient-types), [Sharing: Interoperability](https://modernjuliaworkflows.org/sharing/#interoperability)
- Recipes: `references/scan.md`
