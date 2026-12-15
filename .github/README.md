# abavoil/skills

Agent skills for OpenCode and Julia package maintenance. Each skill is a self-contained `SKILL.md`; detailed tool recipes live in its `references/` folder.

## Skills

### General / OpenCode

- `kaimon` — Julia REPL sessions through the Kaimon MCP server: setup, evaluation, background jobs, cancellation, cleanup.
- `write-issue` — create and triage agent-ready GitHub issues with AI-RICE priority blocks and `needs-human` decision gates.
- `worktree-orchestrator` — execute parallel GitHub issues in worktrees through verified, CI-gated squash-merges.
- `setup-project` — onboard a repository for agent-led work: `AGENTS.md`, ADRs, project maintenance skill, issue gates, and structural checks.

### Julia maintenance

- `julia-maintenance` — umbrella sweep that runs the focused Julia audits and aggregates one prioritized report.
- `julia-api-audit` — audit public API and namespace hygiene with Aqua and ExplicitImports.
- `julia-docs-audit` — audit Documenter builds, doctests, checkdocs, links, and docs-vs-code drift.
- `julia-compile-audit` — audit TTFX, load time, and method invalidations with SnoopCompile and PrecompileTools.
- `julia-inference-audit` — audit type stability and allocations with JET, AllocCheck, and DispatchDoctor guidance.
- `julia-benchmark-audit` — audit benchmark regressions across revisions with AirspeedVelocity.
- `julia-deps-audit` — audit dependencies, compat bounds, test/docs subprojects, and ecosystem automation.
- `julia-test-audit` — audit test-suite layout, coverage gaps, edge cases, and slow or flaky tests.
- `julia-release-check` — read-only pre-release gate for versioning, changelog, CI, docs, and registration readiness.
- `julia-architecture-audit` — read-only structural and refactor audit with ranked proposals.
- `julia-performance` — optimize Julia speed, allocations, type stability, and memory layout with a Kaimon loop; routes deeper diagnostics to the audit skills.
- `julia-pkg-debug` — debug reactive `Unsatisfiable requirements detected` Pkg conflicts with bottom-up conflict trees and resolution recipes.

## Use

Clone or mount this repository where your agent discovers skills, for example as a submodule:

```sh
git submodule add https://github.com/abavoil/skills.git skills
```

## License

Licensed under [CC BY-SA 4.0](../LICENSE). See [NOTICE.md](NOTICE.md) for attribution, including reference links to Modern Julia Workflows.
