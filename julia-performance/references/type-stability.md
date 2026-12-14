# Type stability and structure recipes

Inspect candidate structs and methods with `type_info`, `search_methods`, `code_typed` (if enabled), or `@code_warntype` via `ex`. Look for:

- Return or SSA types containing `Any` or `Union{...}` (especially `Union{Float64, Int64}` or `Union{..., Nothing/Missing}`).
- `getindex(...)::Any` (untyped container access).
- `getfield(...)::Array{T, N} where N` (under-parameterized struct fields).
- Fields whose declared type is abstract or under-parameterized; verify with `type_info` or `isconcretetype`.

For a broader static audit, invoke the `julia-inference-audit` skill (JET, AllocCheck, DispatchDoctor).

## Fix scope and function structure

1. **Move hot code into functions.** Tight loops and benchmarks belong inside functions, not at top-level/global scope.
2. **Eliminate untyped globals.**
   - Prefer passing values as function arguments.
   - Mark unchanging globals as `const`.
   - If a mutable global must exist, annotate its concrete type (`global x::Vector{Float64} = ...`) or annotate at the point of use (`x::Vector{Float64}`).
3. **Split `isa` branches into multiple methods.**
   - Replace `if isa(x, Vector) ... elseif isa(x, Matrix) ... end` with separate method definitions (`mynorm(x::Vector) = ...`, `mynorm(A::Matrix) = ...`) so Julia dispatches directly and inlines cleanly.

## Keep return types and locals type-stable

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

## Parameterize containers and struct fields concretely

- Avoid abstract container element types: prefer `Float64[]` over `Real[]`. If a heterogeneous abstract `IdDict` is unavoidable, `IdDict{Any, Any}` can outperform `IdDict{Type, Vector}` by avoiding runtime type checks.
- Never leave struct fields untyped, abstract, or under-parameterized (`Array` and `Array{T}` are not concrete; verify with `type_info` or `isconcretetype`):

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

- Restart the REPL via `manage_repl` (when safe) after changing any loaded `struct` definition.

## Annotate reads or use a function barrier

- When indexing `Vector{Any}` or untyped containers:

```julia
x = a[1]::Int32
# or when conversion is needed:
x = convert(Int32, a[1])::Int32
```

- **Warning:** do not annotate with an abstract or runtime-computed type; use a function barrier instead.
- For dynamically constructed setup values, pass them into a small kernel so the hot loop specializes on concrete types:

```julia
function process(config)
    buf = allocate_from_config(config) # type unknown until runtime
    process_kernel!(buf)               # specialized on concrete typeof(buf)
    return buf
end
```

## Prevent closure boxing

Variables shared between an outer scope and an inner closure (`->`, `do`-block, generator) get boxed on the heap if reassigned or ambiguous. Bind an immutable local in a `let` block, annotate the variable type (`r::Int = r0`), or use `FastClosures` if installed:

```julia
function abmult(r::Int)
    r < 0 && (r = -r)
    return let r = r
        x -> x * r
    end
end
```

For recursive closures, use `@__FUNCTION__` for self-calls to avoid boxing and `Any` return inference:

```julia
function make_fib()
    fib(n) = n <= 1 ? 1 : (@__FUNCTION__)(n - 1) + (@__FUNCTION__)(n - 2)
    return fib
end
```

## Specialization and `Val` discipline

- Julia avoids specializing on `Type`, `Function`, and `Vararg` arguments when they are only passed through. Force specialization when needed via type parameters:
  - `f(t::Type{T}) where {T}`
  - `f(g::G, n) where {G}`
  - `f(x::Vararg{Int, N}) where {N}` or `f(x::Vararg{Any, N}) where {N}`
- Verify actual specializations via `ex` with `Base.specializations(@which f(args...))`. Note that `@code_typed` / `code_typed` always shows specialized code even when runtime calls do not specialize.
- **Use `Val(N)` only when `N` is literal or already in the type domain** (or across a function barrier). Calling `f(Val(n))` with a runtime `Int` `n` causes dynamic dispatch.
- **Keep type parameters low-cardinality.** Encoding high-cardinality runtime values (e.g. `Car{Make, Model}`) in type parameters for heterogeneous collections causes runtime dispatch overhead and huge compile-time/method-table bloat.

## Links

- [Julia manual — Performance tips](https://docs.julialang.org/en/v1/manual/performance-tips/)
- [Modern Julia Workflows — Optimizing: Type stability](https://modernjuliaworkflows.org/optimizing/#type-stability)
- [Modern Julia Workflows — Optimizing: Efficient types](https://modernjuliaworkflows.org/optimizing/#efficient-types)
