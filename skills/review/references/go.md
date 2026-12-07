# Go

Baseline: Effective Go, staticcheck. Assume Go 1.22 or later unless `go.mod` says otherwise.

## Correctness
- Every error checked, or discarded on purpose with a comment. Wrap once per layer with `%w` when callers should inspect it. Compare with `errors.Is` / `errors.As`.
- Every goroutine has an exit. `context` is the first argument, always propagated, never stored in a struct. `WithTimeout` / `WithCancel` defer the cancel. Prefer `errgroup` with `SetLimit`. Maps are not safe for concurrent use. No mutex held across channel ops or I/O.
- A new function that does I/O and takes no `ctx` is a finding.
- Sub-slice plus `append` can overwrite the caller's backing array. Map iteration order is random. `len(s)` is bytes, not runes.
- No `http.DefaultClient` or zero-value `http.Client` without a timeout. Drain and close response bodies. Check `StatusCode`.
- `database/sql`: close rows, check `rows.Err()`, handle `sql.ErrNoRows`. No `Sprintf` into SQL.
- `time.After` in a loop is a finding only if `go.mod` is below 1.23.
- Tests: table-driven, `t.Parallel` where safe, no `time.Sleep` for synchronization.

## Readability and slop
- Accept interfaces, return structs. Interface lives with the consumer, one to three methods. An interface with a single implementation and no test double is speculative.
- No stutter (`user.UserService`), no `Get` prefix on getters, no `utils` / `common` / `helpers` packages.
- No `else` after a `return`. Error path indented, happy path at the left margin.
- Error messages add context the caller lacks. A chain of "failed to X: failed to Y: failed to Z" that repeats the function names is noise.
- `any` or generics where one concrete type is ever passed.
- Preallocate in hot append loops; `strings.Builder` for concatenation in loops. Only with a scale argument.
