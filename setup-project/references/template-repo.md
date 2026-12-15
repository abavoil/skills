# Template Repo (`abavoil/project-templates`)

Public MIT template repo: <https://github.com/abavoil/project-templates>. It holds static composable layers only; this skill remains the orchestrator and validator, not replaced. Use the repo when reachable, or fall back to the inline references below.

## Layers

| Layer | Provides |
| --- | --- |
| `julia-package` | `Project.toml`, `src/<Package>.jl`, tests, CI workflow, README, `.gitignore` |
| `docs-documenter` | Documenter `docs/` plus deploy workflow |
| `agent-workflow` | `AGENTS.md`, `CONTRIBUTING.md`, `docs/decisions/` README/template, task issue template |

Choose only the layers the project needs. The template repo itself is protected (PR approval required) for stability: do not push directly; treat it as a read-only source.

## New repo

```bash
gh repo create <Project> --template abavoil/project-templates --public --clone
cd <Project>
bash scripts/apply.sh --package <PackageName> julia-package docs-documenter agent-workflow
rm -rf layers scripts
```

- Use `--private` instead of `--public` when needed; drop layers that do not apply.
- `--package <PackageName>` fills `PackageName` and generates a `<UUID>`.
- Fill remaining placeholders from verified facts: `<UUID>`, `<ProjectName>`, `<GitHubOwner>`, `<Your Name>`, `<you@example.com>`. Delete unfilled optional files rather than leaving placeholders.
- Then run the repo's setup-project workflow (Steps 2–7) and verification.

## Existing repo

Clone the template to a temp dir and apply selected layers to the current repo:

```bash
git clone https://github.com/abavoil/project-templates /tmp/project-templates
bash /tmp/project-templates/scripts/apply.sh --target . julia-package docs-documenter agent-workflow
```

- Review `git diff` before keeping anything; remove the temp clone when done.
- Do not blindly overwrite existing `README.md`, `CONTRIBUTING.md`, or `AGENTS.md`; merge verified project facts and preserve existing work.
- Adapt, do not copy: keep only layers and files that match verified repo facts.

## Manual GitHub settings

Call these out in the handoff; do not assume they are configured:

- Docs deploy needs the `DOCUMENTER_KEY` Actions secret and Pages configured for `gh-pages`.
- Branch protection or rulesets on the default branch.
- Workflow/Actions permissions if a job needs elevated scopes (for example Pages deploy).

## Fallback

If network or `gh` is unavailable, skip the template repo and use this skill's inline references: [`agents-md-template.md`](agents-md-template.md), [`adr-template.md`](adr-template.md), [`project-maintenance-skill.md`](project-maintenance-skill.md), [`fitness-checks.md`](fitness-checks.md). The template repo is optional static payload, not a hard dependency.

## Verify after applying

Inspect unresolved placeholders (`<...>` patterns), review `git diff`, resolve overwrite decisions, run project tests/docs/formatters, and complete this skill's Step 7 checks. Never claim a template was applied without checking the resulting files.
