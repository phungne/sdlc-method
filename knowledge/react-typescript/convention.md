# React and TypeScript conventions

## How to apply this document

This is the source of truth for naming, ownership, file placement and
structural conventions across Bean Group React/TypeScript frontends. Read the
target project's package scripts, TypeScript, ESLint and Prettier configuration
before applying these rules. Committed project configuration is the executable
source of truth when an app needs a narrower implementation of a shared rule.

## Naming

- Use `camelCase` for functions and variables and `PascalCase` for components and types.
- Prefix types with `T` and interfaces with `I`, as in `TUserStatus` and `IUserDTO`.
- Use `UPPER_SNAKE_CASE` for enums and constants.
- Follow the app's file naming convention. Use `PascalCase` for components.

## Component

- Define exactly one component per `.tsx` file.
- Use arrow functions for components, hooks, callbacks, and module functions.
- Always use named exports. Avoid `export default`.
- Keep the props contract minimal and declare prop types separately from component signatures.

```tsx
// AdminPage.types.ts
export interface IAdminPageProps {
  actions?: TTopupActions;
  i18n?: II18n;
}

// AdminPage.tsx
export const AdminPage = ({ actions, i18n }: IAdminPageProps) => {
  // ...
};
```

- Put component types and interfaces in a sibling `*.types.ts` file.

```text
Login/
  Login.tsx
  Login.types.ts
```

- Keep route files as wiring only. A route file imports its page component,
  declares `createFileRoute`, and does not define an extra page/component.
- Define every application route path in an exported `ROUTE_PATHS` constant.
  Reuse its members for links, navigation, redirects, guards, pathname
  comparisons, and route-based tests. Do not repeat route path string literals
  in application logic. Framework-required route registration literals and
  generator-owned route output are narrow exceptions; registration literals
  must match `ROUTE_PATHS` and generated output must remain generator-controlled.
- Hook folders live under `presentation/hooks/UseHook`. The behavior filename
  and exported hook share the same lower-camel symbol (`useHook.ts`), and the
  paired type file uses the same stem (`useHook.types.ts`). Keep constants,
  tests and supporting contracts beside the hook.
- Put runtime constants in `*.constants.ts`, exported contracts in `*.types.ts`,
  and runtime behavior in the paired implementation file. Types may import
  constants only as type imports; behavior may import constants safely. Avoid
  importing implementation behavior from a types file.
- Put business logic in `domain/cores/<Logic>/<Logic>Core.ts` implemented as a
  class, with its contract in `<Logic>Core.types.ts`. Keep data shapes under
  `domain/types`.
- Put each application operation in
  `application/usecases/<Name>UseCase/<Name>UseCase.ts`. The implementation
  exports the matching lower-camel `<name>UseCase` arrow function. Put public
  parameter contracts in `<Name>UseCase.types.ts` and retain the `Params`
  suffix.
- Keep shared application runtime constants in
  `application/constants/<Module>/<Module>.constants.ts`, configuration in
  `application/configs`, and exported contracts in matching `*.types.ts` files.
  Do not declare runtime constants, configuration, or public types inside a
  use-case implementation.

- Extract a component when it has a clear UI responsibility or reuse case. Put shared formatters or display logic in a common component under `presentation/components`.

## Types and DTOs

- Use the wrappers in `domain/types/base.d.ts` for DTO types and interfaces in place of raw legacy primitives.
- Reuse the base type variant with the same presence contract. A required
  field stays required, and a nullable field keeps `null` as its only missing
  value unless its existing contract also accepts `undefined`.
- Always use optional DTO properties (`prop?: TType`) to represent data that may be missing or empty.
- At an integration boundary, declare an omittable numeric property as
  `amount?: BASE.TNumber` when the provider can omit it or send `null`.
  Treat an unvalidated response body as `unknown` and test whole-body `null`
  independently from missing or null properties. Validate required fields
  before constructing domain models. Normalize optional metadata only when
  the integration treats missing and null values alike.
- Validate the response body before reporting mutation success when the API
  contract requires a confirmation field. Endpoints that contractually return
  no content may accept an empty response.
- Extend or compose shared base types or interfaces wherever possible to keep null and undefined handling consistent.
- Avoid type assertions, casts, `any`, and `unknown`. Use a parser, schema, or type guard with an explicit return type before passing unvalidated data into application or presentation code.

```ts
interface IBaseDTO {
  id?: TNumber;
  createdAt?: TString;
}

interface IUserDTO extends IBaseDTO {
  username?: TString;
}
```

## State and constants

- Keep JSX conditionals to one decision. Use named values and explicit branches
  or guard clauses when rendering has several outcomes. Preserve branch order,
  especially when existing data stays visible during a refresh.
- Wrap every control-flow body in braces. Pass named functions to JSX render
  props and keep their implementations outside the enclosing JSX expression.
- Reject nested ternaries in authored React and TypeScript source with ESLint
  `no-nested-ternary: 'error'`. Use a single ternary for a clear two-way value
  selection. See the [shared ESLint rule and adoption instructions](frontend-conventions-gate.md#readability-rule).
- Prefer a single state object with consistent transitions when a feature has several related state values.
- Group state by responsibility and keep unrelated state separate.
- Use a reducer for complex transitions or mutually exclusive states.
- Put repeated or business-significant string and number literals in `domain/constants` or `domain/enums`.
- Reuse a common `Formatter` component or utility at the appropriate presentation or domain boundary for date, number, money, and percentage formatting.

## Imports and code placement

- Place static imports at the top of the module, after any required directives.
- When using TanStack React Query, restrict direct package imports to
  `application/usecases`. UI consumes hooks named for the use case, which
  own the query or mutation setup. Keep client and provider setup at the
  composition and test entry points.
- Reuse presentation formatting utilities when multiple cells share a missing
  value policy. Use the shared `BASE.TNumber` for nullable numeric input.
  Compute the business value before calling a generic formatter.
- Export only symbols used outside the module. Use `import type` for type-only imports if supported. Avoid circular dependencies and overly broad barrel files.
- Place shared domain error helpers in `domain/utils`.
- Limit presentation imports to application contracts, domain types, and shared components. Access services, adapters, and third-party libraries through the appropriate wrapper or contract.
- Presentation must not call infrastructure services, Axios, or browser
  adapters directly. It consumes application contracts and wrapped presentation
  components.

## Change checks

- Add a corresponding `*.types.ts` file when a new component has props or public types.
- Run the project's lint and type checks for inline props, multiple components, default exports, casts, `any`, `unknown`, and arrow function violations.
- A change is ready when the relevant format, lint, typecheck, test and build
  commands pass. Generated files are the only permitted narrow suppression
  exception.

## Project-enforced frontend toolchain

For Game Topup, read the complete current
[ESLint flat config](../../projects/game-topup/frontend/eslint.config.js),
[Prettier config](../../projects/game-topup/frontend/.prettierrc.json) and
[ignore rules](../../projects/game-topup/frontend/.prettierignore), and
[TypeScript config](../../projects/game-topup/frontend/tsconfig.json).
These files define the effective rules and overrides for that project.

Project scripts are the source of truth. Pin direct dependency versions, keep one
pnpm lockfile, and run committed Prettier, ESLint, TypeScript and Vite
configuration from package scripts. Do not rely on editor extensions or
workspace settings for correctness.

- Prettier owns whitespace, line endings and line layout. ESLint owns semantic,
  naming and ordering rules.
- `simple-import-sort` sorts imports and exports. `react/jsx-sort-props` sorts
  JSX properties with reserved and shorthand properties first and callbacks
  last.
- Keep blank lines between logical declarations, control blocks and returns.
  Let ESLint and Prettier apply the committed spacing rules.
- Type aliases start with `T`; interfaces start with `I`. Component parameter
  object contracts end in `Props`; application use-case parameter object
  contracts end in `Params`.
- Component `.tsx` files and sibling `*.types.ts` files use PascalCase. Module
  folders and implementation/type filenames stay paired where a folder
  represents one module. Framework-owned route filenames are the exception.
- Application use-case folders and implementation files use the `UseCase`
  suffix, and their named exports use the corresponding lower-camel symbol.
  Shared values such as query-key factories belong to `application/constants`,
  not `application/usecases`.
- Every authored component uses a named export and an arrow function. A `.tsx`
  file contains at most one component.
- Do not add `any`, `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`,
  `eslint-disable`, or equivalent suppression comments in hand-written source.
  TanStack's generated `routeTree.gen.ts` is the sole generator-owned exception.
- Keep Vite and Vitest discovery on the committed TypeScript configuration.
  Production chunking must improve the artifact without raising Vite's warning
  limit; lazy-load inactive feature surfaces before hiding an oversized chunk.
- Define supported locales once at runtime and derive the locale union from that
  constant. Treat translation resources as data and verify key parity and
  non-empty values in tests.
