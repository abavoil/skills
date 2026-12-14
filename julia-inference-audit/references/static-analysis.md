# JET, AllocCheck, and DispatchDoctor recipes

Run in a temp environment so package manifests stay untouched:

```julia
using Pkg
Pkg.activate(; temp=true)
Pkg.develop(path=pwd())
Pkg.add(["JET", "AllocCheck", "Preferences"])
using MyPkg, JET
```

## JET

```julia
report_package(MyPkg; target_modules=(MyPkg,))

# Representative calls (replace with real argument types/values):
@report_opt MyPkg.some_function(1.0, [1, 2, 3])
@report_call MyPkg.some_function(1.0, [1, 2, 3])
```

`report_package` reasons from method signatures and is less precise than `@report_call` on concrete calls. When dynamic dispatch blocks inference, JET reports shallower results; note that limitation in the audit.

## AllocCheck

```julia
using AllocCheck

# Static analysis for a chosen signature:
results = check_allocs(MyPkg.hot_kernel, (Float64, Int))
for r in results
    println(r)
end

# Runtime-checked wrapper: every call checks allocations before running.
@check_allocs hot_kernel(x, n) = MyPkg.hot_kernel(x, n)
hot_kernel(1.0, 10)
```

Keep `@check_allocs` wrappers in scratch/test code, not package source. Mention `ignore_throw=false` when exception-path allocations matter.

## Dynamic allocation check

```julia
x = build_input()
MyPkg.hot_kernel(x)        # warm up compile
@allocated MyPkg.hot_kernel(x)
@time MyPkg.hot_kernel(x)
```

Measurements include only what executed; use them to confirm or refute static findings.

## DispatchDoctor guidance

```julia
using Preferences
set_preferences!("MyPkg", "dispatch_doctor_mode" => "error")  # before using MyPkg in tests
```

Related preferences: `dispatch_doctor_codegen_level` (`"min"` reduces codegen/coverage overhead), `dispatch_doctor_union_limit`. `@stable` reports `TypeInstabilityError`; `allow_unstable() do ... end` is an escape hatch. Review, do not edit.
