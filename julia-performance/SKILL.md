---
name: julia-performance
description: "Optimize Julia code for speed and allocations with Kaimon MCP: establish a passing baseline, measure warm runtime and allocations, fix type instability, memory layout, or algorithmic hotspots, remeasure, and verify. Use only when explicitly asked to benchmark, profile, speed up, or fix allocations, type instability, or TTFX latency in Julia code."
---

# Julia performance optimization

Optimize Julia code in a measured Kaimon loop: keep correctness green, measure warm
execution, apply the smallest fix for the bottleneck, and remeasure in the same session.
For Kaimon session lifecycle, waiting, recovery, and tool mechanics, use the `kaimon`
skill.

Background: [Modern Julia Workflows — Optimizing](https://modernjuliaworkflows.org/optimizing/):
[Principles](https://modernjuliaworkflows.org/optimizing/#principles),
[Measurements](https://modernjuliaworkflows.org/optimizing/#measurements),
[Profiling](https://modernjuliaworkflows.org/optimizing/#profiling),
[Type stability](https://modernjuliaworkflows.org/optimizing/#type-stability),
[Memory management](https://modernjuliaworkflows.org/optimizing/#memory-management),
[Efficient types](https://modernjuliaworkflows.org/optimizing/#efficient-types).
Official [performance tips](https://docs.julialang.org/en/v1/manual/performance-tips/).

## Guardrails

- **Correct first.** Run `run_tests` before optimizing and re-run it after every step;
  outputs must match or be documented as numerically equivalent.
- **Measure warm, inside a function.** Never benchmark top-level globals; discard the
  compilation run. Use `@btime f($arg)` when BenchmarkTools is available, otherwise
  `@time`/`@allocated` inside a function. Treat unexpected heap allocations as a red flag.
- **Respect the environment.** Do not call `pkg_add` for BenchmarkTools, JET,
  StaticArrays, or PrecompileTools without user approval; inspect what is installed and
  fall back to stdlib tools (`@time`, `@allocated`, `Profile`, `InteractiveUtils`).
- **Restart after structural changes.** A changed `struct` layout or `const` binding needs
  a session restart via `manage_repl` (follow the `kaimon` skill's safety check for
  user-attached sessions).
- **Cold latency only in a fresh process.** Measure TTFX, load time, and
  `--trace-compile` in a fresh `julia --project=.` subprocess, never the warm REPL.
- **Restore global settings.** Put temporary `BLAS.set_num_threads` and
  `set_zero_subnormals` changes in `try ... finally` blocks.
- **Unsafe annotations last.** Use `@inbounds`, `@fastmath`, `@simd`, or inlining hints
  only after profiling proves the loop hot and bounds/floating-point invariants are
  verified.
- **Plain-text diagnostics.** Skip GUI tools such as ProfileView; read inferred types
  explicitly (`::Any`, `::Union{...}`, `isconcretetype`) because ANSI colors may be
  stripped.

## Optimization loop

1. **Establish baseline.** Confirm tests pass and record warm runtime plus allocations
   for a representative concrete input. Done when baseline numbers and test status are
   recorded.
2. **Locate the hotspot.** Use `profile_code` if enabled in `.kaimon/tools.json`,
   otherwise run `Profile.clear(); @profile ...; Profile.print(; format=:flat, sortedby=:count)`
   via `ex`. Inspect inference with `code_typed` (if enabled) or `@code_warntype` via
   `ex`, and `JET.@report_opt` if JET is installed. For line-level allocations, run a
   fresh `julia --project=. --track-allocation=user` subprocess (warm up once,
   `Profile.clear_malloc_data()`, run the workload, inspect `*.mem` files). Done when one
   concrete hotspot and its numbers are identified.
   - **Need deeper diagnostics?** Invoke the dedicated audit skill:
     `julia-inference-audit` for JET/AllocCheck/DispatchDoctor coverage,
     `julia-compile-audit` for TTFX, invalidations, `--trace-compile`, and PrecompileTools
     workloads, `julia-benchmark-audit` for cross-revision AirspeedVelocity comparisons.
3. **Apply the smallest fix.** Pick the reference matching the hotspot:
   - Inference and type-stability issues (`Any`/`Union` returns, untyped globals,
     abstract containers or struct fields, closure boxing, specialization):
     `references/type-stability.md`.
   - Allocation and layout issues (preallocation, views, StaticArrays, broadcast fusion or
     hoisting, column-major access, BLAS/threads): `references/memory-layout.md`.
   - Algorithmic and micro issues (parsing, dense structures, reductions, string I/O,
     subnormals, verified annotations): `references/algorithms-micro.md`.

   Done when exactly one documented change is applied with its rationale.
4. **Remeasure in the same session.** Warm up the new code, then measure the same input
   and record runtime plus allocations. If a `struct` or `const` changed, restart first
   per `kaimon`, re-run tests, and remeasure after warmup. Done when before/after values
   come from the same session under the same input.
5. **Verify and iterate.** Re-run `run_tests` (and `stress_test` if concurrency or load
   behavior changed). Fix any regression or new allocation before moving on; otherwise
   take the next hotspot or stop.
6. **Report.** Give before/after warm runtime and allocation counts, changed files and
   rationale, type-stability evidence for hot kernels, and any caveats.

Completion criterion: `run_tests` passes with identical or documented-equivalent outputs;
before/after warm runtime and allocation counts were measured on the same input in the
same session; hot kernels are type-stable or any remaining instability is documented;
changed `struct`/`const` definitions were verified after a clean session restart; the
report includes numbers and fixes; and the persistent session has no added dependencies,
leftover globals, modified BLAS/subnormal settings, or unjustified unsafe annotations.

## References

- `references/type-stability.md` — concrete containers and structs, function barriers,
  closure boxing, `Val`/specialization, type-stable locals.
- `references/memory-layout.md` — preallocation, views, StaticArrays, broadcast
  fusion/hoisting, column-major order, BLAS and threads.
- `references/algorithms-micro.md` — parsing, dense structures, algorithmic reductions,
  micro-optimizations, verified annotations, string I/O, subnormals.
- Related skills: `kaimon` for session mechanics; `julia-inference-audit`,
  `julia-compile-audit`, `julia-benchmark-audit` for deeper diagnostics.
