# Test-suite audit recipes

Run the suite from a clean environment:

```sh
julia --project=. -e 'using Pkg; Pkg.test()'
```

Watch `git status` after the run; if tests write into the tree, rerun in a scratch worktree:

```sh
SCRATCH=/Users/abavoil/.config/opencode/tmp/test-audit
rm -rf "$SCRATCH"
git worktree prune
git worktree add --detach "$SCRATCH" HEAD
cd "$SCRATCH"
```

## Skipped, broken, and conditional tests

```sh
rg -n '@test_(skip|broken)|@test_logs|@test_nowarn' test
rg -n 'Sys\.is|VERSION|@static if' test
```

## Test dependency checks

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
Pkg.add("Aqua")
using Aqua, MyPkg

Aqua.test_project_extras(MyPkg)
Aqua.test_deps_compat(MyPkg)
```

## Coverage in a scratch worktree

```sh
cd "$SCRATCH"
julia --project=. -e 'using Pkg; Pkg.test(; coverage=true)'
find src -name '*.cov' -maxdepth 3 -print
# Inspect uncovered lines: DA:<line>,<count> with count 0
rg -n '^DA:[0-9]+,0$' src -g '*.cov' | head -50
```

Remove the scratch worktree when done (`git worktree remove --force "$SCRATCH"` from the package repo).

## API-versus-test sweep

```sh
rg -n '^export |^public ' src
rg -n '@testset|@test ' test
```

For slow/flaky evidence, run the suite twice or rerun a suspect testset file; report only failures or concrete timing/source evidence.
