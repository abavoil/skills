---
name: julia-performance
description: Optimize Julia code for execution speed, minimal heap allocations, type stability, and low latency/precompilation time using Kaimon MCP tools. Use ONLY when explicitly asked to benchmark, profile, speed up, or fix allocations, type instability, or TTFX latency in Julia code.
---

# Julia Performance Optimization (Kaimon MCP)

Optimize Julia code systematically using Kaimon's runtime tools: measure first, eliminate type instabilities and unexpected heap allocations, align memory/array layouts, and keep compile-time overhead bounded.

Reference manual: https://docs.julialang.org/en/v1/manual/performance-tips/

## Non-Negotiable Guardrails

1. **Preserve correctness first.** Run `run_tests` before optimizing and re-run it after every optimization step.
2. **Never benchmark the compilation run.** The first call includes JIT compilation. Measure warm execution inside a function, or use `BenchmarkTools` if already available in the environment.
3. **Treat unexpected heap allocations as a red flag.** Stack/register immutables (numbers except `BigInt`/`BigFloat`, tuples, immutable structs) are cheap; heap allocations (`Array`, `Dict`, `String`, mutable structs, boxed/type-unstable values) usually indicate type instability or avoidable temporaries.
4. **Apply unsafe annotations last.** Only use `@inbounds`, `@fastmath`, or `@simd` after profiling proves the loop is hot and bounds/floating-point invariants are verified.
5. **Respect the environment and live sessions:**
   - Do **not** call `pkg_add` to add `BenchmarkTools`, `JET`, `StaticArrays`, or `PrecompileTools` without user approval—check `investigate_environment` first and fall back to stdlib tools (`@time`, `@allocated`, `Profile`, `InteractiveUtils`) when extra packages aren't installed.
   - Check before calling `manage_repl` to restart a session if it may be a user-attached `KaimonGate` application process.

---

## Kaimon Tool Routing & Persistent Session Rules

1. **Know which Kaimon tools are default vs. gated:**
   - **Default tools to leverage:**
     - `investigate_environment` — check active environment, Julia version (1.12+), and available packages.
     - `search_code`, `grep_code`, `goto_definition` — locate hot functions, globals, and struct definitions.
     - `type_info`, `search_methods` — inspect struct fields, concreteness, and method tables directly.
     - `ex` — run microbenchmarks, `@code_warntype`, `Base.specializations`, and `Profile` inside a REPL session.
     - `run_tests` — verify correctness (use pattern filtering for fast inner loops; `stress_test` for concurrent/load regressions).
     - `manage_repl` — restart a managed REPL after modifying `struct` layouts or `const` bindings (since `Revise` cannot redefine loaded structs).
     - `tool_help` — inspect exact tool parameters if needed.
   - **Gated tools (off by default unless enabled in `.kaimon/tools.json`):**
     - `profile_code`, `code_typed`, `code_lowered`, `macro_expand`, `lint_package`.
     - Use `profile_code` and `code_typed` when available in your tool list; otherwise fall back to `Profile` / `@code_typed` / `@code_warntype` via `ex`.
2. **Use headless, plain-text diagnostics only:**
   - Never call GUI tools like `ProfileView`. Use `profile_code` (if enabled) or `Profile.print(; format=:flat, sortedby=:count)` via `ex`.
   - Do not rely on `@code_warntype` terminal colors (MCP text output may strip ANSI colors). Read inferred types explicitly (`::Any`, `::Union{...}`, `isconcretetype`).
3. **Keep the persistent REPL clean & bounded:**
   - Evaluate ad-hoc benchmarks inside a `let` block or scratch module rather than creating untyped globals in `Main`.
   - End setup statements creating large arrays with `;` so huge displays don't flood context.
   - Keep benchmark budgets short (`@btime f($x)` or `@benchmark f($x) seconds=1`) to prevent MCP timeouts.
   - Restore temporary global changes (`BLAS.set_num_threads`, `set_zero_subnormals`) in `try ... finally` blocks.
4. **Separate warm REPL work from cold CLI measurements:**
   - Run warm benchmarks, type inspection, and `Profile` inside Kaimon (`ex` / `profile_code`).
   - Run a fresh `julia --project=.` CLI subprocess for cold TTFX/package-load timing, `--trace-compile=stderr`, and `julia --track-allocation=user` (`*.mem` line-by-line allocation tracking).

---

## Diagnostic & Optimization Workflow

Work through these steps in order—early steps deliver the largest speedups with the least complexity.

### Step 1: Establish Baseline & Locate Bottlenecks

1. **Check available tools** with `investigate_environment` and verify passing baseline tests with `run_tests`.
2. **Measure runtime and allocations via `ex`:**
   - Always call `@time` / `@allocated` inside a wrapper function (never on bare top-level globals) and discard the first compilation run.
   - If `BenchmarkTools` is available, use `@btime f($arg)` (interpolating arguments).
3. **Find where time and memory go:**
   - **CPU hotspots:** Use `profile_code` if enabled in `.kaimon/tools.json`, otherwise run `using Profile; Profile.clear(); @profile ...; Profile.print(; format=:flat, sortedby=:count)` via `ex`.
   - **Line-level allocations:** In a fresh subprocess, run `julia --project=. --track-allocation=user` (warm up once, `Profile.clear_malloc_data()`, run target workload, exit) and inspect `*.mem` files.
   - **Static inference checks:** Use `JET.@report_opt` if `JET` is installed; otherwise inspect `code_typed` (if enabled) or `@code_warntype` via `ex`.

### Step 2: Fix Scope & Function Structure

1. **Move hot code into functions.** Never benchmark or run tight loops at top-level/global scope.
2. **Eliminate untyped globals:**
   - Prefer passing values as function arguments.
   - Mark unchanging globals as `const`.
   - If a mutable global must exist, annotate its concrete type (`global x::Vector{Float64} = ...`) or annotate at the point of use (`x::Vector{Float64}`).
3. **Split `isa` branches into multiple methods.**
   - Replace `if isa(x, Vector) ... elseif isa(x, Matrix) ... end` with separate method definitions (`mynorm(x::Vector) = ...`, `mynorm(A::Matrix) = ...`) so Julia dispatches directly and inlines cleanly.

### Step 3: Achieve Type Stability & Clean Inference

Inspect candidate structs and methods using `type_info`, `search_methods`, `code_typed` (if enabled), or `@code_warntype` via `ex`. Look for:
- Return or SSA types containing `Any` or `Union{...}` (especially `Union{Float64, Int64}` or `Union{..., Nothing/Missing}`).
- `getindex(...)::Any` (untyped container access).
- `getfield(...)::Array{T, N} where N` (under-parameterized struct fields).

Apply these fixes:

1. **Keep return types and local variables type-stable:**
   - Use `zero(x)`, `oneunit(x)`, or `oftype(x, y)` instead of literal `0` or `1`:
     ```julia
     pos(x) = x < 0 ? zero(x) : x
     ```
   - Never change a local variable's type inside a function or loop. Initialize with the final type (`x = 1.0`, `x = oneunit(Float64)`, `x::Float64 = 1`) or peel off the first iteration:
     ```julia
     # Bad: x starts as Int, then holds Float64
     x = 1; for i in 1:10; x /= rand(); end

     # Good: x is Float64 throughout
     x = 1.0; for i in 1:10; x /= rand(); end
     ```

2. **Parameterize containers and struct fields concretely:**
   - Avoid abstract container element types: prefer `Float64[]` over `Real[]`. (If a heterogeneous abstract `IdDict` is unavoidable, `IdDict{Any, Any}` can outperform `IdDict{Type, Vector}` by avoiding runtime type checks.)
   - Never leave struct fields untyped, abstract, or under-parameterized (`Array` and `Array{T}` are *not* concrete—verify with `type_info` or `isconcretetype`):
     ```julia
     # Bad: abstract field, unparameterized Array, abstract Function
     struct Bad{T}
         x::AbstractFloat
         a::Array{T}
         f::Function
     end

     # Good: fully concrete via type parameters
     struct Good{T<:AbstractFloat, A<:AbstractVector{T}, F}
         x::T
         a::A
         f::F   # no F<:Function constraint; supports callable structs too
     end
     ```
   - Remember to restart the REPL via `manage_repl` (when safe) after changing any loaded `struct` definition.

3. **Annotate reads from untyped locations (or use a function barrier):**
   - When indexing `Vector{Any}` or untyped containers:
     ```julia
     x = a[1]::Int32
     # or when conversion is needed:
     x = convert(Int32, a[1])::Int32
     ```
   - **Warning:** Do *not* annotate with an abstract or runtime-computed type; use a **function barrier** instead.

4. **Use function barriers for uncertain setup:**
   - Pass dynamically constructed values into a small kernel function so Julia specializes the hot loop on concrete types:
     ```julia
     function process(config)
         buf = allocate_from_config(config) # type unknown until runtime
         process_kernel!(buf)               # specialized on concrete typeof(buf)
         return buf
     end
     ```

5. **Prevent closure boxing of captured variables:**
   - Variables shared between an outer scope and an inner closure (`->`, `do`-block, generator) get boxed on the heap if reassigned or ambiguous.
   - Bind an immutable local in a `let` block, annotate the variable type (`r::Int = r0`), or use `FastClosures` if installed:
     ```julia
     function abmult(r::Int)
         r < 0 && (r = -r)
         return let r = r
             x -> x * r
         end
     end
     ```
   - **Recursive closures:** Use `@__FUNCTION__` for self-calls to avoid boxing and `Any` return inference:
     ```julia
     function make_fib()
         fib(n) = n <= 1 ? 1 : (@__FUNCTION__)(n - 1) + (@__FUNCTION__)(n - 2)
         return fib
     end
     ```

6. **Understand specialization heuristics and `Val` discipline:**
   - Julia avoids specializing on `Type`, `Function`, and `Vararg` arguments when they are only passed through. Force specialization when needed via type parameters:
     - `f(t::Type{T}) where {T}`
     - `f(g::G, n) where {G}`
     - `f(x::Vararg{Int, N}) where {N}` or `f(x::Vararg{Any, N}) where {N}`
   - Verify actual specializations via `ex` with `Base.specializations(@which f(args...))` (note: `@code_typed` / `code_typed` always shows specialized code even when runtime calls do not specialize).
   - **Use `Val(N)` only when `N` is literal or already in the type domain** (or across a function barrier). Calling `f(Val(n))` with a runtime `Int` `n` causes dynamic dispatch.
   - **Keep type parameters low-cardinality:** Encoding high-cardinality runtime values (e.g., `Car{Make, Model}`) in type parameters for heterogeneous collections causes runtime dispatch overhead and massive compile-time/method-table bloat.

### Step 4: Optimize Memory Management & Array Operations

1. **Pre-allocate outputs in hot loops:**
   - Provide mutating `f!(out, args...)` methods that reuse a caller-supplied buffer (which also lets callers pass `SubArray` views).
   - Use `.=` for in-place elementwise updates.

2. **Use views (`@views` / `view`) selectively for slices:**
   - Slices (`A[1:5, :]`) allocate copies; `@views` / `view` creates a zero-copy `SubArray`.
   - Use views for lightweight operations on slices; keep copies when performing many repeated operations on a small slice where contiguous memory aids cache locality and SIMD.

3. **Use `StaticArrays.jl` for small fixed-size arrays:**
   - If `StaticArrays` is available (or approved by the user) and array dimensions are fixed and small (`< 100` elements), `SVector` / `SMatrix` eliminate heap allocations, stay in registers, and unroll loops.

4. **Broadcast fusion — "More dots" vs. "Fewer dots":**
   - **Fuse elementwise chains ("more dots"):** Use `@.` and `.=` (e.g., `y .= @. 3x^2 + 4x + 7x^3`) to eliminate intermediate temporary arrays.
   - **Unfuse invariant sub-expressions ("fewer dots"):** In multidimensional broadcasts, a fused expression re-evaluates at every point of the combined axes (inspect with `Broadcast.combine_axes`). If an expensive component is constant along another axis, hoist or unfuse it:
     ```julia
     # Slow: recomputes sqrt(d[i]) across every column j
     x ./= sqrt.(d)

     # Fast: computes sqrt.(d) once, then broadcasts division
     x ./= identity(sqrt.(d))
     # or: let s = sqrt.(d); x ./= s end
     # or: x ./= map(sqrt, d)
     ```

5. **Access arrays in column-major order:**
   - Julia stores arrays column-major (`A[i, j]` and `A[i+1, j]` are adjacent). Put the first index in the innermost loop, or iterate with `eachindex(A)`:
     ```julia
     for j in axes(A, 2)
         for i in axes(A, 1)
             s += A[i, j]
         end
     end
     ```

6. **Tune multithreading and BLAS carefully:**
   - When combining Julia threads (`Threads.@threads`) with BLAS/linear algebra calls, avoid CPU oversubscription by tuning `BLAS.set_num_threads(...)`—and restore the original thread count afterward so the persistent Kaimon session stays clean.
   - For linear-algebra-bound workloads, benchmark alternative backends (`MKL.jl`, `AppleAccelerate.jl`) against default OpenBLAS if appropriate for the project.

### Step 5: Algorithmic & Parsing Patterns

Verify before/after in the **same** session via `@btime`/`@allocated` (cross-process runs add noise):

- **Zero-copy parsing:** Use `SubString` and `codeunits` instead of copying lines; replace `parse(Int, s)` with an in-place digit loop for known formats, and prefer 256-entry byte lookup tables over repeated `findfirst`/`mod`.
- **Pre-sized & dense structures:** Call `sizehint!` when growing vectors from a size estimate. Index dense small-integer keys with a `Vector` bucket; reserve `Dict` for sparse keys or coordinate compression.
- **Reduce algorithmic work:** Use single-pass top-*k* selection instead of sorting everything; replace per-index `%` or per-pair scratch allocations/bitsets with strided residue walks or symmetry/parity pruning.
- **Temporary access probe:** Tally per-item reads/writes in a temporary counter array to expose redundant work—remove it before finishing.

### Step 6: Reduce Latency, Loading & Precompilation Time

Because Kaimon connects to an already-warm REPL, **always measure startup/latency changes in a fresh `julia --project=.` CLI subprocess**, not via `ex`:

1. **Diagnose latency:** Trace compilation with `julia --project=. --trace-compile=stderr` to catch runtime compilation triggers, method invalidations, or over-specialization.
2. **Precompile representative workloads:** Use `PrecompileTools.jl` (`@setup_workload` / `@compile_workload`) for common concrete call signatures without triggering combinatorial method bloat.
3. **Keep package loading lean:** Minimize heavy dependencies, move optional integrations to package extensions, and avoid expensive top-level work during module load.

### Step 7: Miscellaneous Micro-Optimizations

1. **Fix deprecation warnings:** Run tests (and `lint_package` if enabled) to catch deprecations, which add warning overhead and slow fallbacks.
2. **Avoid unnecessary string allocation in I/O and logging:**
   - Write `println(io, a, " ", b)` instead of `println(io, "$a $b")`.
   - Defer string materialization (`lazy"..."`) when log or error strings may never be consumed.
3. **Batch parallel/network I/O:** Group fine-grained remote transfers or RPCs into larger batches.
4. **Mutable arithmetic buffers:** For heavy arithmetic on `BigInt`, `BigFloat`, or polynomials, consider `MutableArithmetics.jl` to reuse buffers in place.
5. **Subnormal floats:** If floating-point kernels stall on subnormals and strict IEEE subnormal precision is not required, test `set_zero_subnormals(true)` (restoring the previous setting when done in the persistent session).
6. **Verified annotations (last resort):** Only after profiling and verifying safety:
   - `@inbounds` when loop indices are proven within `axes(A)`.
   - `@fastmath` only when NaN/Inf/associativity changes are mathematically valid.
   - `@inline` / `@noinline` only when IR inspection confirms suboptimal inlining.

---

## Verification Checklist Before Completing

Report the following to the user after optimizing:
- [ ] `run_tests` passes with identical (or documented numerically equivalent) outputs (and `stress_test` passes if concurrency/load behavior changed).
- [ ] Before/after warm runtime and allocation counts measured via `ex` (`@btime` or post-warmup `@time` inside a function).
- [ ] Type stability confirmed via `code_typed`, `@code_warntype`, or `type_info` (no unexpected `Any` or `Union`s in hot kernels).
- [ ] If any `struct` or `const` layout changed, the session was refreshed cleanly via `manage_repl` (or verified in a fresh subprocess) and re-tested.
- [ ] No unintended packages added to `Project.toml`, no leftover globals/modified `BLAS` or subnormal settings in the persistent Kaimon REPL, and no unjustified `@inbounds`/`@fastmath` annotations.
