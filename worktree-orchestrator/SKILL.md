---
name: worktree-orchestrator
description: Orchestrate parallel GitHub Issues from Todo to Done using OpenChamber worktrees (or .worktrees/ CLI fallback), TDD two-commit flow, make check gates, DeepSeek Flash adversarial review, bounded retries, and automated CI-gated squash-merge. Use when executing agent-ready GitHub issues in parallel.
---

# Worktree Orchestrator

Execute scored GitHub `Todo` issues in parallel through verified, CI-passing PR squash-merges.

## Invariants

- **GitHub Issues are the source of truth.** Use native issue statuses (`Backlog` → `Todo` → `In progress` → `In review` → `Done`). Never commit `TODO.md`, `plan.md`, `tasks.md`, or changelog edits.
- **Move status with `gh api`, not labels or body edits.** On gh 2.106.1, `gh issue list/view --json` has no `status` field and `gh issue edit` has no `--status` flag. Set `R=$(gh repo view --json nameWithOwner -q .nameWithOwner)`, then `gh api --method PATCH repos/$R/issues/<N> -f status="In progress"` (or `"In review"`, `"Todo"`, `"Backlog"`, `"Done"`). Read with `gh api repos/$R/issues/<N> --jq .status.name`.
- **Respect WIP limits.** Keep `1–2` issues `In progress` per agent; do not exceed `2–3` issues `In review` per reviewer.
- **Platform worktrees first.** In OpenChamber, create and manage worktrees via OpenChamber sessions (Agent Control Tool). Never move or `git worktree remove` OpenChamber-created worktrees via raw shell; let *Finished worktrees* auto-archive them after PR merge.
- **CLI fallback only.** Outside OpenChamber, place worktrees at `.worktrees/issue-<N>-<short-name>` and exclude `.worktrees/` in `.git/info/exclude` (never `.gitignore`).
- **Strict containment.** Subagents must restrict all reads, writes, and commands to their assigned `<folder>`.
- **Branch & PR contract.** Branch from `main` as `agent/issue-<N>-<short-name>`. Never push to `main`; squash-merge via PR only after all gates and CI pass.
- **Protected paths.** Never edit `.github/workflows/`, security config, dependency manifests, or secrets without explicit human approval.
- **Review model.** Always run `reviewer` on `deepseek/deepseek-flash` (default thinking).
- **Serialize final rebase.** Run the post-approval rebase and `gh pr ready` handoff one PR at a time.

## Workflow

### 1. Claim Issue
1. Check current WIP (`In progress` and `In review`). If at limit, stop.
2. Pick the highest-priority `[P<value>]` issue in `Todo` (never touch `Backlog`).
3. Move issue `Todo -> In progress` and set `<branch> = agent/issue-<N>-<short-name>`.
4. Track retry count (`attempt k/3`) in an issue comment.

### 2. Acquire Worktree & Verify Baseline
- **OpenChamber mode:**
  - If a worktree session already exists for `<branch>` (retry): reuse it and sync `main` (`git -C <folder> fetch origin main && git -C <folder> merge origin/main`). On conflict: `git -C <folder> merge --abort`, comment `"merge conflict with main"`, move `In progress -> Todo`, and stop.
  - Else: create a new OpenChamber worktree session on `<branch>` from `main` and record `<folder>`.
- **CLI fallback mode:**
  - `<folder> = .worktrees/issue-<N>-<short-name>`
  - If `<folder>` exists: `git -C <folder> fetch origin main && git -C <folder> merge origin/main` (on conflict: `--abort`, comment, move `In progress -> Todo`, stop).
  - Else: `git worktree add -b <branch> <folder> main` and run project setup.
- **Baseline check (fresh worktrees only):** Run `make check` in `<folder>`. If it fails, comment `"baseline make check fails"`, pause/flag for human, and stop.

### 3. Spawn Writer Subagent
Invoke a fresh subagent `(cwd=<folder>, issue #<N> spec, retry <notes>, <branch>)`:
- Restrict all reads, writes, and shell commands to `<folder>`.
- **Early-exit check:** Before editing, return `NEEDS_CONTEXT(<reason>)` or `BLOCKED(<reason>)` if acceptance criteria are ambiguous, fixtures are missing, the change clearly exceeds ~300 lines and needs splitting, or protected files must be edited.
- **Side discoveries:** If an unrelated bug, surprising behaviour, shortcut, or docs gap appears, open a `Backlog` GitHub issue prefixed `[P?]` with a rough description—do not expand the current PR.
- **TDD two-commit flow** (pure docs wording excepted):
  1. Add a test that fails without the change, verify it fails, stage intentionally (never `git add -A` or `git add .`), and commit:
     ```bash
     git -C <folder> add <test_files>
     git -C <folder> commit -m "test: add acceptance check for #<N>"
     ```
  2. Implement the fix/feature keeping the total diff small (max ~200–300 lines), run `make check` until green, stage intentionally, commit, and verify clean status:
     ```bash
     git -C <folder> add <impl_files>
     git -C <folder> commit -m "<type>: <summary>"
     git -C <folder> status --porcelain   # must be empty
     ```
- **Push & Draft PR** (triggers cheap CI only, skipping full Julia matrix):
  ```bash
  git -C <folder> push -u origin <branch>
  ```
  If no Draft PR exists yet, create one with a Conventional Commit title (`feat:`, `fix:`, `feat!:`, `docs:`, `test:`, `ci:`, `chore:`), `Closes #<N>`, and the task checklist in the PR body:
  ```bash
  gh pr create --draft --head <branch> --title "<type>: <summary>" --body "Closes #<N> ..."
  ```
  If a Draft PR already exists, update its checklist in the PR body.
- Return `DONE`.

**Handle writer early exit:**
- On `NEEDS_CONTEXT(<reason>)` or `BLOCKED(<reason>)`: comment `<reason>` on `#<N>` (keep worktree/branch for inspection) and stop.

### 4. Local Gate & Adversarial Review
1. Confirm `make check` passes in `<folder>` before invoking the reviewer.
2. Spawn a fresh-context `reviewer` subagent:
   - **Model / Endpoint:** `deepseek/deepseek-flash` (default thinking)
   - **Permissions:** `"edit": "deny"`, restricted to `<folder>`
   - **Checks against `#<N>` acceptance criteria** (inspect `git -C <folder> diff main...HEAD`, ignoring writer summaries):
     - Acceptance test-first commit exists and fails without the fix (unless pure docs).
     - Diff is focused (max ~200–300 lines) with no unrelated scope creep.
     - Zero edits to `.github/workflows/`, security config, dependency manifests, or changelogs.
     - Test assertions are genuine and `make check` passes independently.
   - **Return:** `OK`, `FAIL(<reason>)`, or `BLOCKED(<reason>)`.

### 5. Handle Checker Verdict
- **If `BLOCKED(<reason>)`:** Comment `<reason>` on `#<N>` and stop for human input.
- **If `FAIL(<reason>)`:**
  - Increment `attempts` in an issue comment.
  - If `attempts >= 3`: comment escalation on `#<N>` and stop for human review.
  - Else: comment `<reason>` on `#<N>`, move `In progress -> Todo` (keep `<folder>`, `<branch>`, and Draft PR intact for retry), and exit.

### 6. Rebase & Hand Off to `In review` (Serialized Critical Section)
1. Rebase onto latest `origin/main` and re-run `make check`:
   ```bash
   git -C <folder> fetch origin main && git -C <folder> rebase origin/main
   ```
   - On conflict: `git -C <folder> rebase --abort`, comment `"rebase conflict"`, move `In progress -> Todo`, exit.
   - Re-run `make check` in `<folder>`. If it fails: comment `"post-rebase make check fail"`, move `In progress -> Todo`, exit.
2. Push and promote Draft PR to Ready (triggers full Julia CI matrix):
   ```bash
   git -C <folder> push --force-with-lease
   gh pr ready <pr>
   ```
3. Move issue `In progress -> In review`.
4. Wait for CI checks and squash-merge PR (`gh pr checks <pr> --watch && gh pr merge <pr> --squash --delete-branch`), auto-closing `#<N>` via `Closes #<N>` and moving `In review -> Done`.
   - **OpenChamber:** *Finished worktrees* auto-archives the worktree on merge.
