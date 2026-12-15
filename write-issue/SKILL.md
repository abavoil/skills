---
name: write-issue
description: write-issue — create structured, agent-ready GitHub issues and triage Backlog issues with AI-RICE. Use when filing a new bug, enhancement, documentation, task, or question issue; triaging or re-scoring Backlog/Todo issues; checking agent-ready gates; splitting oversized (>300 line) or data-blocked issues; adding a `needs-human` decision gate; or promoting qualified issues to Todo via native issue statuses.
---

# Write & Triage GitHub Issues (`write-issue`)

Turn raw reports and `Backlog` issues into context-rich, scoped, verifiable GitHub issues ready for `worktree-orchestrator`.

## Modes

- **Capture:** File a bug, feature, doc fix, task, or spike—especially mid-task while context is fresh: check duplicates, fill the type template, set `[P?]`, and file into native `Backlog`.
- **Triage:** Inspect `main`, verify evidence/baselines/gates, split oversized or data-blocked issues, score precisely (`[P?]` → `[P<value>]`), update body + comment, and promote passing issues `Backlog -> Todo`. A standalone `Effort <= 3` issue with verified `main` evidence may complete Capture and Triage in one pass.

**Output artifacts:** Capture files one complete issue body with the AI disclaimer and an allowed `[P?]`/`[P<value>]` title. Triage posts a score comment on every candidate, updates title/body/status, and outputs a ranked challenge table flagging borderline items.

## Invariants

- **GitHub Issues are the source of truth.** Never commit `TODO.md`, `plan.md`, or `tasks.md`.
- **Read-only codebase inspection.** Inspect files on `main` for evidence; never edit implementation code or open PRs.
- **No duplicate issues.** Search open issues before creating one.
- **Human decisions are gates, not acceptance checks.** When a human must decide, add the `needs-human` label and place the gate immediately after `## Priority` using [`references/needs-human-gate.md`](references/needs-human-gate.md); keep approval questions out of `## Acceptance Criteria`. Unanswered stays blocked and in `Backlog` until answered.
- **Native issue status is the only workflow state.** Read and set it via `gh api`; never mirror workflow state in labels—strip any workflow label that disagrees with native status. Reuse existing repo labels (e.g. `needs-human`); never create or invent a repo-specific label. Classification labels (`bug`, `enhancement`, `documentation`, `question`, `help wanted`) are orthogonal; verify with `gh label list` and omit `--label` when none apply.
- **No `--type` at creation.** Templates classify with labels; `gh issue create --type <bad>` creates the issue before failing. Check enabled types with `gh api repos/OWNER/REPO/issue-types --jq '.[].name'` (`--json issueType` only shows types already in use); add later via `gh issue edit <N> --type <name>` only if a human wants it.
- **Evidence or cap.** Cite concrete repo paths, tests, or issues for every factor score; any factor lacking cited evidence caps Technical Confidence at `0.5`.
- **Respect the 300-line PR limit.** Never promote an `Effort 4–5` issue; split it into `≤300`-line children first.
- **Score lives in title and body.** Put classification in labels/types, never `[Bug]`/`[Feature]` title tags. After scoring, titles carry `[P<value>]` (preserve `[Agent]`, e.g. `[P2.0] [Agent] ...`) and never remove the prefix. Rewrite the prefix only when a score is first assigned, on `Backlog -> Todo` promotion, or when a score shifts by `≥20%` or changes rank order. The body's `## Priority P<value>` block is canonical and matches the title prefix.

## AI-RICE Formula & Discrete Rubric

$$\text{Priority} = \frac{\text{Business Impact} \times \text{Technical Confidence} \times \text{Data Readiness}}{\text{Effort}}$$

Round to 1 decimal place (e.g. `P6.4`).

### 1. Business Impact (`{1, 2, 3, 4, 5}`)
- **`5`**: Removes a real blocker for LLM-driven solving (verification, plan loading, core correctness).
- **`4`**: Major reliability, performance, or capability upgrade on core solver or API paths.
- **`3`**: Solid workflow/ergonomic improvement or partial feature step.
- **`2`**: Minor helper, localized edge case, or low-impact cleanup.
- **`1`**: Cosmetic output, formatting, or docs polish.
- **Dependency rule:** If the issue explicitly unblocks downstream `Backlog`/`Todo` issues, set `Impact = max(own Impact, highest blocked issue Impact)` and list `Blocks #A, #B` in `Relations` and the `Impact` line.

### 2. Technical Confidence (`{0.2, 0.5, 0.8, 1.0}`)
- **`1.0`**: Pattern already exists in this repo with direct precedent files cited.
- **`0.8`**: Familiar repo pattern with minor adaptation across 1–2 known files.
- **`0.5`**: Needs new API design or cross-file plumbing, or lacks cited evidence.
- **`0.2`**: Exploratory/research (new algorithm, integration, or UI design).

### 3. Data Readiness (`{0.7, 1.0}` + `0` Block Gate)
- **`1.0`**: Example data, test inputs, and baseline already exist in the repo.
- **`0.7`**: No external data required, but a deterministic fixture must be generated within the task.
- **`0` (Gate Fail)**: External data or secrets required → do not promote; open a prerequisite `Task` (`data-prep`) issue in `Backlog`, link `Blocked by #<prep>`, and stop on this issue.

### 4. Effort & Cost (`{1, 2, 3}` promotable; `{4, 5}` must split)
- **`1`**: Trivial (`<50` lines, 1 file, fast tests).
- **`2`**: Small (`~50–150` lines, 1–2 files, cheap CI).
- **`3`**: Full single-PR budget (`~150–300` lines, or benchmark-heavy / docs-rendering work).
- **`4–5` (Split Gate)**: `>300` lines, multi-module refactor, or new dependency → do not promote; split into `Effort ≤ 3` children first.

Calibration anchors from this repo: [`references/calibration.md`](references/calibration.md).

## Agent-Ready Gates (Required for `Todo`)

Every gate must pass before `Backlog -> Todo`:
1. **Single clear outcome** + explicit file hints (`src/...`, `test/...`).
2. **Runnable eval:** concrete `test` or `@b` comparison command verified in repo.
3. **Baseline:** current example or test output verified.
4. **No unhandled risk:** no unapproved security changes, `.github/workflows/` edits, new dependencies, or representation drift.
5. **Scoped & unblocked:** `Data Readiness > 0` and `Effort <= 3`.

## Issue-Type Routing

Load only the chosen type's reference for its field template:

| Issue type | Label | Reference |
| :--- | :--- | :--- |
| Bug report | `bug` | [`references/template-bug.md`](references/template-bug.md) |
| Feature request | `enhancement` | [`references/template-enhancement.md`](references/template-enhancement.md) |
| Documentation suggestion | `documentation` | [`references/template-documentation.md`](references/template-documentation.md) |
| Task: refactor / performance / tests / data-prep | `enhancement` or none | [`references/template-task.md`](references/template-task.md) |
| Question / exploratory spike | `question` | [`references/template-question.md`](references/template-question.md) |

## AI Disclaimer

Append to every issue body, including rewritten bodies:
`🤖 Posted by an AI agent — harness: <harness> · model: <provider/model>`

Use your harness and exact model id. Each template ends with `<here insert ai-disclaimer>`; replace it with this line.

## Workflows

Set `R=$(gh repo view --json nameWithOwner -q .nameWithOwner)` for the `gh api` commands below.

### Capture (File an Issue)
1. **Duplicate check:** `gh issue list --state open --limit 50 --search "<distinctive quoted phrase>"` (terms are ANDed). Confirm no open issue already covers it.
2. **Fill the template:** Pick the type and label from the routing table; replace every `<tag, description>` placeholder completely—never leave raw `<...>` tags. Keep verified facts separate from non-binding hypotheses. Compute rough (or verified) Priority from the rubric; use title `[P?] <summary>` (or `[P<value>] <summary>` when all gates are verified on `main`).
3. **File into `Backlog`:** `gh issue create` with `--title`, `--label` (omit if none applies), and `--body-file -`. New issues land in native `Backlog` automatically. When a human decision is required, add the `needs-human` gate after `## Priority` and `--label needs-human` (repeat `--label` for classification and `needs-human`).
- **Done when:** the issue exists with a complete template body, replaced disclaimer, correct label or none, any required `needs-human` gate/label, and an allowed title prefix; no duplicate existed.

```bash
gh issue create --title "[P?] <summary>" --label "<default-label>" --body-file - <<'EOF'
...
EOF
```

### Triage & Promote
1. **Gather candidates:** `gh issue list --state open --limit 50 --search 'status:"Backlog"'`—select `Backlog` issues (`[P?]`) or `Todo` issues flagged for re-scoring. Trust native status, not labels. Bulk status reads: [`references/github-status-api.md`](references/github-status-api.md).
2. **Investigate on `main`:** Read referenced `src/`, `test/`, and `examples/` files; verify precedents, dependencies/blockers, benchmark impact, baseline output, and runnable eval commands, citing them.
3. **Handle gate failures before scoring:**
   - **`Data Readiness = 0`:** Create a `Task` (`data-prep`) `Backlog` issue (`[P?]`), link `Blocked by #<prep>` on the parent, and leave the parent in `Backlog`.
   - **`Effort >= 4`:** Propose or create `≤300`-line `Effort <= 3` child issues with the Task template, link them to the parent, and triage the children instead.
   - **Human decision needed:** add the `needs-human` label and gate after `## Priority` per [`references/needs-human-gate.md`](references/needs-human-gate.md); leave the issue in `Backlog` until answered.
4. **Score & comment:** Post the structured AI-RICE comment on every candidate:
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
   - Output a ranked summary table of all triaged issues, explicitly flagging **borderline items** (`Confidence <= 0.5`, risk flags, new dependencies, or proposed splits).
   - **Passing all gates:** update the body with the calibrated `## Priority P<value>` block, final outcome, file hints, and runnable acceptance criteria (append the disclaimer if missing); set the title to `[P<value>]` preserving `[Agent]` and honoring the churn invariant; transition status (title/body edits alone move nothing) and strip workflow labels:
```bash
gh issue edit <N> --title "[P<value>] ..." --body "..."
gh api --method PATCH repos/$R/issues/<N> -f status="Todo"
gh issue edit <N> --remove-label backlog --remove-label todo --remove-label in-progress --remove-label in-review
```
   - **Failing a gate:** still post the score comment, update title and body `## Priority` to `[P<value>]`, set native status `Backlog` (re-scoring starts from `Todo`), strip disagreeing workflow labels, and record which gate failed:
```bash
gh api --method PATCH repos/$R/issues/<N> -f status="Backlog"
```
- **Done when:** every candidate has a score comment, a title/body `## Priority` block in sync, native status matching its gate result (needs-human stays `Backlog` until answered), no disagreeing workflow labels, and the challenge table flags all borderline items.

## GitHub Status API

`gh issue list/view --json` has no `status` field and `gh issue edit` has no `--status` flag; read and set status with `gh api repos/$R/issues/<N>` (requires `repo` scope). Bulk ranking reads, closing, and label-cleanup commands: [`references/github-status-api.md`](references/github-status-api.md).
