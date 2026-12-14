---
name: julia-docs-audit
description: Audit Julia package documentation for drift and broken builds without editing files. Use when checking Documenter builds, doctests, checkdocs, linkcheck, docstring coverage, changelog and deprecation notes, or docs-vs-code drift.
---

# Julia docs audit

Read-only audit of documentation accuracy and build health. Report findings with evidence and suggested fixes; leave documentation edits to the user unless explicitly requested.

## Steps

1. **Inventory docs.** Read `docs/Project.toml`, `docs/make.jl`, `docs/src/`, README, `CHANGELOG.md`, and the docs CI workflow. Note `modules`, `checkdocs`, `doctest`, `linkcheck`, and `warnonly` settings.
2. **Build in a scratch copy.** Use a detached worktree or scratch copy so tracked files stay untouched, and follow the project's CI docs command. If `make.jl` disables strict checks, run a throwaway Documenter driver with `checkdocs=:exports` (or `:public`/`:all`), `doctest=true`, and `linkcheck=true`; see `references/documenter.md`. Capture warnings and errors.
3. **Doctests.** Run `Documenter.doctest(MyPkg)` covering manual pages and docstrings; list failing blocks with file:line. Keep `fix=false` because `fix=true` rewrites sources.
4. **checkdocs.** List exported or public names with docstrings missing from `@docs` blocks, and documented public API with no docstring at all.
5. **linkcheck.** Report broken external links and distinguish real failures from environment or rate-limit errors; note whether `linkcheck_ignore` hides anything relevant.
6. **Drift and docstring consistency.** Compare documented signatures, keywords, defaults, return values, and examples against source. Flag renamed or removed functions, stale examples, broken `@ref` targets, inconsistent docstring structure (summary sentence, signature, example, cross-references), and docs that promise behavior the code no longer has.
7. **Changelog and deprecations.** Check `CHANGELOG.md` or release notes cover user-facing changes since the last release. Inspect `@deprecate`/`Base.@deprecate` entries and deprecated docs for replacement, version, and stale deprecations past the supported window.
8. **Report.** Give pass/fail/unavailable status per area and rank findings Blocker/Major/Minor with file:line or command evidence plus a suggested fix. Propose, do not apply.

Completion criterion: build, doctest, checkdocs, linkcheck, docs-vs-code drift, docstring consistency, and changelog/deprecation areas each have status and evidence; every finding cites a file or command; no tracked file was modified.

## References

- Tool docs: [Documenter.jl](https://documenter.juliadocs.org/stable/)
- Background: [Modern Julia Workflows — Sharing: Documentation](https://modernjuliaworkflows.org/sharing/#documentation), [Sharing: Versions and registration](https://modernjuliaworkflows.org/sharing/#versions-and-registration)
- Recipes: `references/documenter.md`
