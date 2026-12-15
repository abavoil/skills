# GitHub workflow commands

## Native status runbook (`gh` 2.106.1)

On `gh` 2.106.1, `gh issue list/view --json` has no `status` field and `gh issue edit` has no `--status` flag. Move status with `gh api` instead of labels or body edits.

```bash
R=$(gh repo view --json nameWithOwner -q .nameWithOwner)

# Move status: "In progress", "In review", "Todo", "Backlog", "Done"
gh api --method PATCH repos/$R/issues/<N> -f status="In progress"

# Read current status
gh api repos/$R/issues/<N> --jq .status.name
```

## Worktree setup and sync

CLI fallback only; OpenChamber worktrees are created and managed through OpenChamber sessions and raw shell must not move or remove them.

```bash
# Exclude .worktrees/ locally (never .gitignore)
echo '.worktrees/' >> .git/info/exclude

# Fresh CLI worktree on <branch> from main
git worktree add -b <branch> .worktrees/issue-<N>-<short-name> main

# Retry: reuse <folder> and sync main
git -C <folder> fetch origin main && git -C <folder> merge origin/main

# On merge conflict
git -C <folder> merge --abort
```

## TDD two-commit flow

Pure docs wording excepted. Stage intentionally; never `git add -A` or `git add .`.

```bash
# Commit 1: failing acceptance test
git -C <folder> add <test_files>
git -C <folder> commit -m "test: add acceptance check for #<N>"

# Commit 2: implementation (total diff max ~200-300 lines)
git -C <folder> add <impl_files>
git -C <folder> commit -m "<type>: <summary>"
git -C <folder> status --porcelain   # must be empty
```

Conventional Commit title types: `feat:`, `fix:`, `feat!:`, `docs:`, `test:`, `ci:`, `chore:`.

## Push and Draft PR

```bash
git -C <folder> push -u origin <branch>

# If no Draft PR exists yet
gh pr create --draft --head <branch> \
  --title "<type>: <summary>" \
  --body "Closes #<N>

## Tasks
- [ ] <task from the issue>
"
```

If a Draft PR already exists, update its checklist in the PR body instead of creating another PR. The body always carries `Closes #<N>` and the task checklist.

## Reviewer checklist

Fresh-context `reviewer` subagent: model `deepseek/deepseek-flash` (default thinking), permissions `"edit": "deny"`, restricted to `<folder>`. Inspect `git -C <folder> diff main...HEAD`; ignore writer summaries. Check against the `#<N>` acceptance criteria:

- Acceptance test-first commit exists and fails without the fix (unless pure docs).
- Diff stays within issue scope/non-goals (max ~200–300 lines); side discoveries open `Backlog` issues.
- Zero edits to `.github/workflows/`, security config, dependency manifests, secrets, or changelogs.
- Test assertions are genuine and `make check` passes independently.
- Unresolved `needs-human` — including an unapproved attempt to supersede an existing ADR or relax a stated non-goal — returns the issue to `Backlog` and never merges.
- User-facing or architectural changes update relevant docs/architecture notes or add an ADR only when crossing the project's ADR threshold; routine internal fixes need no ADR mention.

Verdict: `OK`, `FAIL(<reason>)`, or `BLOCKED(<reason>)`.

## Retry and escalation bookkeeping

- Track retries as `attempt k/3` in an issue comment; increment `attempts` on each `FAIL`.
- At `attempts >= 3`, comment escalation on `#<N>` and stop for human review.
- On `BLOCKED(<reason>)` or any `needs-human` case: add/keep the `needs-human` gate per `write-issue`, comment `<reason>` on `#<N>`, move `In progress` → `Backlog`, keep `<folder>`/`<branch>` for inspection, and stop; never merge.
- Otherwise comment `<reason>`, move `In progress` → `Todo`, keep `<folder>`, `<branch>`, and the Draft PR intact.

## Rebase, ready, and merge

Run this handoff one PR at a time.

```bash
git -C <folder> fetch origin main && git -C <folder> rebase origin/main
# on conflict:
git -C <folder> rebase --abort

# after make check is green:
git -C <folder> push --force-with-lease
gh pr ready <pr>

# wait for CI, then squash-merge and delete branch
gh pr checks <pr> --watch && gh pr merge <pr> --squash --delete-branch
```

On rebase conflict comment `"rebase conflict"`; on post-rebase `make check` failure comment `"post-rebase make check fail"`; in both cases move `In progress` → `Todo` and exit. Promotion to Ready triggers the full Julia CI matrix; squash-merge auto-closes `#<N>` via `Closes #<N>` and moves it to `Done`. In OpenChamber, *Finished worktrees* auto-archives the worktree on merge.
