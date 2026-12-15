# Structural Fitness Checks

Add checks to the repo's existing test suite or lint harness when one exists; do not create a parallel checker if a natural home already exists. Prefer structural assertions (links, IDs, required metadata/sections, path resolution) over matching exact prose, and keep existing contract-token checks.

## Minimum checks for `docs/decisions/`

- **README index:** every ADR file in `docs/decisions/` is listed in `README.md`, and every index link resolves to an existing file.
- **Unique IDs:** ADR IDs/filenames are unique and sequential; no duplicate `ADR NNNN` headers.
- **Required metadata:** each accepted ADR has `Status`, `Date`, `Supersedes`, `Superseded by`, `enforced_by`.
- **Required sections:** Context, Decision, Consequences, Alternatives considered, What would change this decision.
- **Supersession consistency:** if ADR A `Supersedes` B, then B `Superseded by` A (and status matches); `none` where no link exists.
- **`enforced_by` resolution:** each value is an existing repo-relative path/glob, or starts with `manual: ` and names a review check.
- **Template validity:** `0000-template.md` passes the same required-metadata/section checks (with placeholder statuses allowed).

## Docs checks

When the repo supports docs tooling (e.g. Documenter, Sphinx, MkDocs), ensure the docs build/checkdocs/doctest commands cover the new docs and fail on broken links or missing docstrings as the project already configures. Run them in verification rather than duplicating their behavior in tests.

## Keep it actionable

- One failing check should name the file and the missing/incorrect field or link.
- Cover behavior and structure, not exact wording; prose edits should not break tests.
- Run the new checks locally in Step 7 and report the command used.
