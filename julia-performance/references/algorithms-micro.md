# Algorithmic and micro-optimization recipes

Verify before/after in the **same** session via `@btime`/`@allocated`; cross-process runs add noise. Apply changes only after the hotspot is measured.

## Parsing, dense structures, and algorithmic reductions

- **Zero-copy parsing:** use `SubString` and `codeunits` instead of copying lines; replace `parse(Int, s)` with an in-place digit loop for known formats, and prefer 256-entry byte lookup tables over repeated `findfirst`/`mod`.
- **Pre-sized and dense structures:** call `sizehint!` when growing vectors from a size estimate. Index dense small-integer keys with a `Vector` bucket; reserve `Dict` for sparse keys or coordinate compression.
- **Reduce algorithmic work:** use single-pass top-*k* selection instead of sorting everything; replace per-index `%` or per-pair scratch allocations/bitsets with strided residue walks or symmetry/parity pruning.
- **Temporary access probe:** tally per-item reads/writes in a temporary counter array to expose redundant work, then remove the probe before finishing.

## Micro-optimizations

1. **Fix deprecation warnings.** Run tests (and `lint_package` if enabled) to catch deprecations, which add warning overhead and slow fallbacks.
2. **Avoid unnecessary string allocation in I/O and logging.**
   - Write `println(io, a, " ", b)` instead of `println(io, "$a $b")`.
   - Defer string materialization (`lazy"..."`) when log or error strings may never be consumed.
3. **Batch parallel/network I/O.** Group fine-grained remote transfers or RPCs into larger batches.
4. **Use mutable arithmetic buffers.** For heavy arithmetic on `BigInt`, `BigFloat`, or polynomials, consider `MutableArithmetics.jl` to reuse buffers in place.
5. **Subnormal floats.** If floating-point kernels stall on subnormals and strict IEEE subnormal precision is not required, test `set_zero_subnormals(true)`, restoring the previous setting when done in the persistent session.

## Verified annotations (last resort)

Apply only after profiling and verifying safety:

- `@inbounds` when loop indices are proven within `axes(A)`.
- `@fastmath` only when NaN/Inf/associativity changes are mathematically valid.
- `@simd` only when the loop is proven hot, independent across iterations, and numerically verified.
- `@inline` / `@noinline` only when IR inspection confirms suboptimal inlining.

## Links

- [Julia manual — Performance tips](https://docs.julialang.org/en/v1/manual/performance-tips/)
- [Modern Julia Workflows — Optimizing: Principles](https://modernjuliaworkflows.org/optimizing/#principles)
- [Modern Julia Workflows — Optimizing: Measurements](https://modernjuliaworkflows.org/optimizing/#measurements)
