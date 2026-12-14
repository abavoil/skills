---
name: julia-test-audit
description: Audit a Julia package's test-suite health without editing tests. Use when reviewing test layout and dependencies, skipped or broken tests, coverage gaps on meaningful paths, edge-case and genericity coverage, or slow and flaky tests.
---

# Julia test audit

Read-only audit of test-suite health. Report gaps and risks with evidence; leave test and source edits to the user unless explicitly requested.

## Steps

1. **Review layout and dependencies.** Inspect `test/runtests.jl`, included files, `test/Project.toml`, and root `[extras]`/`[targets]`. Confirm test dependencies are declared and compatible, and that the suite runs from a clean environment. See `references/testing.md`.
2. **Run the suite.** Execute `julia --project=. -e 'using Pkg; Pkg.test()'` with a generous timeout and capture pass/fail/error counts, warnings, and runtime. Note any test artifacts or dirtying side effects; work in a scratch copy if tests write to the tree.
3. **Inventory skipped and broken tests.** Find `@test_skip`, `@test_broken`, conditional skips (`VERSION`, `Sys.iswindows()`), and tests that log-only or ignore errors. Record each reason, linked issue if any, and whether it is stale.
4. **Find coverage gaps on meaningful paths.** If coverage is available, run it in a scratch copy or read CI coverage, then map gaps to risk: error paths, boundaries (`0`, `1`, empty, negative, `NaN`/`Inf`/`missing`), keyword combinations, mutation/aliasing, and non-default types (`Float32`, `Int`, `BigFloat`, views, non-`Array` `AbstractArray`). Prioritize public API behavior over raw percentage.
5. **Sweep edge cases and genericity.** Compare exported/public API against tests; identify untested functions or branches, hard-coded concrete types that exclude valid generic inputs, implicit return-type assumptions, and missing exception tests.
6. **Assess slow and flaky tests.** Identify slow testsets/files from output and suspicious sources: sleeps, network, unseeded randomness, time/date dependence, fixed ports, temp paths, global state, and order dependence. Label a test flaky only with rerun or concrete failure evidence; rerun when suspected.
7. **Report.** Status for layout/deps, suite run, skipped/broken inventory, coverage gaps, edge-case/genericity sweep, and slow/flaky assessment. Rank findings with file:line or command evidence and concrete suggested tests. Propose, do not apply.

Completion criterion: all six areas have status and evidence; every gap cites a file/function or command output; no test or source file was modified.

## References

- Tool docs: [Test.jl](https://docs.julialang.org/en/v1/stdlib/Test/), [Pkg.jl](https://pkgdocs.julialang.org/v1/)
- Background: [Modern Julia Workflows — Testing](https://modernjuliaworkflows.org/testing/), [Testing: Test dependencies](https://modernjuliaworkflows.org/testing/#test-dependencies), [Testing: Code coverage](https://modernjuliaworkflows.org/testing/#code-coverage)
- Recipes: `references/testing.md`
