# Documentation Suggestion Template (`label: documentation`)

```markdown
<!-- Title: [P?] <imperative docs summary, e.g. "Document Chairmarks budget flags in tune! docstring"> -->

## Priority <P? for an unverified draft, P<value> for a triaged issue>
- **Impact:** <impact-score, 1-5 + 1-line explanation (1 for polish; higher if blocking agent/user usage)>
- **Confidence:** <confidence-score, 0.2|0.5|0.8|1.0 + 1-line explanation citing source-of-truth code>
- **Data Readiness:** <readiness-score, 0.7|1.0 + 1-line explanation (e.g. runnable example already exists)>
- **Effort:** <effort-score, 1-3 + 1-line estimate of doc files and docs-rendering cost>

## Metadata
- **Label:** documentation
- **Observed at commit:** <commit-sha, short SHA of main where doc discrepancy was observed>
- **Motive:** <doc-motive, choose one or more: unclear | wrong | missing | outdated | broken-example>
- **Target audience:** <audience, e.g. "package users" | "contributors" | "coding agents (AGENTS.md)">

## Affected Location
- **Doc / Example path:** <doc-path, file path and section/symbol name e.g. docs/src/api.md#tune!>
- **Source-of-truth code:** <code-path, src/ file and symbol whose actual behavior docs must match>

## What Is Wrong / Missing vs. Expected
- **Current state:** <current-doc, quote or summarize what the doc currently says or omits>
- **Expected state:** <expected-doc, accurate behavior, parameter meaning, or runnable snippet needed>

## Verification & Acceptance Criteria
- **Runnable eval:** `<eval-command, doctest, docs build, or example script command>`
- [ ] <ac-accuracy, documented behavior verified directly against source-of-truth code>
- [ ] <ac-rendered, code examples execute cleanly and docs build without warnings>

<here insert ai-disclaimer>
```
