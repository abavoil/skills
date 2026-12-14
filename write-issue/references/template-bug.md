# Bug Report Template (`label: bug`)

```markdown
<!-- Title: [P?] <symptom, concise sentence-case summary e.g. "tune! panics when DAG has isolated node"> -->

## Priority <P? for an unverified draft, P<value> for a triaged issue>
- **Impact:** <impact-score, 1-5 + 1-line explanation matching AI-RICE rubric>
- **Confidence:** <confidence-score, 0.2|0.5|0.8|1.0 + 1-line explanation citing precedent files>
- **Data Readiness:** <readiness-score, 0|0.7|1.0 + 1-line explanation citing test/ or examples/ fixture>
- **Effort:** <effort-score, 1-5 + 1-line estimate of lines changed, files, and eval cost>

## Metadata
- **Label:** bug
- **Observed at commit:** <commit-sha, short SHA from git rev-parse --short HEAD on main>
- **Introduced in commit:** <regressing-sha, commit SHA if known via blame/bisect, else "unknown">
- **Relations:** <issue-links, e.g. "Blocks #12, Related to #8" or "none">

## Summary
<bug-summary, 1-2 sentences stating what fails and the impact without jargon>

## Minimal Reproducible Example (MRE)
```<lang, code fence language e.g. julia>
<mre-code, minimal self-contained snippet or test case triggering the bug>
```

### Steps to Reproduce
1. <step-1, exact setup or command executed>
2. <step-2, action or function call>

### Actual vs. Expected Behavior
- **Actual (Baseline):** <actual-behavior, exact error message, stack trace excerpt, or wrong output observed>
- **Expected:** <expected-behavior, exact return value, invariant, or behavior that should hold>

## Verification & Scope (Agent-Ready Gates)
- **File hints:** <file-paths, comma-separated src/ and test/ paths involved>
- **Runnable eval:** `<eval-command, exact test or @b command to reproduce and verify fix>`
- **Out of scope / Risks:** <constraints, e.g. "Add a new field rather than changing public TuneResult fields; keep dependencies unchanged">

## Context & Handoff Notes (Non-binding)
- **Verified facts:** <root-cause-facts, observations from code/logs inspected while filing>
- **Suggested direction (optional):** <hypothesis-or-hint, brief high-level idea or precedent pattern; solver should verify on main>

## Acceptance Criteria
- [ ] <ac-regression-test, MRE added as automated regression test and fails before fix>
- [ ] <ac-behavior, expected behavior passes runnable eval without regressions>
- [ ] <ac-size, diff stays <= 300 lines unless explicitly split>

<here insert ai-disclaimer>
```
