---
name: julia-maintenance
description: Sweep a Julia package with all maintenance audits without editing it. Use when asked for a full maintenance sweep, to audit the whole Julia project, or to run maintenance checks across API, dependencies, tests, docs, inference, compile latency, benchmarks, release readiness, and architecture.
---

# Julia maintenance sweep

Read-only umbrella sweep: run the focused audits below against the same package, then aggregate one prioritized report. Each focused skill owns its detailed rules, evidence, and completion criterion; invoke it and reuse its output. Leave all changes to the user.

## Sweep order

Run the skills in this order, skipping one only when its prerequisite is absent and stating why:

1. `julia-deps-audit` — dependency, compat, subproject, and ecosystem health.
2. `julia-api-audit` — public API and namespace hygiene with Aqua and ExplicitImports.
3. `julia-test-audit` — test layout, dependencies, coverage gaps, edge cases, slow/flaky tests.
4. `julia-docs-audit` — Documenter build, doctests, checkdocs, links, docs-vs-code drift, changelog/deprecations.
5. `julia-inference-audit` — type stability and allocation findings with JET, AllocCheck, DispatchDoctor guidance.
6. `julia-compile-audit` — fresh-process load time, TTFX, invalidations, PrecompileTools workload coverage.
7. `julia-benchmark-audit` — cross-revision benchmark regressions with AirspeedVelocity.
8. `julia-release-check` — pre-release gate for versioning, changelog, CI, docs, and registration readiness.
9. `julia-architecture-audit` — module seams, duplicate/dead code, extension opportunities, ranked refactor proposals.

Keep each focused audit self-contained; it may read at most its own reference file. Invoke directly or delegate each audit, collecting its report as the evidence source.

## Aggregate report

Deliver one report (in the reply, or at a path the user names):

- **Verdict** — overall project health and top risks.
- **Findings** — merged and deduplicated, ranked Blocker / High / Medium / Low. Each entry gives source skill, severity, problem, evidence (file:line or command output), and recommended action (not applied).
- **Not run** — every skipped skill or check with its concrete reason (missing `docs/`, no `benchmark/benchmarks.jl`/`SUITE`, no tags, tool unavailable, timeout, etc.).
- **Next steps** — ordered user actions. Mention `julia-performance` only as an optional follow-up optimization skill, not as part of this sweep.

Completion criterion: all nine focused skills are completed or explicitly listed as skipped with a reason; every finding has severity, source skill, and file-or-command evidence; the prioritized report is delivered; no tracked file was modified.

## References

- Background: [Modern Julia Workflows](https://modernjuliaworkflows.org/)
