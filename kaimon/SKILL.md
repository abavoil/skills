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

Current through Kaimon 2.20.0 (checked 2026-12-15). When updating, compare against the repo's `CHANGELOG.md` and GitHub release notes.

## Server

On a fresh machine, run `kaimon --setup-defaults` once for a single-user setup (lax loopback,
Ollama code search, managed Qdrant, Claude Code connected). If the server is down, start it with
`kaimon --headless </dev/null >>~/.config/opencode/tmp/kaimon.log 2>&1 &`. Since 2.8.0 headless
mode ignores SIGTTIN and writes a default config instead of waiting on the setup wizard, so
`</dev/null` is safe practice rather than a hard requirement.

## Lifecycle

`start_session(project_path=absolute_path)` → store the 8-char session key. Use `private=true`
for a session no other agent gets; tools called without `ses` go to the caller's bound session.
Calling `start_session` again after a startup timeout waits for the already-spawning session
instead of starting another (default 120s, `KAIMON_SESSION_STARTUP_TIMEOUT`).

## Session discipline

Keep ONE session per task and pass `session=<key>` to every call. State persists across
evals, so iterate plots and analysis in-session rather than recomputing. A failed eval has
already defined everything before the error: resume by defining the missing symbol instead
of re-sending the whole block. Overlapping evals on one session now tell both callers about
the overlap.

## Dependencies

Use `pkg_add(packages=..., session=key)` rather than editing `Project.toml` by hand.

## Execution

Run code via `ex(e="...", session=key)`. The code parameter is `e` (not `code`); evals run
in top-level `Main`, so return the value as the last expression — that is what `ex` returns.
Keep evals small because type errors dump multi-KB stacktraces. If execution returns an
`eval_id`, wait per the next section.

Print stripping is configurable (`KAIMON_PRINT_STRIP`, default `moderate` since 2.10): with
`moderate`, statement-level `println`/`@show`/logging calls are removed only when `q=true`;
function, macro and `do` bodies are left alone, and `q=false` keeps prints. `high` removes
more, `off` removes nothing. A stripped `@show x = 1` still assigns `x`.

## Waiting for background work

`run_tests` auto-backgrounds long suites and hands back a `run_id` immediately (default
30s threshold, `KAIMON_TEST_PROMOTE_AFTER`; `0` disables). Collect it with `check_tests` or
`wait_eval`, and use `run_tests(profile=...)` for named `[test.profiles.<name>]` defaults from
`kaimon.toml` (env vars, threads, flags, ARGS). When Kaimon tells the session it receives job
notices (2.17+), wait for the completion notice instead of polling.

Otherwise, when `ex`/`run_tests` returns an `eval_id`/`run_id`, wait via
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

It returns `(; res, seconds, alloc_MB)` — a value, not printed `@time` output. On
`Execution timed out after <N>s`: diagnose the bottleneck or reduce problem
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
  back to `shutdown` + `start_session(project_path=…)` only if restart fails. `shutdown`
  stops and reaps started sessions (including stalled ones) rather than leaving zombies.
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
