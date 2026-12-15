# Task Template (`label: enhancement` or none)

Refactor / Performance / Tests / Data-Prep.

```markdown
<!-- Title: [P?] <imperative summary, e.g. "Split DAG validation into standalone helper"> -->

## Priority <P? for an unverified draft, P<value> for a triaged issue>
- **Impact:** <impact-score, 1-5 + 1-line explanation + Blocks #N if prerequisite/data-prep>
- **Confidence:** <confidence-score, 0.2|0.5|0.8|1.0 + 1-line explanation citing target files>
- **Data Readiness:** <readiness-score, 0|0.7|1.0 + 1-line explanation of fixtures/baselines>
- **Effort:** <effort-score, 1-3 + 1-line estimate of ~LOC, files, and benchmark/CI cost>

## Metadata
- **Label:** <default-label, "enhancement" for perf/refactor/test improvements, or "none" for internal split/data-prep>
- **Kind:** <task-kind, refactor | performance | tests | data-prep | tech-debt>
- **Base commit:** <commit-sha, short SHA of main>
- **Relations:** <issue-links, e.g. "Child of #14 (1/3), Blocks #15" or "none">

## Objective & Motivation
- **Why now:** <motivation, e.g. "Enables <=300-line PR for #14" or "Fixes 2x allocation regression">
- **Single clear outcome:** <outcome, exact structural/perf/test/fixture state after completion>

## Baseline & Target Metrics
- **Baseline:** <baseline-measurement, current test pass output, coverage, or @b timing/allocations>
- **Target:** <target-measurement, exact invariant (e.g. "zero behavior change") or numeric threshold>

## Verification (Agent-Ready Gates)
- **File hints:** <file-paths, exact src/, test/, or examples/ files to touch>
- **Runnable eval:** `<eval-command, exact test or @b benchmark command>`

## Non-goals / out of scope
- <out-of-scope, e.g. "Keep changes inside the target module; add new API rather than changing existing signatures">

## Acceptance Criteria
- [ ] <ac-1, primary deliverable verified by runnable eval>
- [ ] <ac-2, existing test suite remains green with diff <= 300 lines>

<here insert ai-disclaimer>
```
