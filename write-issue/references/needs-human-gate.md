# Human Decision Gate (`needs-human`)

Use `needs-human` when a human must decide before work starts. It is a decision gate, not a rubber-stamp approval. Keep the issue in `Backlog` with the `needs-human` label until answered; silence keeps it blocked and changes nothing.

**Triggers (one is enough):**
- protected path or security change (e.g. `.github/workflows/`, manifests, secrets)
- release or publish policy
- irreversible / one-way change
- cost or infrastructure commitment
- genuinely ambiguous design or spec needing a human choice
- superseding an existing durable decision/ADR or relaxing a stated non-goal when the current issue does not explicitly authorize that change

**Authorization rule:** explicit authorization must pre-exist in the issue and name the ADR ID/non-goal and intended direction. An implementation plan written by the writer does not create authorization.

**Placement:** insert the gate immediately after the `## Priority` block and before the type-specific sections. `## Acceptance Criteria` stays post-execution verification only; approval questions never belong there.

## Template

```markdown
## Human Decision Gate (needs-human)

**Decision needed:** <one-sentence BLUF: what the human chooses and why it matters>
**Default if unanswered:** remains blocked; no changes made.

### Verified Facts
| Field | Value |
| :--- | :--- |
| Gate trigger | <protected path/security, release policy, one-way change, cost, ambiguous design, unapproved ADR/non-goal change> |
| Exact scope | <files + concrete behavior delta, lines, jobs, APIs, new deps, actions> |
| Base snapshot | <branch @ commit SHA> |
| Reversibility & blast radius | <two-way vs one-way door; who/what is affected> |
| Security / cost impact | <permissions, secrets, new actions, SHA pinning for CI, runtime/compute> |
| Why now | <problem or gap only, no recommendation> |

### Decision Checklist

#### Q1: <decision title>
- **Why human review is required:** <policy/security/design reason>
- **Why you might refuse (Drawbacks & Risks):**
  - <concrete downside, e.g. PR friction, CI runtime/noise, maintenance burden, supply-chain/security preference>
  - <second concrete downside>
  - <CI/protected workflow only: triggers, `GITHUB_TOKEN` permissions/secrets, third-party actions, dependency changes>
- **If refused, is the issue still fixable?** <Yes/No> — <backup strategy: heavier/more manual? avoids the protected edit? adds or avoids dependencies?>
- **Choose one:**
  - [ ] **Approve as proposed** (Recommended only when justified) → Consequence: <behavior/result>
  - [ ] **Approve with constraint** → Consequence: <trade-off>
  - [ ] **Refuse agent edit → human-only apply** → Consequence: <same result, manual cost>
  - [ ] **Refuse proposed mechanism → heavier agent fallback** → Consequence: <deps/manual cost>
  - [ ] **Refuse goal / won't fix or defer** → Consequence: <risk remains>

### Guardrails & Unblock Protocol
- **In scope if approved:** <exact files/actions>; **out of scope:** <actions not allowed>.
- **To answer:** tick one option per question or comment `Q1: B` plus any constraint; remove the `needs-human` label. Close the issue if refused with no fallback.
- **Rebind rule:** approval binds only to the recorded base snapshot and exact scope. If target files change while waiting, or the fix needs another protected path or dependency, re-ask with a new gate.
- **Large outward actions:** publish/delete/send/spend approval covers only the listed action and snapshot.
```

## Question Rules

- Use 1–3 genuinely distinct questions; usually just Q1. Split only when a second decision is independent, not a restatement.
- Keep verified facts separate from agent rationale; table values are concrete and verifiable.
- Give at least two real drawbacks per question; never leave the risk list empty.
- Every option is real (delete inapplicable ones) and ends in `→ Consequence: ...`. Mark a recommendation only when facts justify it; keep the safest/fail-closed choice unambiguous.
- State refusal impact plainly: fixable via fallback, human-only, or not at all.

**Bad:** `- [ ] Human approves editing .github/workflows/CI.yml.` inside Acceptance Criteria.
**Good:** a bounded gate with verified facts, drawbacks, refusal/fallback answer, and per-option consequences.
