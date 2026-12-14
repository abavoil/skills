---
name: julia-inference-audit
description: Audit Julia package type stability and allocations without editing code. Use when running JET report_package or @report_opt, AllocCheck @check_allocs or check_allocs, reviewing DispatchDoctor @stable coverage, or investigating concrete type instabilities and unexpected allocations.
---

# Julia inference audit

Read-only audit of type stability and allocation behavior. Report concrete instabilities and allocation sites with evidence; leave dependency and annotation changes to the user unless explicitly requested.

## Steps

1. **Choose representative paths.** Derive entry points and argument types from docs, tests, benchmarks, or the reported problem. Record the signatures under audit.
2. **Run JET.** In an isolated environment run `report_package(MyPkg)` (optionally `target_modules=(MyPkg,)` to focus) and `@report_opt` on representative calls; see `references/static-analysis.md`. JET cannot see through unresolved dynamic dispatch, so fix or flag upstream instabilities first. Separate real instabilities from intentional small unions and verify suspicious reports. Use `@report_call` when checking potential runtime errors on representative calls.
3. **Run AllocCheck on allocation-sensitive entry points.** Use `check_allocs(f, (ArgTypes...))` for a list of allocation sites/dynamic dispatches, or `@check_allocs` to wrap a function and check every call at runtime. Remember limitations: `ignore_throw=true` ignores exception-path allocations, `@check_allocs` adds a dynamic-dispatch entry cost, and static results can be invalidated by later code loading.
4. **Review DispatchDoctor guidance.** If the package uses `@stable`, check coverage, `@unstable` exceptions, and `default_mode` preferences. If recommending adoption, propose targeted `@stable` or `default_mode="disable"` enabled in tests via Preferences; note precompile cost, `default_codegen_level="min"` trade-offs, and unsupported forms. Do not add the dependency.
5. **Cross-check dynamic allocations.** For confirmed hot paths, warm up and measure with `@allocated` or `@time` on representative inputs; label dynamic observations separately from static analysis.
6. **Report.** Give pass/fail/skip status per tool, then findings ranked by impact. Each finding names the function/signature, file:line, tool evidence, expected impact, and suggested fix direction (type parameter, concrete container, function barrier, closure avoidance, etc.).

Completion criterion: JET, AllocCheck, and DispatchDoctor review each have status or a skip reason; every reported instability or allocation has a function/signature, location, and evidence; no tracked file was modified.

## References

- Tool docs: [JET.jl](https://aviatesk.github.io/JET.jl/stable/), [AllocCheck.jl](https://julialang.github.io/AllocCheck.jl/dev/), [DispatchDoctor.jl](https://github.com/MilesCranmer/DispatchDoctor.jl)
- Background: [Modern Julia Workflows — Optimizing: Type stability](https://modernjuliaworkflows.org/optimizing/#type-stability), [Optimizing: Memory management](https://modernjuliaworkflows.org/optimizing/#memory-management)
- Recipes: `references/static-analysis.md`
