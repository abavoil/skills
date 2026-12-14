# Memory and layout recipes

Measure allocations and runtime before and after each change in the same session. For deeper allocation diagnostics, invoke the `julia-inference-audit` skill (AllocCheck, JET).

## Preallocate outputs in hot loops

- Provide mutating `f!(out, args...)` methods that reuse a caller-supplied buffer; callers can also pass `SubArray` views.
- Use `.=` for in-place elementwise updates.

## Use views selectively for slices

- Slices (`A[1:5, :]`) allocate copies; `@views` or `view` creates a zero-copy `SubArray`.
- Use views for lightweight operations on slices; keep copies when performing many repeated operations on a small slice where contiguous memory aids cache locality and SIMD.

## Use `StaticArrays.jl` for small fixed-size arrays

If `StaticArrays` is available (or approved by the user) and array dimensions are fixed and small (`< 100` elements), `SVector` / `SMatrix` eliminate heap allocations, stay in registers, and unroll loops.

## Broadcast fusion and hoisting

- **Fuse elementwise chains ("more dots"):** use `@.` and `.=` (e.g. `y .= @. 3x^2 + 4x + 7x^3`) to eliminate intermediate temporary arrays.
- **Unfuse invariant sub-expressions ("fewer dots"):** in multidimensional broadcasts, a fused expression re-evaluates at every point of the combined axes (inspect with `Broadcast.combine_axes`). If an expensive component is constant along another axis, hoist or unfuse it:

```julia
# Slow: recomputes sqrt(d[i]) across every column j
x ./= sqrt.(d)

# Fast: computes sqrt.(d) once, then broadcasts division
x ./= identity(sqrt.(d))
# or: let s = sqrt.(d); x ./= s end
# or: x ./= map(sqrt, d)
```

## Access arrays in column-major order

Julia stores arrays column-major (`A[i, j]` and `A[i+1, j]` are adjacent). Put the first index in the innermost loop, or iterate with `eachindex(A)`:

```julia
for j in axes(A, 2)
    for i in axes(A, 1)
        s += A[i, j]
    end
end
```

## Tune multithreading and BLAS carefully

- When combining Julia threads (`Threads.@threads`) with BLAS/linear-algebra calls, avoid CPU oversubscription by tuning `BLAS.set_num_threads(...)`; restore the original thread count afterward so the persistent Kaimon session stays clean.
- For linear-algebra-bound workloads, benchmark alternative backends (`MKL.jl`, `AppleAccelerate.jl`) against default OpenBLAS when appropriate for the project.
- Wrap global thread-count or memory-layout experiments in `try ... finally` and remove temporary globals when done.

## Links

- [Julia manual — Memory management and arrays](https://docs.julialang.org/en/v1/manual/performance-tips/#Memory-management-and-arrays)
- [Modern Julia Workflows — Optimizing: Memory management](https://modernjuliaworkflows.org/optimizing/#memory-management)
- [Modern Julia Workflows — Optimizing: Parallelism](https://modernjuliaworkflows.org/optimizing/#parallelism)
- [Modern Julia Workflows — Optimizing: Efficient types](https://modernjuliaworkflows.org/optimizing/#efficient-types)
