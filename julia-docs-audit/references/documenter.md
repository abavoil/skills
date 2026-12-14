# Documenter audit recipes

Run builds in a scratch copy so tracked files stay read-only:

```sh
SCRATCH=~/.config/opencode/tmp/docs-audit
rm -rf "$SCRATCH"
git worktree prune
git worktree add --detach "$SCRATCH" HEAD
cd "$SCRATCH"
# Use the docs job command from .github/workflows/*.yml, typically:
# julia --project=docs -e 'using Pkg; Pkg.develop(PackageSpec(path=pwd())); Pkg.instantiate(); include("docs/make.jl")'
```

Generate outputs under the scratch copy; remove the worktree when finished with `git worktree remove --force "$SCRATCH"`.

Doctests only (temp environment):

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
# Add the docs environment dependencies, at least Documenter:
Pkg.add("Documenter")
using MyPkg, Documenter, Test

@testset "Doctests" begin
    Documenter.doctest(MyPkg; manual=true, fix=false)
end
```

Strict check driver (inside the scratch copy, from repo root; adjust `source`/`root` to the project layout):

```julia
using Documenter, MyPkg

makedocs(;
    root=joinpath(@__DIR__, "."),
    source="docs/src",
    build=joinpath(@__DIR__, "docs", "build-audit"),
    modules=[MyPkg],
    checkdocs=:exports,   # or :public when public symbols are used
    doctest=true,
    linkcheck=true,
    warnonly=false,
)
```

Drift and deprecation scans:

```sh
git log --oneline "$(git describe --tags --abbrev=0 2>/dev/null || git rev-list --max-parents=0 HEAD)..HEAD"
rg -n '@deprecate|deprecated|@docs|autodocs' src ext docs/src
rg -n 'jldoctest|julia>' docs/src src
```
