---
name: julia-pkg-debug
description: Debug Julia package resolution errors ("Unsatisfiable requirements detected"). Use when Julia's package manager fails during add, resolve, up, or instantiate with version conflicts, or when user mentions Pkg conflicts, resolver errors, incompatible requirements, or dependency resolution failures. Covers reading the conflict tree, diagnosing root causes, and applying fixes.
---

# Julia Pkg Debug: Version Conflicts

## Quick start

When you see `ERROR: Unsatisfiable requirements detected`, the error message is a **tree** of constraints. The key is reading it bottom-up:

```
Unsatisfiable requirements detected for package D [...]:
 D [...] log:
 ├─possible versions are: [0.1.0, 0.2.0-0.2.1] or uninstalled
 ├─restricted by compatibility requirements with B [...] to versions: 0.1.0
 │ └─B [...] log:
 │   ├─possible versions are: 1.0.0 or uninstalled
 │   └─restricted to versions * by an explicit requirement, leaving only versions 1.0.0
 └─restricted by compatibility requirements with C [...] to versions: 0.2.0 — no versions left
   └─C [...] log:
     ├─possible versions are: [0.1.0-0.1.1, 0.2.0] or uninstalled
     └─restricted by compatibility requirements with A [...] to versions: 0.2.0
       └─A [...] log:
         ├─possible versions are: 1.0.0 or uninstalled
         └─restricted to versions * by an explicit requirement, leaving only versions 1.0.0
```

1. Find the package whose line ends in **`— no versions left`** — that is the direct conflict. Here, `D` has two incompatible requirements: `B` requires `D v0.1.0`, `C` requires `D v0.2.0`.
2. Trace each branch up to see which explicit packages (`A`, `B`) pull in each requirement.
3. One of those must be removed, updated, or have its compat bounds adjusted.

## Workflows

### 1. Diagnose the conflict

Run these from a Julia REPL:

```julia
using Pkg
Pkg.status()              # see what's installed and outdated
Pkg.status(mode=PKGMODE_MANIFEST)  # full transitive dependency tree
```

To inspect the dependency graph programmatically:

```julia
deps = Pkg.dependencies()
for (uuid, dep) in deps
    println(dep.name, " v", dep.version, " is_direct=", dep.is_direct)
    for (ruuid, rvers) in dep.dependencies
        println("  -> ", deps[ruuid].name, " (", rvers, ")")
    end
end
```

### 2. Quick fixes (try in order)

| Step | Command | When |
|------|---------|------|
| Update all | `pkg> up` | Newer compatible versions may exist |
| Update a specific package | `pkg> up A` | Only upgrade A and its deps |
| Remove unused | `pkg> rm B` | If B is a stale dependency |
| Reset to resolved | `pkg> resolve` | Fix a stale Manifest |
| Isolate the project | Use a dedicated env | Default `@v1.x` should be minimal |

### 3. Fix compat bounds

If a package's `[compat]` entries are too strict, relax them:

```julia
# In Project.toml or via Pkg REPL:
pkg> compat D = "0.1, 0.2"   # allow both v0.1.x and v0.2.x
# or allow a wider range:
pkg> compat D = "0.1, 0.2, 0.3"
```

Then run `pkg> resolve` to check if the new bounds are satisfiable.

### 4. Pin a working version

If you cannot upgrade but need the environment to stay stable:

```julia
pkg> pin D@0.1.0
```

To remove the pin later: `pkg> free D`.

### 5. Use a dedicated environment

A common cause: too many packages in the default `@v1.x` environment. Create a project-specific env:

```julia
# In the project directory:
pkg> activate .
pkg> add A
```

See [Pkg Environments docs](https://pkgdocs.julialang.org/dev/environments/).

## Reading the conflict tree — reference

Every error message is a tree. Here is how to read each part:

| Phrase | Meaning |
|--------|---------|
| `possible versions are: 0.1.0-0.2.0 or uninstalled` | All versions that exist in the registry for this package |
| `restricted by compatibility requirements with X` | Package X constrains this package's version via its `[compat]` section |
| `restricted to versions *` | No compatibility constraint (any version allowed) |
| `by an explicit requirement` | You explicitly `add`ed this package (or put it in `[deps]`) |
| `— no versions left` | **Root cause** — the intersection of all constraints is empty |
| `leaving only versions: ...` | After applying a constraint, this subset remains |

### Trace the tree

```
Unsatisfiable requirements detected for package Adapt [...]   ← the package that can't be satisfied
 Adapt [...] log:
 ├─possible versions are: 0.3.0-3.3.3 or uninstalled
 ├─restricted by compatibility requirements with CUDA [...] to versions: 1.0.0-3.3.3
 │ └─CUDA [...] log:
 │   └─restricted by compatibility requirements with LLVM [...] to versions: 3.3.3-3.11.0
 │     └─LLVM [...] log:
 │       └─restricted by julia compatibility requirements to versions: 4.0.0-4.14.0
 └─restricted by compatibility requirements with Flux [...] to versions: 0.3.0-1.1.0 — no versions left
   └─Flux [...] log:
     └─restricted by compatibility requirements with ONNX [...] to versions: 0.4.1-0.11.6
       └─ONNX [...] log:
         └─restricted to versions * by ProtoSyn [...]
```

- **Leaf packages** (CUDA, Flux) each restrict `Adapt` to different ranges.
- `Adapt` ends up with `— no versions left` because `CUDA` needs Adapt `≥ 3.3.3` but `Flux` needs `≤ 1.1.0`.
- **Fix options**: upgrade ONNX (which would allow a newer Flux that supports modern Adapt), or remove ProtoSyn's dependency that pulls in ONNX.

## Environment inspection commands

```julia
Pkg.status()                    # project packages + versions
Pkg.status(mode=PKGMODE_MANIFEST)  # full tree incl. transitive deps
Pkg.status(outdated=true)       # packages with newer versions available
Pkg.activate(".")               # switch to local env
Pkg.project().compat            # show all compat entries
Pkg.dependencies()              # full dep graph (Dict{UUID, PackageInfo})
```

```julia-repl
# Outside Julia, inspect files directly:
cat Project.toml        # [deps], [compat]
cat Manifest.toml       # exact versions of all transitive deps
```

## Common patterns

| Pattern | Symptom | Fix |
|---------|---------|-----|
| Stale Manifest | Conflict after `git pull` changed `Project.toml` | `pkg> resolve` |
| Overly strict compat | Package pins `Foo = "0.1"` but needs `0.2` features | Loosen compat in `Project.toml` |
| Transitive clash | Two deps require incompatible versions of a third | Remove one dep, or use env isolation |
| Julia compat bound | `restricted by julia compatibility requirements` | Upgrade Julia or downgrade the package |
| Stale explicit dep | You `add`ed a package long ago and forgot it | `pkg> rm <package>` |
| Unregistered / git dep | `add` by URL pins to a branch that changed | `pkg> free <package>` or pin to commit |

## Resolution strategies checklist

- [ ] Run `pkg> up` to check for newer compatible releases
- [ ] Remove unused packages: `pkg> rm <unused>`
- [ ] Check if Julia version is the blocker — upgrade if feasible
- [ ] Loosen `[compat]` entries on packages you control
- [ ] Use a dedicated project environment instead of `@v1.x`
- [ ] Pin a known-good version as temporary workaround
- [ ] Use `Pkg.dependencies()` to visualize the full dep graph
- [ ] File an issue with upstream packages that have outdated compat

## References

- Pkg docs: [Interpreting and resolving version conflicts](https://pkgdocs.julialang.org/dev/managing-packages/#conflicts-1)
- Pkg docs: [Fixing conflicts via compat](https://pkgdocs.julialang.org/dev/compatibility/#Fixing-conflicts)
- Pkg docs: [Working with environments](https://pkgdocs.julialang.org/dev/environments/)
- Pkg docs: [API Reference](https://pkgdocs.julialang.org/dev/api/) (`Pkg.dependencies`, `Pkg.status`, etc.)
- Julia Discourse guide: [How to handle Unsatisfiable requirements](https://discourse.julialang.org/t/a-guide-how-to-handle-error-unsatisfiable-requirements-detected/43406)
- GitHub PR #1798: [Docs for interpreting "Unsatisfiable requirement"](https://github.com/JuliaLang/Pkg.jl/pull/1798)
