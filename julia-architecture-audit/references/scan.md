# Architecture scan recipes

## Structure and sizes

```sh
find src ext -name '*.jl' -maxdepth 4 | sort
wc -l $(find src ext -name '*.jl') | sort -n | tail -20
rg -n '^\s*(module|baremodule) |^include\(' src ext
rg -n '^\[(weakdeps|extensions)\]' -A 20 Project.toml
```

## Duplication, dead code, and TODOs

```sh
rg -n 'TODO|FIXME|XXX|HACK' src ext test
rg -n '@deprecate|deprecated' src ext
rg -n 'VERSION\s*[<>=]|@static if VERSION' src ext
```

For suspected dead internal functions, check every reference before reporting:

```sh
rg -n '\bfunction_name\b' src ext test docs
```

## Interface and extension checks

```sh
rg -n '^\s*(function )?[A-Za-z_][A-Za-z0-9_]*!\(' src
rg -n 'Base\.(show|==|hash|iterate|length|copy|broadcast|similar|size|getindex|setindex!)' src ext
rg -n 'Requires|@require' src ext Project.toml
```

Use source reading to confirm ownership and dispatch intent; report proposals, not edits.
