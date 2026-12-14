# Resolution recipes

## Inspect the environment

Run these from a Julia REPL:

```julia
using Pkg
Pkg.status()                       # project packages + versions
Pkg.status(mode=PKGMODE_MANIFEST)  # full tree incl. transitive deps
Pkg.status(outdated=true)          # packages with newer versions available
Pkg.activate(".")                  # switch to local env
Pkg.project().compat               # show all compat entries
Pkg.dependencies()                 # full dep graph (Dict{UUID, PackageInfo})
```

Inspect the dependency graph programmatically:

```julia
deps = Pkg.dependencies()
for (uuid, dep) in deps
    println(dep.name, " v", dep.version, " is_direct=", dep.is_direct)
    for (ruuid, rvers) in dep.dependencies
        println("  -> ", deps[ruuid].name, " (", rvers, ")")
    end
end
```

Outside Julia, inspect the files directly:

```sh
cat Project.toml        # [deps], [compat]
cat Manifest.toml       # exact versions of all transitive deps
```

[PkgDependency.jl](https://github.com/peng1999/PkgDependency.jl) can visualize an environment's dependency graph.

## Update, remove, resolve

```julia-repl
pkg> up                  # update all packages
pkg> up A                # update only A and its dependencies
pkg> rm B                # remove an unused or blocking direct dependency
pkg> resolve             # fix a stale Manifest against Project.toml
```

The same operations are available from Julia as `Pkg.update()`, `Pkg.update("A")`, `Pkg.rm("B")`, and `Pkg.resolve()`.

## Fix compat bounds

Relax an overly strict `[compat]` entry in a project or package you control:

```julia-repl
pkg> compat D = "0.1, 0.2"       # allow both v0.1.x and v0.2.x
pkg> compat D = "0.1, 0.2, 0.3"  # wider range
pkg> resolve                     # check satisfiability
```

You can also edit `Project.toml` directly:

```toml
[compat]
D = "0.1, 0.2"
```

Then run `pkg> resolve`. Widen only to versions you are willing to support, and keep bounds meaningful: use `]compat` to initialize them, let dependency automation such as Dependabot's Julia updates monitor new releases, and test lower bounds with `julia-downgrade-compat`. For upstream packages you do not control, report the outdated compat bound in an issue rather than editing a dependency's source.

## Pin a working version

When you cannot upgrade yet and need the environment stable:

```julia-repl
pkg> pin D@0.1.0
```

Remove the pin later with `pkg> free D`. For an unregistered or git dependency pinned to a moving branch, use `pkg> free D` or pin to a specific commit.

## Use a dedicated environment

A common cause is a crowded default `@v1.x` environment. Create a project-local environment instead:

```julia-repl
pkg> activate .
pkg> add A
```

Or start Julia inside it with `julia --project=.`. The environment is stored in that folder's `Project.toml` and `Manifest.toml`. Keep `@v1.x` light for interactive tools; use a separate playground environment with `dev` when working on local packages or needing extra interactive dependencies:

```julia
using Revise, Pkg
Pkg.activate("./MyPlayground")
Pkg.develop(path="./MyPackage")
```

Shared or [stacked environments](https://docs.julialang.org/en/v1/manual/code-loading/#Environment-stacks) can hold interactive-only tools. See Pkg's [Working with environments](https://pkgdocs.julialang.org/dev/environments/).

## Common patterns

| Pattern | Symptom | Fix |
|---------|---------|-----|
| Stale Manifest | Conflict after `git pull` changed `Project.toml` | `pkg> resolve` |
| Overly strict compat | Package pins `Foo = "0.1"` but needs 0.2 features | Loosen compat in `Project.toml` |
| Transitive clash | Two deps require incompatible versions of a third | Remove one dep, or use env isolation |
| Julia compat bound | `restricted by julia compatibility requirements` | Upgrade Julia or downgrade the package |
| Stale explicit dep | You `add`ed a package long ago and forgot it | `pkg> rm <package>` |
| Unregistered / git dep | `add` by URL pins to a branch that changed | `pkg> free <package>` or pin to a commit |
| Crowded global env | Conflicts appear after installing unrelated tools | Keep `@v1.x` light; activate a project environment |
| Temporary unblock | Need a known-good set while upstream catches up | `pkg> pin <package>@<version>`, report upstream |

## Tool links

- Pkg docs: [Interpreting and resolving version conflicts](https://pkgdocs.julialang.org/dev/managing-packages/#conflicts-1)
- Pkg docs: [Fixing conflicts via compat](https://pkgdocs.julialang.org/dev/compatibility/#Fixing-conflicts)
- Pkg docs: [Working with environments](https://pkgdocs.julialang.org/dev/environments/)
- Pkg docs: [API Reference](https://pkgdocs.julialang.org/dev/api/) (`Pkg.dependencies`, `Pkg.status`, etc.)
- Julia Discourse guide: [How to handle Unsatisfiable requirements](https://discourse.julialang.org/t/a-guide-how-to-handle-error-unsatisfiable-requirements-detected/43406)
- GitHub PR #1798: [Docs for interpreting "Unsatisfiable requirement"](https://github.com/JuliaLang/Pkg.jl/pull/1798)
- Background: [Modern Julia Workflows — Environments](https://modernjuliaworkflows.org/writing/#environments), [Local packages](https://modernjuliaworkflows.org/writing/#local-packages), [Development workflow](https://modernjuliaworkflows.org/writing/#development-workflow)
- Background: [Modern Julia Workflows — Versions and registration](https://modernjuliaworkflows.org/sharing/#versions-and-registration)
