# AirspeedVelocity recipes

## Required benchmark file

`benchmark/benchmarks.jl` must define a `BenchmarkGroup` named `SUITE`, for example:

```julia
using BenchmarkTools

const SUITE = BenchmarkGroup()

SUITE["core"]["sum"] = @benchmarkable sum($xs) setup = (xs = rand(100))
SUITE["core"]["entry"] = @benchmarkable my_entry($x) setup = (x = build_input())
```

Interpolate benchmark inputs (`$x`), not bare globals; `setup` builds inputs outside the timed region.

## Install the CLI once

```sh
julia -e 'using Pkg; Pkg.activate(; temp=true); Pkg.add("AirspeedVelocity"); Pkg.build("AirspeedVelocity")'
export PATH="$HOME/.julia/bin:$PATH"
```

## Compare revisions

```sh
SCRATCH=/Users/abavoil/.config/opencode/tmp/bench-audit
mkdir -p "$SCRATCH"

# From the repo root; results go to scratch, not the tracked tree.
benchpkg --rev=main,HEAD --bench-on=main --output-dir="$SCRATCH"
benchpkgtable --input-dir="$SCRATCH" --rev=main,HEAD --ratio --mode=time,memory

# Filter and tune specific benchmarks; include a dirty worktree if needed.
benchpkg --rev=v0.1.0,dirty --bench-on=v0.1.0 \
  --filter=core/sum --tune --output-dir="$SCRATCH"
```

CLI flags worth checking: `--bench-on` (script revision), `--filter` (comma-separated benchmark paths), `--tune`, `--nsamples-load-time` (default 5), `--output-dir`, `--exeflags`, `--add` (extra packages).

CI equivalent uses `MilesCranmer/AirspeedVelocity.jl@action-v1` with `with:` inputs such as `rev`, `bench-on`, `filter`, `tune`, `mode`, `job-summary`; read the workflow file rather than editing it.
