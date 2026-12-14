# GitHub Native Issue Status API (verified: gh 2.106.1)

Native status lives on the issue. `gh issue list/view --json` exposes `issueType` but no `status`, and `gh issue edit` has no `--status` flag. Use `gh api` with the `repo` scope.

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

- Status names used by this skill: `Backlog`, `Todo`; transitions: `Backlog -> Todo` on promotion, `Todo -> Backlog` on failed gate or re-score.
- Strip workflow labels (e.g. `backlog`, `todo`, `in-progress`, `in-review`) that disagree with native status; repeat `--remove-label` for each label the repo uses.
- Enabled issue types: `gh api repos/OWNER/REPO/issue-types --jq '.[].name'`.
