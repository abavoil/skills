# AGENTS.md Template

Fill placeholders from verified repo facts. Keep `AGENTS.md` a map: commands, pointers, and hard boundaries, target ≤ ~100 lines. Remove sections that do not apply.

```markdown
# AGENTS.md — <project>

## Purpose
<one or two sentences: what this project does and its main users>

## Commands
<!-- Verified from Makefile/CI/config; prefer one canonical entry point. -->
- Setup: `<command>`
- Check (tests + lint): `<command>`
- Fast tests: `<command>`
- Docs build: `<command>` (if any)

## Agent skills
- Global: `write-issue` (file/triage issues and `needs-human` gates), `worktree-orchestrator` (execute `Todo` issues in worktrees).
- Project: `.opencode/skills/<name>-maintenance/SKILL.md` — read-only audit sweep using repo-specific overrides.

## Architecture
<3–6 bullets or pointer to ARCHITECTURE.md / docs/architecture.md: modules, ownership, data flow>

## Hard boundaries & gotchas
- Protected paths needing `needs-human`: <CI workflows, manifests, security config, secrets>
- <non-obvious invariant, performance trap, or environment quirk — only facts not obvious from config>
- <formatting/lint rule a new contributor would otherwise miss>

## Repo knowledge map
- `Issues` = open work, scope, and explicit non-goals (source of truth; never commit TODO/plan/tasks status files).
- `docs/decisions/` = ADRs for load-bearing decisions; read the index before changing an invariant.
- `ARCHITECTURE.md` / code notes = structure and invariants.
- Tests and linters = executable contract; `<check command>` is the local gate.
- `docs/` = user-facing documentation for behavior, API, and workflows.

## Rules
- Search decisions and notes before removing constraints; a constraint may be load-bearing.
- Supersede decisions with a new ADR; never rewrite accepted ADR history.
- Superseding an ADR or relaxing a stated non-goal needs a `needs-human` gate unless the issue explicitly pre-authorizes the ADR ID/non-goal and direction.
- Promote repeated corrections into checks (tests, linters, fitness checks) rather than prose.
- Planning/status lives in Issues; do not add TODO.md, plan.md, or tasks.md files.
```
