# Compile-latency measurement recipes

Keep logs in a scratch directory outside the repo. Build one reusable temp environment so every sample starts fresh without touching tracked manifests.

```sh
PKG="$PWD"
ENV=/Users/abavoil/.config/opencode/tmp/compile-audit-env
OUT=/Users/abavoil/.config/opencode/tmp/compile-audit
rm -rf "$ENV" "$OUT" && mkdir -p "$OUT"
julia --startup-file=no -e '
using Pkg
Pkg.activate(ARGS[1])
Pkg.develop(path=ARGS[2])
Pkg.instantiate()
Pkg.add(["SnoopCompile", "SnoopCompileCore", "PrecompileTools"])
' "$ENV" "$PKG"
```

## Fresh-process load time and TTFX

```sh
for i in 1 2 3; do
  julia --startup-file=no --project="$ENV" -e '@time using MyPkg' > "$OUT/load_$i.log" 2>&1
done
```

Create `$OUT/ttfx.jl` with a representative workload from docs or tests:

```julia
using MyPkg
work() = MyPkg.main_entry(typical_args...)  # replace with real call
@time work()   # first call: compile/TTFX
@time work()   # steady state
```

Run each in its own process and keep the full output:

```sh
for i in 1 2 3; do
  julia --startup-file=no --project="$ENV" "$OUT/ttfx.jl" > "$OUT/ttfx_$i.log" 2>&1
done
```

## Import timing

```sh
julia --startup-file=no --project="$ENV" -e 'Base.@time_imports using MyPkg'
```

## Trace runtime compilation

```sh
julia --startup-file=no --project="$ENV" --trace-compile="$OUT/trace_load.jl" -e 'using MyPkg' > "$OUT/trace_load.log" 2>&1
julia --startup-file=no --project="$ENV" --trace-compile="$OUT/trace_ttfx.jl" "$OUT/ttfx.jl" > "$OUT/trace_ttfx.log" 2>&1
wc -l "$OUT/trace_load.jl" "$OUT/trace_ttfx.jl"
```

Inspect calls that appear in `trace_ttfx.jl` but not in `trace_load.jl`; those are workload paths compiled at first use.

## Method invalidations

```julia
using SnoopCompileCore
invs = @snoop_invalidations using MyPkg   # @snoopr also works in this setup

using SnoopCompile
println("unique invalidations: ", length(SnoopCompile.uinvalidated(invs)))
trees = invalidation_trees(invs)
for tree in sort(trees; by=SnoopCompile.countchildren, rev=true)[1:min(end, 10)]
    println(tree)
end
```

Run in a fresh process; loading SnoopCompile before the snoop macro changes what is captured. Note that `uinvalidated`/`countchildren` are SnoopCompile helpers and may differ by version.

## PrecompileTools coverage probe

```sh
rg -n '@setup_workload|@compile_workload|__init__' src
```

Candidate workload shape to recommend (do not add without user request):

```julia
using PrecompileTools: @setup_workload, @compile_workload

@setup_workload begin
    x = build_typical_input()
    @compile_workload begin
        my_entry_point(x)
    end
end
```
