# React and TypeScript best practices

## TypeScript

- Enable `strict` for new configurations. Fix the types or isolate and document the smallest necessary exception.
- Avoid `any`, `unknown`, and type assertions. Validate data at API, storage, URL, and form boundaries using parsers, schemas, or type guards with explicit return types.
- Prefer inference for local variables. Explicitly type public APIs, important props, and return values when that makes the contract clear.
- Use discriminated unions for mutually exclusive states to prevent invalid combinations of booleans.

## React

- Keep components and hooks pure during render. Avoid external mutations, nondeterministic values such as time or randomness in rendering, and side effects.
- Derive data from props and state during render. Handle user actions in event handlers. Use Effects only to synchronize with external systems.
- Prefix custom hooks with `use` and encapsulate reusable behavior. Call hooks at the top level, outside conditions, loops, and callbacks.
- Keep state with the nearest owner that needs to change it. Avoid copying props into state. Use a reducer when related transitions need a clear state model.
- Use `useMemo`, `useCallback`, or `memo` only when stable identity is needed or rendering cost warrants it. Keep dependencies accurate.
- Use a stable ID as the `key` when list items can be inserted, removed, or reordered.

## Components, accessibility, and testing

- Give each component one UI responsibility. Split hard-to-read files by behavior or named UI region.
- Keep props to the minimum component contract. Prefer composition when additional flags would introduce unrelated modes.
- Use semantic HTML and labeled inputs. Preserve focus order and test keyboard interaction. Add ARIA only when native HTML lacks the required semantics.
- Handle loading, error, empty, and success states as applicable. Prevent stale requests from overwriting newer results. Clean up subscriptions, timers, and requests when needed.
- Test user behavior and observable output. Avoid testing internal state or relying on large snapshots. Mock at system boundaries.
- Run the app's formatting, lint, `tsc --noEmit`, test, and build scripts before handoff. Use type-aware linting when the project configures it and accepts the runtime cost.

See [React component and hook purity](https://react.dev/reference/rules/components-and-hooks-must-be-pure), [React Effects](https://react.dev/learn/you-might-not-need-an-effect), [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks), [TypeScript strict mode](https://www.typescriptlang.org/tsconfig/strict.html), and [typescript-eslint typed linting](https://typescript-eslint.io/getting-started/typed-linting/).
