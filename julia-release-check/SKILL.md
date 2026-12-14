---
name: julia-release-check
description: Read-only pre-release gate for a Julia package. Use before tagging or registering a release to check SemVer and version, changelog and release notes, CI, downgrade and docs status, TagBot and Registrator readiness, and release-script caveats.
---

# Julia release check

Read-only pre-release gate. Inspect versioning, notes, CI, docs, and registration readiness, then give a go/no-go report with evidence. Perform fixes, tags, pushes, or registration only when the human explicitly requests them.

## Steps

1. **Version and SemVer.** Read `Project.toml` `version`, the latest git tag, and changes since that tag. Classify the diff: breaking public API requires the appropriate SemVer bump (major for 1.x, minor for 0.x per package practice), features minor, fixes patch. Confirm the version is greater than the latest tag and registered version, and that `[compat]` bounds were updated when API requirements changed. Do not tag or edit.
2. **Changelog and release notes.** Check `CHANGELOG.md` or docs changelog for an entry matching the version; verify it covers user-facing additions, changes, fixes, breaking changes, and deprecations since the last release, and matches commits/PRs. Check existing GitHub releases for formatting and tag alignment.
3. **CI, downgrade, and docs status.** Inspect workflow files and read-only `gh run list` output for the candidate commit: test matrix (declared Julia minimum, LTS, latest), downgrade/minimum-version CI, docs build/deploy, and benchmark CI if present. Flag failing, pending, or missing required jobs.
4. **Registration readiness.** Confirm `name`, `uuid`, `version`, and `[compat]` entries; verify the version is not already registered (check the local General registry or the package's `Versions.toml` in JuliaRegistries/General). Check for `.github/workflows/TagBot.yml` and a documented Registrator flow (`@JuliaRegistrator register` comment on a commit or PR; JuliaRegistries/Registrator and TagBot). Inspect workflow configuration without reading secret values.
5. **Release tooling caveats.** SciML's [OrgMaintenanceScripts.jl](https://github.com/SciML/OrgMaintenanceScripts.jl) offers read-only helpers such as `analyze_repo_invalidations`, `analyze_repo_import_timing`, `find_version_checks_in_repo`, `find_version_checks_in_file`, and `get_available_compat_updates`. Many other helpers (`bump_and_register_repo`, `bump_and_register_org`, `format_repository`, `format_org_repositories`, `fix_explicit_imports`, `fix_repo_explicit_imports`, `fix_org_explicit_imports`, `fix_repo_min_versions`, `fix_org_min_versions`, `fix_version_checks_parallel`, `fix_org_version_checks_parallel`, `bump_compat_and_test`, `bump_compat_org_repositories`) mutate files, commit, open PRs, or trigger registration; release/docs tooling may also force-push `gh-pages`. Use read-only or dry-run paths only unless the human explicitly authorizes mutation. No SciML "Release Checks" package exists; rely on the repository checks here and OrgMaintenanceScripts only for its actual documented functions.
6. **Gate verdict.** Report PASS / FAIL / BLOCKED per gate with file:line or command-output evidence, list blockers, and state ready-to-release with conditions. Optional fixes only on explicit request; otherwise leave changes to the user.

Completion criterion: all gates have concrete evidence and a final go/no-go verdict; no files, tags, commits, PRs, pushes, or registration actions were performed unless the human explicitly requested fixes.

## References

- Tool docs: [Pkg.jl](https://pkgdocs.julialang.org/v1/), [Registrator](https://github.com/JuliaRegistries/Registrator), [TagBot](https://github.com/JuliaRegistries/TagBot), [OrgMaintenanceScripts.jl](https://github.com/SciML/OrgMaintenanceScripts.jl)
- Background: [Modern Julia Workflows — Sharing: Versions and registration](https://modernjuliaworkflows.org/sharing/#versions-and-registration), [Sharing: GitHub Actions](https://modernjuliaworkflows.org/sharing/#github-actions)
- Recipes: `references/release-gates.md`
