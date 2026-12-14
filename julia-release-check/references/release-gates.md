# Release-gate recipes (read-only)

## Version, tag, and diff evidence

```sh
git status --short
git describe --tags --abbrev=0
git log --oneline "$(git describe --tags --abbrev=0)..HEAD" | head -50
git diff --stat "$(git describe --tags --abbrev=0)..HEAD"
rg -n '^(name|uuid|version)\s*=' Project.toml
rg -n '^\[compat\]' -A 30 Project.toml
```

## Changelog and release state

```sh
rg -n '^#+ |^## ' CHANGELOG.md docs/src/changelog.md 2>/dev/null | head -30
gh release list --limit 10
```

## CI and docs status

```sh
gh run list --limit 20
git ls-files '.github/workflows/*' '.github/dependabot.yml'
rg -n 'julia-version|docs|deploydocs|downgrade|TagBot|CompatHelper' .github/workflows
```

Look for the test matrix, downgrade job, docs build/deploy job, and TagBot workflow. Do not edit workflows.

## Registration checklist evidence

- `Project.toml` has `name`, `uuid`, `version`, and `[compat]`.
- Candidate version is absent from the package's registered versions (inspect a local General registry checkout or `Versions.toml` in JuliaRegistries/General; avoid triggering updates or registration).
- `.github/workflows/TagBot.yml` exists; release process is documented and uses Registrator (`@JuliaRegistrator register`) or an explicit registration path.

## SciML OrgMaintenanceScripts cautions

Documented read-only inspection helpers include:

- `find_version_checks_in_file`, `find_version_checks_in_repo`, `find_version_checks_in_org`
- `get_available_compat_updates`
- `analyze_repo_invalidations`, `analyze_org_invalidations`
- `analyze_repo_import_timing`, `analyze_org_import_timing`

Mutating or PR-creating helpers include `format_repository`, `format_org_repositories`, `bump_and_register_repo`, `bump_and_register_org`, `fix_explicit_imports`, `fix_repo_explicit_imports`, `fix_org_explicit_imports`, `fix_repo_min_versions`, `fix_org_min_versions`, `write_version_checks_to_script`, `fix_version_checks_parallel`, `fix_org_version_checks_parallel`, `bump_compat_and_test`, `bump_compat_org_repositories`. Run those only on explicit human authorization, preferably in a scratch clone/branch. Some release or docs automation can force-push `gh-pages`; treat that as mutation.
