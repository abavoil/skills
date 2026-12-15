---
name: worktree-orchestrator
description: Orchestrate parallel GitHub Issues from Todo to Done using OpenChamber worktrees (or .worktrees/ CLI fallback), TDD two-commit flow, make check gates, DeepSeek Flash adversarial review, bounded retries, and automated CI-gated squash-merge. Use when executing agent-ready GitHub issues in parallel.
---

# Worktree Orchestrator

Execute scored GitHub `Todo` issues in parallel through verified, CI-passing PR squash-merges. Exact `gh`/`git` commands, the status runbook, PR body format, and the reviewer checklist live in `references/github-workflow-commands.md`.

## Invariants

- **Issues are the source of truth.** Track state with native statuses (`Backlog` → `Todo` → `In progress` → `In review` → `Done`). Keep planning state in GitHub Issues; leave `TODO.md`, `plan.md`, `tasks.md`, and changelog edits out of commits. Move status with the `gh api` status runbook in the reference, not labels or body edits.
- **WIP limits.** Keep `1–2` issues `In progress` per agent and at most `2–3` issues `In review` per reviewer.
- **Worktrees.** In OpenChamber, create and manage worktrees through OpenChamber sessions and let *Finished worktrees* auto-archive after merge; keep raw `git worktree` commands away from OpenChamber-created worktrees. Outside OpenChamber, use `.worktrees/issue-<N>-<short-name>` and ignore `.worktrees/` in `.git/info/exclude` (never `.gitignore`).
- **Containment.** Subagents read, write, and run commands only inside their assigned `<folder>`.
- **Branch and PR contract.** Branch from `main` as `agent/issue-<N>-<short-name>`. Land changes through a PR squash-merge only after all gates and CI pass; push only to feature branches.
- **Protected paths.** Get explicit human approval before editing `.github/workflows/`, security config, dependency manifests, or secrets; otherwise the writer returns `BLOCKED`.
- **Review model.** Always run the `reviewer` on `deepseek/deepseek-flash` (default thinking), with `"edit": "deny"` and scope restricted to `<folder>`.
- **Serialized handoff.** Run the post-approval rebase, push, and `gh pr ready` for one PR at a time.

## Workflow

### 1. Claim issue

Check current WIP (`In progress` and `In review`); stop if at a limit. Pick the highest-priority `[P<value>]` issue in `Todo` (leave `Backlog` untouched), move it to `In progress`, and set `<branch> = agent/issue-<N>-<short-name>`. Track retries as `attempt k/3` in an issue comment.

Done when the issue is `In progress` with its branch recorded and retry count commented.

### 2. Acquire worktree and verify baseline

- **Retry (worktree already exists for `<branch>`):** reuse `<folder>` and sync `origin/main` (fetch + merge). On conflict: abort the merge, comment `"merge conflict with main"`, move `In progress` → `Todo`, and stop.
- **Fresh worktree:** create it on `<branch>` from `main` — an OpenChamber worktree session in OpenChamber mode, or `git worktree add -b <branch> <folder> main` plus project setup in CLI fallback. Run `make check` in `<folder>`.
- If baseline `make check` fails: comment `"baseline make check fails"`, flag for a human, and stop.

Done when `<folder>` is on `<branch>` synced with `main` and either baseline `make check` is green or the failure is flagged for a human.

### 3. Spawn writer subagent

Invoke a fresh `writer` subagent with `cwd=<folder>`, the `#<N>` spec, retry notes, and `<branch>`, under containment.

- **Early exit (before editing):** return `NEEDS_CONTEXT(<reason>)` or `BLOCKED(<reason>)` when acceptance criteria are ambiguous, fixtures are missing, the change clearly exceeds ~300 lines and needs splitting, or protected files must be edited. `BLOCKED` (including an unapproved ADR supersession or non-goal relaxation) adds/keeps the `needs-human` gate per `write-issue`, moves `In progress` → `Backlog`, and stops; never merge.
- **Side discoveries:** open a `Backlog` issue prefixed `[P?]` with a rough description instead of expanding the PR.
- **TDD two-commit flow** (pure docs wording excepted): add a test that fails without the change and commit it; implement the fix/feature until `make check` is green; commit the implementation (total diff max ~200–300 lines) and confirm `git status --porcelain` is empty. Stage files intentionally rather than using `git add -A`/`git add .`; commands are in the reference.
- **Push and Draft PR:** push `<branch>` and create a Draft PR if none exists, with a Conventional Commit title, `Closes #<N>`, and the task checklist in the body; if one exists, update its checklist. Return `DONE`.

Done when the writer returns `DONE` with a pushed Draft PR, or an early exit is handled: comment `<reason>` on `#<N>`, keep `<folder>` and `<branch>` for inspection, and stop (`BLOCKED` moves to `Backlog` with the gate).

### 4. Local gate and adversarial review

Confirm `make check` passes in `<folder>`, then spawn a fresh-context `reviewer` per the review-model invariant. The reviewer inspects `git -C <folder> diff main...HEAD` (ignoring writer summaries) against the `#<N>` acceptance criteria, scope/non-goals, and the checklist in the reference, returning `OK`, `FAIL(<reason>)`, or `BLOCKED(<reason>)`.

Done when a reviewer verdict is recorded.

### 5. Handle reviewer verdict

- `OK`: continue to handoff.
- `BLOCKED(<reason>)`: comment `<reason>` on `#<N>`, add/keep the `needs-human` gate per `write-issue`, move `In progress` → `Backlog`, keep `<folder>`/`<branch>` for inspection, and stop; never merge. This includes any unresolved `needs-human`, such as an unapproved attempt to supersede an ADR or relax a stated non-goal.
- `FAIL(<reason>)`: increment `attempts` in an issue comment. At `attempts >= 3`, comment escalation on `#<N>` and stop for human review. Otherwise comment `<reason>`, move `In progress` → `Todo` (keep `<folder>`, `<branch>`, and the Draft PR intact), and exit.

Done when `OK`, `BLOCKED` (moved to `Backlog` with gate), or the bounded retry state is recorded on `#<N>`.

### 6. Rebase, handoff, and merge (serialized critical section)

1. Rebase onto latest `origin/main` and re-run `make check` in `<folder>`. On conflict: `rebase --abort`, comment `"rebase conflict"`, move `In progress` → `Todo`, and exit. On post-rebase check failure: comment `"post-rebase make check fail"`, move `In progress` → `Todo`, and exit.
2. Push with `--force-with-lease` and promote the Draft PR to Ready (`gh pr ready`), triggering the full Julia CI matrix.
3. Move `In progress` → `In review`.
4. Wait for CI checks and squash-merge with branch deletion; `Closes #<N>` auto-closes the issue and moves it `In review` → `Done`. In OpenChamber, *Finished worktrees* auto-archives the worktree after merge.

Done when the PR is merged with green CI and the issue is `Done` (worktree archived in OpenChamber).
