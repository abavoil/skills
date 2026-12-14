# Dependency and compat audit recipes

## Inventory and compat coverage (read-only TOML parsing)

```julia
using TOML

p = TOML.parsefile("Project.toml")
deps = keys(get(p, "deps", Dict{String,Any}()))
weak = keys(get(p, "weakdeps", Dict{String,Any}()))
compat = keys(get(p, "compat", Dict{String,Any}()))
println("julia compat: ", get(get(p, "compat", Dict()), "julia", "MISSING"))
println("missing compat: ", sort!(collect(setdiff(union(deps, weak), compat))))
println("compat without dep: ", sort!(collect(setdiff(compat, union(deps, weak, ["julia"])))))
println("extensions: ", get(p, "extensions", Dict()))
```

Repeat for `test/Project.toml`, `docs/Project.toml`, and `lib/*/Project.toml`.

## Read-only Pkg status

```sh
julia --project=. -e 'using Pkg; Pkg.status()'
julia --project=test -e 'using Pkg; Pkg.status()' 2>/dev/null || true
```

Avoid `Pkg.update()`, `Pkg.resolve()`, `Pkg.add()`, and `Pkg.instantiate()` inside the package environment during an audit; use temp environments for tools.

## Aqua dependency checks

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
Pkg.add("Aqua")
using Aqua, MyPkg

Aqua.test_deps_compat(MyPkg)
Aqua.test_stale_deps(MyPkg)
Aqua.test_project_extras(MyPkg)
```

## CI, compat, and automation scans

```sh
git ls-files '*Project.toml' '*Manifest.toml' '.github/workflows/*' '.github/dependabot.yml'
rg -n 'julia-version|julia_version|downgrade|compat|dependabot' .github/workflows .github/dependabot.yml 2>/dev/null
rg -n 'CompatHelper' .github README.md CONTRIBUTING.md 2>/dev/null
rg -n 'VERSION' src ext
```

Expected Dependabot shape for Julia updates (compare with current docs before recommending):

```yaml
version: 2
updates:
  - package-ecosystem: "julia"
    directory: "/"
    schedule:
      interval: "weekly"
```

Note: Dependabot's Julia support may not handle custom registries; say so when a package uses one. CompatHelper workflows are legacy because CompatHelper is retired.
