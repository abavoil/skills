# AI-RICE Calibration Anchors (Avoid Score Drift)

Use these reference points from this repo to keep scores comparable across triage passes.

| Reference Type | I | C | R | E | Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Cosmetic formatting tweak in existing example | `1` | `1.0` | `1.0` | `1` | `P1.0` |
| Add missing test/validation using existing `TOML` pattern | `3` | `1.0` | `1.0` | `2` | `P1.5` |
| Core verification fix on `tune!` using existing `examples/` | `5` | `0.8` | `1.0` | `2` | `P2.0` |

The scores follow the formula and discrete rubric in [`../SKILL.md`](../SKILL.md).

## AlgoDAG examples from the original rubric

Use these as illustrative anchors when scoring AlgoDAG issues:

- Impact `4`: major reliability, performance, or capability upgrade on core `tune!` / solver paths.
- Confidence `1.0`: pattern already exists in the repo (`Graphs`, `Chairmarks`, `TOML`) with direct precedent files cited.
- Confidence `0.5`: cross-file plumbing such as storing `dag` on `TuneResult`.
- Confidence `0.2`: exploratory/research such as a generic Pareto solver or interactive DAG UI.
- Data Readiness `1.0`: inputs, baseline, or fixtures exist under `examples/` or `test/`.
- Effort `3`: benchmark-heavy `tune!` / `Chairmarks` / docs-rendering work.
