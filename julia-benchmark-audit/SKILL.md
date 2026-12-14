---
name: julia-benchmark-audit
description: Audit Julia package benchmark regressions without editing source. Use when comparing performance across revisions with AirspeedVelocity benchpkg, checking benchmark benchmarks.jl and const SUITE, or validating benchmark noise and constant-elision caveats.
---

# Julia benchmark audit

Read-only regression audit using AirspeedVelocity and BenchmarkTools. Report measured regressions and improvements with caveats; write benchmark outputs to scratch paths and leave source edits to the user unless explicitly requested.

## Steps

1. **Verify the benchmark suite prerequisite.** Check that `benchmark/benchmarks.jl` exists and defines `const SUITE = BenchmarkGroup()` populated with `@benchmarkable` entries. If it is missing, report that prerequisite as the blocker instead of inventing numbers.
2. **Inspect suite quality.** Confirm inputs are interpolated with `$` to avoid globals and type instability, results are used so the compiler cannot elide work, setup is inside `setup=`, and main entry points are covered. See `references/benchpkg.md` for an example shape.
3. **Freeze the script revision.** AirspeedVelocity reads `benchmark/benchmarks.jl` at `--bench-on=<rev>`. Compare base and candidate revisions with the same script revision unless the audit intentionally targets a script change.
4. **Compare revisions.** Install the CLI if needed, then from the repo root run `benchpkg --rev=<base>,<head> --bench-on=<base> --output-dir=<scratch> [--filter=...] [--tune]` (or pass the package name). Render results with `benchpkgtable --input-dir=<scratch> --rev=<base>,<head> --ratio --mode=time,memory`. For load-time changes, set `--nsamples-load-time`; check any existing benchmark CI workflow too.
5. **Check noise and elision.** Pin Julia version, CPU, and flags; use fresh processes and repeated samples. Treat small ratios (roughly under 5–10%) or overlapping noise as inconclusive. Flag GC, precompile cache, CPU contention, constant folding/elision, benchmark script drift, and too few samples. `--tune` tunes parameterized benchmarks before measuring.
6. **Report.** A table of regressions and improvements: benchmark path, revisions compared, time ratio, memory ratio, noise/confidence, evidence commands and output path; plus not-run items and caveats. Keep JSON/results outside tracked paths.

Completion criterion: either a revision comparison table exists with explicit revisions, commands, and caveat assessment, or the report states exactly why benchmarking could not run; no tracked file was modified.

## References

- Tool docs: [AirspeedVelocity.jl](https://github.com/MilesCranmer/AirspeedVelocity.jl), [BenchmarkTools.jl](https://github.com/JuliaCI/BenchmarkTools.jl)
- Background: [Modern Julia Workflows — Optimizing: Measurements](https://modernjuliaworkflows.org/optimizing/#measurements), [Optimizing: Benchmark suites](https://modernjuliaworkflows.org/optimizing/#benchmark-suites)
- Recipes: `references/benchpkg.md`
