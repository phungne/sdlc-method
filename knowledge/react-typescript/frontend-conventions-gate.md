# React and TypeScript frontend conventions gate

These requirements apply to every Bean Group React and TypeScript frontend.

## Decision

Committed project configuration is the source of truth. Strict TypeScript owns
static contracts, ESLint owns semantic, import, JSX-property, filename and
naming checks, and Prettier owns formatting. Package scripts must expose the
checks so correctness never depends on editor extensions or workspace settings.

Pin direct dependencies, keep one pnpm lockfile, and discover Vite and Vitest
configuration from committed TypeScript configuration. Split production
vendor and feature boundaries when needed, but do not raise Vite warning limits
to hide an oversized entry.

Centralize locale identity in one runtime module and derive the locale type
from that source. Keep translation resources as infrastructure data and verify
structural key parity and non-empty values across every supported locale.

## Required evidence

| Standard                    | Gate evidence                                                                                                                                                                                                               |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dependency determinism      | Frozen pnpm installation succeeds with exact direct versions and one lockfile.                                                                                                                                              |
| Naming and types            | Lint verifies `I`/`T` prefixes and component/use-case parameter suffixes; strict typecheck passes.                                                                                                                          |
| Source ordering             | Lint verifies sorted imports/exports, JSX properties and logical spacing.                                                                                                                                                   |
| Source hygiene              | Lint rejects hand-authored suppression comments and explicit `any`; generated-file ownership is explicit.                                                                                                                   |
| Production shape            | Build emits no chunk-size warning and the entry chunk meets the project's approved budget.                                                                                                                                  |
| Locale resources            | Tests verify every supported locale has the same non-empty key set and uses central locale identities.                                                                                                                      |
| Domain core layout          | ESLint requires `domain/cores/<Logic>/<Logic>Core.ts` to export its matching class, with contracts in `<Logic>Core.types.ts`; data shapes remain under `domain/types`.                                                      |
| Paired module layout        | ESLint keeps runtime constants in `*.constants.ts`, exported contracts in `*.types.ts`, and behavior in the implementation module.                                                                                          |
| Application use-case layout | ESLint requires `usecases/<Name>UseCase/<Name>UseCase.ts`, the matching lower-camel `<name>UseCase` arrow-function export, paired public contracts, and application constants/configuration outside `application/usecases`. |
| Route wiring                | Route files are wiring-only and ESLint rejects locally declared functions/components; routed pages remain in presentation component modules.                                                                                |
| Handoff checks              | Format check, lint, typecheck, tests and build all pass using package scripts.                                                                                                                                              |

## Readability rule

The [full Game Topup ESLint config snapshot](eslint-readability.mjs) shows how
the project enforces readability alongside its other conventions. Its imports
and file scopes assume the Game Topup frontend's dependencies and layout.
To adopt the readability rules, declare these entries in the consuming
project's committed flat config for authored React and TypeScript source:

```js
rules: {
  curly: ['error', 'all'],
  'no-nested-ternary': 'error',
},
```

Before marking this check adopted, run the project's lint script and verify
that it rejects `ready ? value : loading ? pending : null` and accepts
`ready ? value : null`. Fix existing violations with explicit branches or
guard clauses. Use named values when preparing text or state for JSX.
Render props such as `renderRow` accept a named callback. Lint rejects an
arrow function or function expression supplied directly in the JSX prop.

Lint also checks that authored modules place static imports before executable
statements and declarations. Initial module directives may precede imports.
Projects using TanStack React Query enforce the
[application import boundary](convention.md#imports-and-code-placement) in
their ESLint config. Verify that lint rejects a direct package import in a
presentation file and accepts the same package import inside
`application/usecases`.

## Exceptions and rollback

Generator-owned files may retain generator suppression comments only when the
project configuration excludes that generated output from the authored-source
policy. Framework route naming may receive a narrow lint exception; application
modules may not.

If a configuration or optimization change breaks development or delivery, revert
the related manifests, configuration and feature boundaries together. Do not
retain an increased warning limit or an alternate package-manager lock.
