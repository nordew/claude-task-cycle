# TypeScript / JavaScript

Baseline: `"strict": true`, typescript-eslint recommended. Missing `strict` on a new project is a should-fix.

## Correctness
- Validate JSON and network data at the boundary (zod or equivalent). A cast is not validation.
- Floating promises are awaited, returned or `.catch`-ed. `async` inside `forEach` does not await. `Promise.all` over a user-sized array needs a concurrency limit. Long fetches take an `AbortSignal`.
- `===`. `||` clobbers `0`, `""` and `false`; use `??`. In-place `sort` / `reverse` on shared data needs a copy first.
- Unhandled `error` event on an EventEmitter or stream.
- `child_process.exec` with interpolated input is a BLOCK. `v-html` / `dangerouslySetInnerHTML` with unsanitized user content is a BLOCK.
- Vue 3: destructuring `reactive` or props loses reactivity. Computed stays pure. Clean up in `onUnmounted`. Stable `:key`. A child never mutates props.
- React: correct effect dependencies, no index keys on dynamic lists, no conditional hooks.
- Tests: Testing Library queries by role, `await findBy*`, fake timers, MSW over per-test fetch mocks.

## Readability and slop
- `any` / `as any` anywhere except a real untyped boundary. Chains of `!`. `@ts-ignore` / `@ts-expect-error` with no reason.
- Types re-declared by hand that already exist in the repo or can be derived (`ReturnType`, `Pick`, `z.infer`).
- `useMemo` / `useCallback` around cheap values with no measured reason. `useEffect` that only derives state from props.
- Optional chaining on values the types say are always present, hiding the real bug when they aren't.
- `try/catch` that logs to console and carries on.
- Barrel files and re-exports added for a single import.
