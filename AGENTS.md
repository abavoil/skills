# Agent guide for abavoil/skills

This repo holds agent skills. Write every skill the way `writing-for-agents` teaches: front-loaded pointers, leading words, positive phrasing, one home per rule, and checkable completion criteria.

## Adding or extending a skill

**Reuse first.** Before authoring or substantially extending a skill, search existing skills with `find-skills` (or `npx skills find "<capability>"`) and check [skills.sh](https://skills.sh). When an existing skill covers the capability, meets the `writing-for-agents` bar, and is license-compatible with this repo's CC BY-SA 4.0 license, install or adapt it and record the source and attribution in `.github/NOTICE.md` instead of duplicating it. Write a new skill only when no suitable existing one exists.

When writing or extending a skill:

- Place it at `<skill-name>/SKILL.md` with valid frontmatter: `name` plus a model-facing `description` whose leading words carry the trigger branches.
- Keep `SKILL.md` concise; put detailed tool snippets in `references/<topic>.md`, one hop away, and link each tool's primary docs.
- Audits report findings and propose fixes; edit code only when the user explicitly asks for fixes. State a checkable completion criterion and the output artifact.
- Link relevant [Modern Julia Workflows](https://modernjuliaworkflows.org/) pages as background reading; write independently and never copy their prose.
- Update `.github/README.md` with `skill-name` — [one line description] under relevant category.
- License contributions under CC BY-SA 4.0 (see `LICENSE`). Adapted third-party prose must be license-compatible and attributed in `.github/NOTICE.md`.

Before committing, verify `find . -name SKILL.md` lists every skill, frontmatter parses, no `.DS_Store` files are staged, and the commit leaves `git status` clean.
