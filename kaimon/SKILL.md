---
name: kaimon
description: >-
  Julia REPL sessions through Kaimon MCP: start a session, run code with `ex`,
  wait on background `eval_id`/`run_id` jobs, bound timeouts, cancel
  cooperatively, restart wedged sessions, and clean up. Use whenever Kaimon
  tools are available (start_session, ex, check_eval, manage_repl, pkg_add,
  run_tests) or the task needs interactive, stateful Julia work where
  recomputing is expensive.
---

# Kaimon REPL sessions

Use when the Kaimon MCP server is enabled (it is `disabled` in `~/.config/opencode/opencode.jsonc` by default).

## Server

If down, start with `kaimon --headless </dev/null >>~/.config/opencode/tmp/kaimon.log 2>&1 &`.
The `</dev/null` is required: without it a background read on the tty raises SIGTTIN
and freezes the server (port stays LISTEN, every request hangs).

## Lifecycle

`start_session(project_path=absolute_path)` → store the 8-char session key.

## Session discipline

Keep ONE session per task and pass `session=<key>` to every call. State persists across
evals, so iterate plots and analysis in-session rather than recomputing. A failed eval has
already defined everything before the error: resume by defining the missing symbol instead
of re-sending the whole block.

## Dependencies

Use `pkg_add(packages=..., session=key)` rather than editing `Project.toml` by hand.

## Execution

Run code via `ex(e="...", session=key)`. Evals run in top-level `Main`; `println`/`print`
are stripped, so return the value as the last expression with `q=false`. Keep evals small
because type errors dump multi-KB stacktraces. If execution returns an `eval_id`, wait per
the next section.

## Waiting for background work

When `ex`/`run_tests` returns an `eval_id`/`run_id`, wait via
`~/.config/opencode/bin/wait_eval <eval_id> [timeout_s]` (default 30s): a bounded
long-poll (exponential backoff 0.1→1s) that prints the result, or `result_preview` on
timeout. Exit: `0` completed · `2` failed · `3` cancelled/lost/not-found/other terminal ·
`4` db/schema missing → fall back to `check_eval` · `124` timeout.

- Between two status checks of the same job there MUST be exactly one of: (a) a completed
  unit of other useful work, or (b) one `wait_eval` call. Two back-to-back
  `check_eval`/`check_tests` calls with nothing in between is a bug.
- Across calls back off 30s → 60s → 120s. If a job needs more than 4 waits, stop watching:
  `cancel_eval`, reduce scope, or move on.
- Use `wait_eval` for background waiting — one bounded blocking long-poll. Keep idle
  `sleep` out of Bash; this single sanctioned long-poll is the exception.

## Timeouts

Wrap evals in `with_timeout` (defined in `~/.julia/config/startup.jl`) for timing, memory
stats, and a hard cutoff:

```julia
r = with_timeout(<TIMEOUT_S>) do
    # code here
end
# r.res → result, r.seconds → runtime, r.alloc_MB → allocations
```

It returns `(; res, seconds, alloc_MB)` — do not expect `@time` output because `ex` strips
stdout. On `Execution timed out after <N>s`: diagnose the bottleneck or reduce problem
size. `with_timeout` bounds calls *inside* an eval; it is not an external kill switch.

## Cancellation

Cancellation is cooperative — Julia has no forced interruption, so the running code must
poll `is_cancelled()`. Since Kaimon 2.11, `cancel_eval` records a request without ending
the job: the row stays `running` with `cancel_requested_at` until the eval stops, then ends
`completed` (cooperative) or `cancelled` with its result. `KaimonGate.is_cancelled()` also
works inside `mt=true` evals. To hard-stop a non-cooperative eval, use
`manage_repl(command="shutdown", …)` then `start_session` again. Prefer `with_timeout`
*inside* long evals so they self-terminate at a yield point.

## Recovery and health

- Restart a wedged/stalled session with `manage_repl(command="restart", session=key)`; fall
  back to `shutdown` + `start_session(project_path=…)` only if restart fails.
- Update the installed Kaimon app with `]app update Kaimon` (`Pkg.Apps.update("Kaimon")`),
  not `Pkg.update()` on its env — only the former regenerates the `kaimon` shim.

## Long scripts

Anything over ~2 min belongs in a standalone `julia` subprocess, not the shared session:
use the shell timeout pattern from AGENTS.md (or `runwatch` for RAM ceilings).
Interactive/iterative work uses `ex` + `wait_eval`. Save figures with `savefig` and verify
them with the read tool before declaring done.

## Cleanup and completion

Terminate sessions when finished.

Completion criterion: the requested result is produced and verified (tests passed, figures
read back), and every session started for the task is terminated.

## Improvements

File an issue on github.com/abavoil/Kaimon.jl for bugs, unexpected behavior, or suggested improvements.
