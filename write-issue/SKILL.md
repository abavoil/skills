---
name: write-issue
description: Create structured, agent-ready GitHub issues using GitHub default labels (bug, enhancement, documentation, question) with embedded AI-RICE priority blocks, and triage/score Backlog issues using calibrated AI-RICE (Impact, Confidence, Data Readiness, Effort), verify agent-ready gates, split oversized (>300 line) or data-blocked issues, and promote qualified issues to Todo via native issue statuses. Use when filing a new issue, refining Backlog issues, reprioritizing Todo, or checking if an issue is agent-ready.
---

# Write & Triage GitHub Issues (`write-issue`)

Create context-rich GitHub issues and refine raw `Backlog` issues into scoped, verifiable `Todo` issues ready for `worktree-orchestrator`.

## Modes

- **Write Issue (Capture):** When filing a bug, feature, doc fix, task, or spike—especially mid-task while context is fresh—search open issues for duplicates, pick the matching template below, fill every `<tag, description>` placeholder using `git rev-parse --short HEAD` and observed repo paths, set a rough `[P?]` title/block, and file into `Backlog`.
- **AI-RICE Triage (Verify & Promote):** Inspect `main`, verify evidence/baselines/gates, split `Effort 4–5` or `Data Readiness = 0` issues, calibrate the score (`[P?]` → `[P<value>]`), update the issue body + comment, and set passing issues to native status `Todo` (`Backlog -> Todo`). (If writing a standalone `Effort <= 3` issue with verified `main` evidence, you may run both modes in one pass.)

## Invariants

- **GitHub Issues are the source of truth.** Never commit `TODO.md`, `plan.md`, or `tasks.md`.
- **Read-only codebase inspection.** Inspect files on `main` to gather evidence; never edit implementation code or open PRs during issue creation or triage.
- **No duplicate issues.** Run `gh issue list --state open --limit 50` (or `--search`) before creating a new issue.
- **Native issue status is the only workflow state.** Read and set it through `gh api` (see API surface below). Never mirror `Backlog`/`Todo`/`In progress`/`In review` in labels — labels drift from native status, so strip any workflow label that disagrees with native status. Reuse labels the repo already has (e.g. `needs-human`); never create a new label or invent a repo-specific one. Classification labels (`bug`, `enhancement`, `documentation`, `question`, `help wanted`) are orthogonal; verify with `gh label list` and omit `--label` when none apply.
- **No `--type` at creation.** Templates classify with labels, which is all the skill consumes. `gh issue create --type <bad>` creates the issue before failing, so don't pass it. Check which types are enabled with `gh api repos/OWNER/REPO/issue-types --jq '.[].name'` (`--json issueType` only shows types already in use); add one later with `gh issue edit <N> --type <name>` if a human wants it.
- **Evidence or cap.** Every factor score must cite concrete repo paths, tests, or issues. Any factor lacking cited evidence caps **Technical Confidence at `0.5`**.
- **Respect the 300-line PR limit.** Never promote an `Effort 4–5` issue directly to `Todo`; split it into `≤300`-line child issues first.
- **Keep the score in the title (not the type).** Put issue classification in GitHub labels/types, never `[Bug]`/`[Feature]` title tags. After scoring, every issue title carries a concrete `[P<value>]` prefix—replace `[P?]` with `[P<value>]` once a calibrated score exists, and never remove the prefix (preserve `[Agent]` if used, e.g. `[P2.0] [Agent] ...`). To avoid churn, rewrite the prefix only when a score is first assigned, on `Backlog -> Todo` promotion, or when an existing score shifts by `≥ 20%` or changes rank order.
- **Keep `## Priority` in the issue body in sync.** The `## Priority` block in the issue body is canonical and must match the title prefix.

---

## AI-RICE Formula & Discrete Rubric

$$\text{Priority} = \frac{\text{Business Impact} \times \text{Technical Confidence} \times \text{Data Readiness}}{\text{Effort}}$$

Round to 1 decimal place (e.g. `P6.4`).

### 1. Business Impact (`{1, 2, 3, 4, 5}`)
- **`5`**: Removes a real blocker for LLM-driven solving (verification, plan loading, core correctness).
- **`4`**: Major reliability, performance, or capability upgrade on core `tune!` / solver paths.
- **`3`**: Solid workflow/ergonomic improvement or partial feature step.
- **`2`**: Minor helper, localized edge case, or low-impact cleanup.
- **`1`**: Cosmetic output, formatting, or docs polish.
- **Dependency rule:** If the issue explicitly unblocks downstream `Backlog`/`Todo` issues, set `Impact = max(own Impact, highest blocked issue Impact)` and list `Blocks #A, #B` in `Relations` and the `Impact` line.

### 2. Technical Confidence (`{0.2, 0.5, 0.8, 1.0}`)
- **`1.0`**: Pattern already exists in this repo (`Graphs`, `Chairmarks`, `TOML`) with direct precedent files cited.
- **`0.8`**: Familiar repo pattern with minor adaptation across 1–2 known files.
- **`0.5`**: Needs new API design or cross-file plumbing (e.g. storing `dag` on `TuneResult`), or lacks cited evidence.
- **`0.2`**: Exploratory/research (e.g. generic Pareto solver, interactive DAG UI).

### 3. Data Readiness (`{0.7, 1.0}` + `0` Block Gate)
- **`1.0`**: Example data, test inputs, and baseline already exist under `examples/` or `test/`.
- **`0.7`**: No external data required, but a deterministic fixture must be generated within the task.
- **`0` (Gate Fail)**: External data or secrets required → **do not promote**; open a prerequisite `Task` (`data-prep`) issue in `Backlog`, link `Blocked by #<prep>`, and stop on this issue.

### 4. Effort & Cost (`{1, 2, 3}` promotable; `{4, 5}` must split)
- **`1`**: Trivial (`<50` lines, 1 file, fast tests).
- **`2`**: Small (`~50–150` lines, 1–2 files, cheap CI).
- **`3`**: Full single-PR budget (`~150–300` lines, or benchmark-heavy `tune!` / `Chairmarks` / docs-rendering work).
- **`4–5` (Split Gate)**: `>300` lines, multi-module refactor, or new dependency → **do not promote**; split into smaller `Effort ≤ 3` issues first.

### Calibration Anchors (Avoid Score Drift)
| Reference Type | I | C | R | E | Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Cosmetic formatting tweak in existing example | `1` | `1.0` | `1.0` | `1` | `P1.0` |
| Add missing test/validation using existing `TOML` pattern | `3` | `1.0` | `1.0` | `2` | `P1.5` |
| Core verification fix on `tune!` using existing `examples/` | `5` | `0.8` | `1.0` | `2` | `P2.0` |

---

## Agent-Ready Gates (Required for `Todo`)

An issue **cannot** move `Backlog -> Todo` unless all pass:
1. **Single clear outcome** + explicit file hints (`src/...`, `test/...`).
2. **Runnable eval exists:** concrete `test` or `@b` comparison command verified in repo.
3. **Baseline exists:** current example or test output verified.
4. **No unhandled risk:** no unapproved security changes, `.github/workflows/` edits, new dependencies, or representation drift.
5. **Scoped & unblocked:** `Data Readiness > 0` and `Effort <= 3`.

---

## GitHub API surface (verified: gh 2.106.1)

Native status lives on the issue; `gh issue list/view --json` has `issueType` but **no** `status`, and `gh issue edit` has no `--status` flag. Use `gh api` with the `repo` scope.

```bash
R=$(gh repo view --json nameWithOwner -q .nameWithOwner)

# Read current status (search index lags a few seconds after a write)
gh api repos/$R/issues/<N> --jq '{state, state_reason, status: .status.name}'
gh issue list --state open --limit 50 --search 'status:"Backlog"'

# Bulk read for the ranking table (--json has no status field)
for n in $(gh issue list --state open --limit 50 --json number --jq '.[].number'); do
  printf '#%s ' "$n"; gh api repos/$R/issues/$n --jq .status.name
done

# Promotion / demotion — editing title/body alone does not move status
gh api --method PATCH repos/$R/issues/<N> -f status="Todo"
gh api --method PATCH repos/$R/issues/<N> -f status="Backlog"

# Closing also sets terminal status; underscore form is rejected. Closed issues can keep workflow labels.
gh issue close <N> --reason "not planned"   # -> Not planned; completed -> Done
gh issue close <N> --duplicate-of <M>       # -> Duplicate
gh issue edit <N> --remove-label <workflow-label>   # repeat for each label the repo uses
```

## Workflows

### Writing an Issue
1. Check for duplicates: `gh issue list --state open --limit 50 --search "<distinctive quoted phrase>"` (search terms are ANDed).
2. Choose the template below and its classification label (`bug`, `enhancement`, `documentation`, `question`, or omit `--label`). Labels classify; they do not carry workflow state.
3. Replace every `<tag, description>` placeholder completely—never leave raw `<...>` tags in the created issue. Keep verified facts separate from non-binding hypotheses.
4. Compute rough (or verified) `Priority` using the rubric above and file with title `[P?] <summary>` (or `[P<value>] <summary>` if all gates were verified on `main`). New issues land in native status `Backlog` automatically; no transition to perform.
```bash
# Omit --label if no default label applies; there is no status flag.
gh issue create --title "[P?] <summary>" --label "<default-label>" --body-file - <<'EOF'
...
EOF
```

### Triaging & Promoting
1. **Gather candidates:** `gh issue list --state open --limit 50 --search 'status:"Backlog"'` — select `Backlog` issues (`[P?]`) or `Todo` issues flagged for re-scoring. Trust native status, not labels.
2. **Investigate & verify on `main`:** Read referenced `src/`, `test/`, and `examples/` files; verify precedents, dependencies/blockers, benchmark (`tune!`) impact, baseline output, and runnable eval commands.
3. **Handle gate failures before scoring:**
   - **Missing external data/secrets (`Data Readiness = 0`):** Create a `Task` (`data-prep`) Backlog issue (`[P?]`), link `Blocked by #<prep>` on the parent, and leave parent in `Backlog`.
   - **Oversized (`Effort >= 4`):** Propose or create `≤300`-line `Effort <= 3` child issues using Template 4 (`Task`), link them to the parent, and triage the child issues instead.
4. **Score & post rationale comment:**
   Compute `Priority` and post a structured comment on the issue:
```markdown
### AI-RICE Score: P<value>
- **Business Impact:** `<1-5>` — <reason + Blocks #... if applicable>
- **Technical Confidence:** `<0.2|0.5|0.8|1.0>` — <cited precedent paths>
- **Data Readiness:** `<0.7|1.0>` — <cited examples/ or test/ paths>
- **Effort:** `<1-3>` — <estimated diff size, files, benchmark cost>

**Agent-Ready Gates:**
- Outcome & file hints: <paths>
- Runnable eval: `<command / @b target>`
- Baseline: <verified current output/behaviour>
- Risks: <none | flagged item>
```
5. **Challenge table & promotion:**
   - Output a ranked summary table of all triaged issues for quick review, explicitly flagging any **borderline items** (`Confidence <= 0.5`, risk flags, new dependencies, or proposed splits).
   - For approved issues passing all gates:
     - Update the issue body with the calibrated `## Priority P<value>` block, final outcome, file hints, and runnable acceptance criteria. If the rewritten body lacks the AI disclaimer line, append it.
     - Update the title prefix to the concrete `[P<value>]` (`[P?]` → `[P<value>]`, or refresh an existing `[P<value>]` when allowed by the churn invariant), preserving `[Agent]` if used (e.g. `[P2.0] [Agent] ...`).
     - **Transition the status** — editing title/body alone promotes nothing:
```bash
gh issue edit <N> --title "[P<value>] ..." --body "..."
gh api --method PATCH repos/$R/issues/<N> -f status="Todo"
gh issue edit <N> --remove-label backlog --remove-label todo --remove-label in-progress --remove-label in-review
```
   - For issues that fail a gate, still post the score comment, update the title and body `## Priority` block to the concrete `[P<value>]`, set native status back to `Backlog` (re-scoring also starts from `Todo`), strip disagreeing workflow labels, and record which gate failed.

---

## AI Disclaimer

Append this line (ai-disclaimer) to every issue body, including when you rewrite a body that did not have it. Use the harness you run under and your exact model id:

🤖 Posted by an AI agent — harness: <harness> · model: <provider/model>

---

## Issue Templates

Replace all `<tag, description>` placeholders before submitting. Each template ends with `<here insert ai-disclaimer>`; replace it with the line above.

### 1. Bug Report (`label: bug`)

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

### 2. Feature Request (`label: enhancement`)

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

## Verification & Scope (Agent-Ready Gates)
- **File hints:** <file-paths, target src/, test/, and examples/ paths>
- **Precedent files:** <precedent-paths, existing repo files implementing an analogous pattern>
- **Baseline:** <current-baseline, current behavior or benchmark measurement on main>
- **Runnable eval:** `<eval-command, exact test or @b benchmark command to verify completion>`
- **Non-goals / Risks:** <out-of-scope, explicit boundaries, workflow exclusions, or API compatibility constraints>

## Context & Handoff Notes (Non-binding)
- **Design hints / Alternatives considered:** <design-notes, high-level options or trade-offs discovered during filing; non-binding on solver>

<here insert ai-disclaimer>
```

### 3. Documentation Suggestion (`label: documentation`)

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

### 4. Task: Refactor / Performance / Tests / Data-Prep (`label: enhancement` or none)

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

## Verification & Scope (Agent-Ready Gates)
- **File hints:** <file-paths, exact src/, test/, or examples/ files to touch>
- **Runnable eval:** `<eval-command, exact test or @b benchmark command>`
- **Out of scope:** <out-of-scope, e.g. "Keep changes inside the target module; add new API rather than changing existing signatures">

## Acceptance Criteria
- [ ] <ac-1, primary deliverable verified by runnable eval>
- [ ] <ac-2, existing test suite remains green with diff <= 300 lines>

<here insert ai-disclaimer>
```

### 5. Question / Exploratory Spike (`label: question`)

```markdown
<!-- Title: [P?] <concise question or exploration goal, e.g. "Evaluate Pareto solver representations"> -->

## Priority <P? for an unverified draft, P<value> for a triaged issue>
- **Impact:** <impact-score, 1-5 + 1-line explanation>
- **Confidence:** <confidence-score, 0.2|0.5 + 1-line explanation of unknowns>
- **Data Readiness:** <readiness-score, 0|0.7|1.0 + 1-line explanation>
- **Effort:** <effort-score, 1-5 + 1-line explanation (usually 4-5 or timeboxed 1-2 spike)>

## Metadata
- **Label:** <default-label, "question" (optionally add "help wanted" if human decision is required)>
- **Observed at commit:** <commit-sha, short SHA of main>
- **Relations:** <issue-links, e.g. "Blocks #20" or "none">

## Context & Open Questions
- **Background:** <context, what prompted this issue>
- **Unknowns to resolve:**
  1. <question-1, specific technical question blocking implementation>
  2. <question-2, trade-off or feasibility check needed>

## Timebox & Exit Artifact
- **Deliverable:** <exit-artifact, e.g. "Comment with benchmark comparison + child implementation issues" (no production code changes)>
- **Constraints:** <constraints, e.g. "Read-only spike; no new dependencies merged">

<here insert ai-disclaimer>
```