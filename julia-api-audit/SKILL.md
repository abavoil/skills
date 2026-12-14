---
name: julia-api-audit
description: Audit a Julia package's public API and namespace hygiene without editing code. Use when checking exports, implicit or stale imports, method ambiguities, type piracy, unbound type parameters, or Aqua and ExplicitImports reports; or during an API-surface review.
---

# Julia API audit

Read-only audit of the package's public surface and namespace hygiene. Produce a findings report with evidence and a minimal fix plan; leave source edits to the user unless explicitly requested.

## Steps

1. **Scope the package.** Find `Project.toml`, the `src/` entry module, and exported/public names (`names(MyPkg)`; `public` declarations on Julia 1.11+). Note the Julia version.
2. **Run Aqua in an isolated environment.** Activate a temp environment, develop the package, add `Aqua`, and run `Aqua.test_all(MyPkg)`. Rerun the specific failing `Aqua.test_*` check to capture names and locations. See `references/aqua-explicit-imports.md`.
3. **Run ExplicitImports checks.** Run `check_no_implicit_imports(MyPkg)` and `check_no_stale_explicit_imports(MyPkg)`; add public/owner-access checks when relevant, or use the test wrapper `test_explicit_imports(MyPkg)`. Record each offending name, import site, and owner.
4. **Probe API hazards the tools miss.** Check cross-module ambiguities with `Test.detect_ambiguities(MyPkg; recursive=true)`, undefined or stale exports, type piracy (foreign function + foreign types), and unbound type parameters. Verify tool false positives (macros and scoping in ExplicitImports) in source before reporting.
5. **Report.**
   - Status per check: pass, fail, or skip with reason.
   - Findings ranked Blocker/Major/Minor, each with file:line or command-output evidence and the affected symbol.
   - Minimal fix plan per finding: smallest change that resolves it (qualify access, explicit import, remove stale import/export, narrow signatures, remove piracy or move to extension, fix type parameters). Propose, do not apply.

Completion criterion: every Aqua and ExplicitImports check has pass/fail/skip status with evidence; every concrete API or namespace issue has a location and minimal fix; no tracked file was modified.

## References

- Tool docs: [Aqua.jl](https://juliatesting.github.io/Aqua.jl/stable/), [ExplicitImports.jl](https://juliatesting.github.io/ExplicitImports.jl/stable/)
- Background: [Modern Julia Workflows — Testing: Code quality](https://modernjuliaworkflows.org/testing/#code-quality), [Sharing: Interoperability](https://modernjuliaworkflows.org/sharing/#interoperability)
- Recipes: `references/aqua-explicit-imports.md`
