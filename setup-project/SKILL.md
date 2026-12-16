---
name: setup-project
description: Set up a repository for agent-led work — bootstrap AGENTS.md, decision records (ADRs), a project maintenance skill, issue scope/non-goal gates, and structural fitness checks. Use when onboarding a new repo, refreshing AGENTS.md/skills/decision records, or bootstrapping the maintenance workflow.
---

# Set Up a Project for Agent-Led Work

Onboarding pass over one repository. Every fact, command, path, and seeded decision comes from the repo itself; never invent commands or architecture. Write project docs and report manual settings; do not auto-commit unless asked.

## Steps

1. **Inspect repo truth.** Read the README, build/CI config, test and lint entry points, docs layout, `.github/` workflows, existing `AGENTS.md`/`CLAUDE.md`/`.opencode/skills/`, and any decision records or architecture notes. Note protected paths (CI, manifests, security config, secrets) and existing conventions you must preserve.
   - *Done when* every command and path you will cite is verified against a file, and existing agent docs/decisions are listed.

   *Static project files:* for a Julia package skeleton, Documenter docs, or the agent workflow layer, use the public template repo layers/CLI in [`references/template-repo.md`](references/template-repo.md) when reachable; otherwise use the inline references. Adapt to verified repo facts and review overwrite/`git diff` decisions before keeping files.

2. **Write or update `AGENTS.md`** using [`references/agents-md-template.md`](references/agents-md-template.md). Fill only verified project facts: purpose, commands, skills, architecture, hard boundaries, knowledge map, and rules. Keep it a map of pointers and boundaries rather than an essay.
   - *Done when* `AGENTS.md` is project-specific, target ≤ ~100 lines, names the global skills plus the project maintenance skill, and every pointer resolves.

3. **Create decision records** using [`references/adr-template.md`](references/adr-template.md).
   - Add `docs/decisions/README.md` with the ADR threshold, lifecycle, index, and `docs/decisions/0000-template.md`.
   - Seed only 0–3 load-bearing decisions already evidenced in code, docs, or history; never invent or speculate.
   - *Done when* README and template exist, each seeded ADR has a unique ID, metadata, evidence, and `enforced_by`, and unseeded decisions are left unseeded.

4. **Create the project maintenance skill** at `.opencode/skills/<project>-maintenance/SKILL.md` from [`references/project-maintenance-skill.md`](references/project-maintenance-skill.md).
   - Make it a thin wrapper: available global skills, project commands/facts/overrides, guardrails, read-only default report, and completion criterion.
   - Delegate generic audit rules to the global skills instead of copying them.
   - *Done when* the skill frontmatter validates, every referenced command/path exists, and it points to the global skills available in this environment.

5. **Align issue workflow policy (only if the project uses agent-led issue automation or opts in).**
   - Ensure issue templates carry a `Non-goals / out of scope` section separate from acceptance criteria.
   - In project docs, state: non-`needs-human` issues auto-merge after green CI + reviewer `OK`; humans are needed only at `needs-human`; superseding an ADR or relaxing a stated non-goal requires `needs-human` unless the issue explicitly pre-authorizes the ADR ID/non-goal and direction.
   - Note that branch protection is a manual repo setting; do not assume you configured it.
   - *Done when* project issue templates and workflow docs match these rules, or the step is recorded as not applicable.

6. **Add structural fitness checks** using [`references/fitness-checks.md`](references/fitness-checks.md) only if the repo has a test suite. Extend existing tests/checks; keep existing contract-token checks.
   - *Done when* the new checks pass and cover ADR index/links, unique IDs, required sections/metadata, supersession consistency, and `enforced_by` path resolution. If no test suite exists, report the manual check instead.

7. **Verify and report.** Check frontmatter, links, and paths resolve; run tests, linters, and docs/doctest checks the repo supports. Report changed files, verification commands/output, and manual settings still needed.
   - *Done when* verification is green or failures are reported, template-applied files were reviewed/adapted, template placeholders are removed (any remaining unverified-fact placeholders are listed under unresolved uncertainty), and the handoff lists changed files plus pending manual settings.

## Guardrails

- **Repo facts only:** cite verified commands/paths; leave a placeholder or ask rather than guessing.
- **Preserve existing work:** merge with existing agent docs and ADRs; supersede decisions, never rewrite history.
- **Scope:** write only project documentation, issue templates, maintenance skill, and fitness tests/checks; do not edit production source code, add dependencies, or modify protected paths (CI workflows, manifests, security config).
- **No status files:** planning and status live in Issues; never add `TODO.md`, `plan.md`, or `tasks.md`.
- **Manual settings to call out:** branch protection, auto-merge, labels, native issue statuses, and any CI secret/permission change you cannot apply.
- **Handoff format:** changed files list, verification commands and results, pending manual settings (or explicit "none"), and any unresolved uncertainty.
