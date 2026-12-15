# Project Maintenance Skill Template

Create `.opencode/skills/<project>-maintenance/SKILL.md` as a thin project wrapper that routes generic audits to the available global skills and carries only project-specific commands, facts, and overrides. Do not duplicate generic audit rules or hard-code another package's names.

```markdown
---
name: <project>-maintenance
description: Audit <project> with project-specific commands and overrides, delegating to available global maintenance/audit skills. Use when asked for a full maintenance sweep or a focused <project> health check.
---

# <project> Maintenance

Thin project wrapper. Load the relevant global skill(s) for generic audit rules and apply
the project facts and overrides below; do not restate their checklists here.

## Available global skills
- Umbrella sweep: <e.g. `julia-maintenance` for Julia projects; omit if none exists>
- Focused audits: <list the global audit skills that apply to this ecosystem/project, e.g. `julia-api-audit`, `julia-docs-audit`, ...>

## Project commands
- Full check: `<make check or repo command>`
- Tests: `<command>`
- Docs build/check: `<command>` (if any)
- Package/build: `<command>`

## Project facts & overrides
- Entry points / key modules: `<paths>`
- Docs and architecture notes: `<paths>`
- Protected or generated paths: `<paths>`
- Subproject/docs layout: `<paths>`
- Deliberate deviations from a global audit: `<audit rule -> project override + reason/ADR link>`

## Guardrails
- <read-only default; do not edit code/docs during an audit unless explicitly asked>
- <version/package-manager/tooling constraints>
- <anything the global skill would flag that is intentionally accepted here>

## Output & completion
Report one prioritized, evidence-backed report grouped by audit; cite file paths and
commands run. Done when every applicable global audit ran or was skipped with a reason,
and each finding cites evidence and a recommended action.
```

Keep the wrapper short: if a rule applies to every project in the ecosystem, it belongs in the global skill. Reference ADRs for intentional overrides instead of restating rationale.
