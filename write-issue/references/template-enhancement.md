# Feature Request Template (`label: enhancement`)

```markdown
<!-- Title: [P?] <imperative summary, e.g. "Add TOML export for TuneResult"> -->

## Priority <P? for an unverified draft, P<value> for a triaged issue>
- **Impact:** <impact-score, 1-5 + 1-line explanation + Blocks #N if unblocking downstream work>
- **Confidence:** <confidence-score, 0.2|0.5|0.8|1.0 + 1-line explanation citing existing repo pattern>
- **Data Readiness:** <readiness-score, 0|0.7|1.0 + 1-line explanation of existing examples/ or fixture needs>
- **Effort:** <effort-score, 1-5 + 1-line estimate of files, ~LOC (split if >300), and CI cost>

## Metadata
- **Label:** enhancement
- **Base commit:** <commit-sha, short SHA of main when scoped>
- **Relations:** <issue-links, e.g. "Parent #5, Blocked by #9" or "none">

## Use Case & Why Needed
- **Actor / Workflow:** <user-or-agent, who hits this gap and during which workflow>
- **Problem / Gap:** <why-needed, what cannot be done cleanly today and the cost/workaround>
- **Desired Outcome:** <outcome, single clear capability delivered when this issue closes>

## Specification & Acceptance Criteria
- [ ] <ac-api, exact public API signature, CLI flag, or schema contract>
- [ ] <ac-edge-case, key edge cases or error-handling guarantees>
- [ ] <ac-tests-docs, unit tests and docstring/example coverage added>

## Verification (Agent-Ready Gates)
- **File hints:** <file-paths, target src/, test/, and examples/ paths>
- **Precedent files:** <precedent-paths, existing repo files implementing an analogous pattern>
- **Baseline:** <current-baseline, current behavior or benchmark measurement on main>
- **Runnable eval:** `<eval-command, exact test or @b benchmark command to verify completion>`
- **Risks:** <risks, API compatibility constraints, or other hazards>

## Non-goals / out of scope
- <out-of-scope, explicit boundaries or workflow exclusions>

## Context & Handoff Notes (Non-binding)
- **Design hints / Alternatives considered:** <design-notes, high-level options or trade-offs discovered during filing; non-binding on solver>

<here insert ai-disclaimer>
```
