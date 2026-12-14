# Aqua and ExplicitImports recipes

Run from the package root. A temp environment keeps `Project.toml` and `Manifest.toml` untouched.

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
Pkg.add("Aqua")
using Aqua, MyPkg

Aqua.test_all(MyPkg)
```

Rerun a failing check for detail:

```julia
Aqua.test_ambiguities(MyPkg)
Aqua.test_undefined_exports(MyPkg)
Aqua.test_unbound_args(MyPkg)
Aqua.test_stale_deps(MyPkg)
Aqua.test_piracies(MyPkg)
Aqua.test_deps_compat(MyPkg)
Aqua.test_project_extras(MyPkg)
Aqua.test_persistent_tasks(MyPkg)
```

`Aqua.test_all(MyPkg; somecheck=false)` disables a check; record anything you disabled.

ExplicitImports:

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
Pkg.add(["ExplicitImports", "Test"])
using ExplicitImports, MyPkg, Test

check_no_implicit_imports(MyPkg)
check_no_stale_explicit_imports(MyPkg)
# Additional checks when relevant:
# check_all_explicit_imports_are_public(MyPkg)
# check_all_explicit_imports_via_owners(MyPkg)
# check_all_qualified_accesses_are_public(MyPkg)
# check_all_qualified_accesses_via_owners(MyPkg)
# check_no_self_qualified_accesses(MyPkg)

@testset "ExplicitImports" begin
    test_explicit_imports(MyPkg)
end
```

Cross-module ambiguity check:

```julia
using Test, MyPkg
Test.detect_ambiguities(MyPkg; recursive=true)
```
