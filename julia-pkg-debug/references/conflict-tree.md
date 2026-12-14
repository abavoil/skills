# Conflict tree reference

## Anatomy

Every resolver failure prints a tree rooted at the package it could not satisfy. Each node carries the package identity and a `log:` listing the versions that exist in the registry and every restriction applied to them. A restriction branch includes the log of the package that imposed it, which is how one conflict can be traced through several dependency layers back to your project.

Read bottom-up from the package marked `— no versions left`, following each restriction branch to its source: an explicit requirement in your project, a dependency's `[compat]` entry, or an implicit constraint such as the active Julia version.

## Phrase meanings

| Phrase | Meaning |
|--------|---------|
| `possible versions are: 0.1.0-0.2.0 or uninstalled` | All versions that exist in the registry for this package |
| `restricted by compatibility requirements with X` | Package X constrains this package's version via its `[compat]` section |
| `restricted to versions *` | No compatibility constraint (any version allowed) |
| `by an explicit requirement` | You explicitly `add`ed this package (or put it in `[deps]`) |
| `restricted by julia compatibility requirements` | The active Julia version conflicts with this package's Julia compat bound |
| `leaving only versions: ...` | After applying a constraint, this subset remains |
| `— no versions left` | **Root cause** — the intersection of all constraints is empty |

## Sample trace: direct conflict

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

- `D` ends in `— no versions left`: `B` requires `D v0.1.0`, while `C` requires `D v0.2.0`.
- Tracing each branch up shows `B` is an explicit requirement and `C` is pulled in by explicit package `A`.
- Fix options: upgrade/remove `B` or `A`, or relax the compat bound on `D` in a package you control.

## Sample trace: deeper transitive clash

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

- Leaf packages `CUDA` and `Flux` restrict `Adapt` to different ranges.
- `Adapt` ends in `— no versions left` because `CUDA` needs Adapt `≥ 3.3.3` while `Flux` needs `≤ 1.1.0`.
- The `LLVM` branch bottoms out at the Julia compat bound, narrowing which Adapt versions the CUDA path can use.
- Fix options: upgrade ONNX (which allows a newer Flux that supports modern Adapt), or remove ProtoSyn's dependency that pulls in ONNX.

## What to look for

- The node ending in `— no versions left` names the package whose constraints conflict.
- Branches ending in `by an explicit requirement` are packages you can update, remove, or relax directly.
- Branches ending in `restricted by julia compatibility requirements` point to a Julia version mismatch rather than a compat clash between packages.
- If an explicit requirement is not one you remember adding, check `Project.toml` `[deps]` and remove it with `pkg> rm` (see `resolution-recipes.md`).
