---
name: julia-compile-audit
description: Audit Julia package compile latency (TTFX, load time, method invalidations) without editing code. Use when measuring using time, time-to-first-execution, PrecompileTools workload coverage, SnoopCompile invalidations, or --trace-compile output.
---

# Julia compile audit

Read-only audit of compile latency. Measure in fresh processes, rank hotspots, and report; leave source and precompile edits to the user unless explicitly requested.

## Steps

1. **Take a fresh-process baseline.** Warm REPL numbers are meaningless. In fresh `julia --startup-file=no` processes, measure load time (`using MyPkg`) in at least 3 runs and TTFX for representative workloads in separate processes (first call vs second call). Record Julia version, commit, CPU/OS, flags, median, and spread. Use a reusable scratch project environment; see `references/measure.md`.
2. **Break down load and compilation.** Capture `--trace-compile=<scratch>` during package load and during the workload; compare which calls precompile vs compile at runtime. Use `Base.@time_imports using MyPkg` (or `using InteractiveUtils; @time_imports using MyPkg`) to rank slow dependencies. Keep load time, precompile time, and TTFX distinct.
3. **Find invalidations.** In a fresh process run `using SnoopCompileCore; invs = @snoop_invalidations using MyPkg` (or `@snoopr`), then `using SnoopCompile; trees = invalidation_trees(invs)`. Rank trees by affected count (`SnoopCompile.countchildren`) and report inserting methods in this package with file:line, victims, and load-order context. Note edge-validation vs method-insertion sources and avoid claiming user impact when no victim sits on a package path.
4. **Assess PrecompileTools workload coverage.** Inspect `src/` for `@setup_workload` and `@compile_workload`. Compare the workload with exported entry points, README examples, and tests. Report runtime compilation from `--trace-compile` that the workload misses and suggest candidate additions as snippets only.
5. **Report ranked hotspots.** Include environment and commands, sampled numbers, top invalidation causes with locations, runtime-compilation clusters, missing workload coverage, and limitations (cache state, `--pkgimages`, compiler changes, noise).

Completion criterion: fresh-process load and TTFX numbers exist with commands and environment; invalidations are ranked with locations; trace-compile and PrecompileTools coverage gaps are assessed; ranked hotspots are reported; no tracked file was modified.

## References

- Tool docs: [SnoopCompile.jl](https://juliadebug.github.io/SnoopCompile.jl/stable/), [PrecompileTools.jl](https://julialang.github.io/PrecompileTools.jl/stable/)
- Background: [Modern Julia Workflows — Optimizing: Compilation](https://modernjuliaworkflows.org/optimizing/#compilation), [Optimizing: Measurements](https://modernjuliaworkflows.org/optimizing/#measurements)
- Recipes: `references/measure.md`
