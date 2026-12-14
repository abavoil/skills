---
name: julia-deps-audit
description: Audit Julia package dependency and compat health without editing manifests or CI. Use when checking Project.toml test and docs subprojects, missing or stale compat entries, lower bounds and downgrade CI, supported Julia versions, or Dependabot versus CompatHelper setup.
---

# Julia dependency audit

Read-only audit of dependencies, compat bounds, and ecosystem automation. Report findings with evidence and minimal recommendations; leave manifest, project, and CI edits to the user unless explicitly requested.

## Steps

1. **Inventory every project.** Read the root `Project.toml`, `test/Project.toml`, `docs/Project.toml`, any monorepo `lib/*/Project.toml`, and `ext/` weakdeps/extensions. Use TOML parsing or read-only `Pkg.status`; avoid `Pkg.update`, `Pkg.add`, or `Pkg.resolve` in the package environment. Record name, uuid, version, deps, weakdeps, extras, targets, and compat. See `references/deps.md`.
2. **Check compat coverage and staleness.** Flag every `[deps]`/`[weakdeps]` entry missing from `[compat]`, test/docs deps without compatible bounds, stale deps not imported by `src/`, and test-target inconsistencies between root extras and `test/Project.toml`. Cross-check with Aqua `test_deps_compat`, `test_stale_deps`, and `test_project_extras` in a temp environment.
3. **Assess lower bounds and resolution.** Identify untested minimum versions, implausibly low bounds compared with API use, and overly narrow upper bounds. Check whether CI has a downgrade job exercising minimum compatible versions (for example `julia-actions/julia-downgrade-compat` or an explicit minimum-version resolve), not just latest versions.
4. **Check supported Julia versions.** Compare root `[compat] julia` with the CI test matrix (LTS and latest coverage), docs CI version, and any version-gated code (`VERSION` checks). Flag declared minimum versions that CI never tests or CI versions outside compat.
5. **Review ecosystem automation.** Inspect `.github/dependabot.yml` and `.github/workflows/CompatHelper.yml`. CompatHelper is retired; Dependabot supports Julia version updates now, with the caveat that custom registries may not be supported. Flag remaining CompatHelper workflows and missing or misconfigured Dependabot Julia entries. Note stale or unmaintained dependencies only when evidence is clear.
6. **Report.** Status per area (deps inventory, compat coverage, lower bounds/downgrade, Julia support matrix, automation); findings ranked with project file:line or workflow/command evidence; minimal changes recommended but not applied. Use `gh` read-only commands if checking Dependabot PR state.

Completion criterion: every project file and each area above has pass/fail/not-present status with evidence; every finding cites a file or command; no Project.toml, Manifest.toml, or CI file was modified.

## References

- Tool docs: [Pkg.jl](https://pkgdocs.julialang.org/v1/), [Aqua.jl](https://juliatesting.github.io/Aqua.jl/stable/), [Dependabot options](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
- Background: [Modern Julia Workflows — Testing: Test dependencies](https://modernjuliaworkflows.org/testing/#test-dependencies), [Sharing: Versions and registration](https://modernjuliaworkflows.org/sharing/#versions-and-registration)
- Recipes: `references/deps.md`
