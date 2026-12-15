# Decision Records (`docs/decisions/`)

Create `docs/decisions/README.md` and `docs/decisions/0000-template.md`. Seed 0–3 ADRs only from decisions already evidenced in the repo (never invent), usually by backfilling existing load-bearing constraints.

## `docs/decisions/README.md`

```markdown
# Decisions

Architecture Decision Records (ADRs) for <project>. Read the index before changing an
invariant; search here before removing a constraint.

## Threshold
Write an ADR when a change crosses the project's ADR threshold:
- public API or exported semantics
- state, execution, or schema invariants
- cross-module or external dependency boundaries
- a deliberately rejected alternative future maintainers should not revisit

Routine fixes, cleanup, and pattern-following changes need no ADR.

## Lifecycle
- Accepted ADRs are append-only history: supersede, never rewrite.
- Superseding an ADR or relaxing a stated non-goal needs a `needs-human` gate unless the
  issue explicitly pre-authorizes the ADR ID/non-goal and intended direction. An
  implementation plan written by the writer is not authorization.
- A new ADR sets `Supersedes`; the old ADR sets `Superseded by` to the new ID.
- `enforced_by` names the repo-relative check path, or `manual: <review check>` when no automated check exists.

## Index
| ID | Title | Status | Supersedes | Enforced by |
| :--- | :--- | :--- | :--- | :--- |
| [0001](0001-<slug>.md) | <title> | Accepted | — | `<path or manual: ...>` |
```

## `docs/decisions/0000-template.md`

```markdown
# ADR 0000: <short decision title>

**Status:** Proposed | Accepted | Superseded | Deprecated
**Date:** YYYY-MM-DD
**Supersedes:** none | ADR-XXXX
**Superseded by:** none | ADR-YYYY
**enforced_by:** `<repo-relative test/check path>` or `manual: <review check>`

## Context
<the forces: constraint, observed problem, or requirement that made a decision necessary>

## Decision
<what is decided, in concrete behavioral terms>

## Consequences
<what becomes easier/harder, costs accepted, follow-up work>

## Alternatives considered
<options rejected and why>

## What would change this decision
<specific evidence or condition that should reopen this decision>
```

Keep IDs unique and sequential (`0001-<slug>.md`), keep the README index in sync, and ensure every `enforced_by` path resolves or is an explicit `manual:` check.
