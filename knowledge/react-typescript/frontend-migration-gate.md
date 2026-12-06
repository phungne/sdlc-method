# React and TypeScript frontend migration gate

These migration requirements apply to every Bean Group React and TypeScript
frontend adoption or material stack replacement.

## Decision

Use pnpm/Turborepo workspaces, Vite, strict TypeScript, React, TanStack Query
and type-safe routing when the app requires routing, infrastructure-owned HTTP
integration, backend-loaded locale resources, Tailwind, wrapped third-party UI
components, virtualization for large tables, Prettier, ESLint and Vitest.

Keep runtime behavior and external contracts explicit. Preserve endpoint
methods, request and response schemas, calculations, accessibility and legacy
routes unless the approved requirements deliberately change them.

## Ownership

- Presentation owns React providers, browser routing, hooks, UI wrappers and UI
  state.
- Application exposes React-independent query and mutation options and receives
  gateway contracts.
- Infrastructure validates external data and owns HTTP, storage and browser
  adapters.
- Domain modules remain framework- and I/O-independent.

Use PascalCase module folders with paired implementation and `*.types.ts`
contracts where needed. Components follow a documented Atomic Design wrapper
structure. Tests live in sibling `__test__` folders, and formatting comes from
the committed Prettier configuration.

## Required evidence

- One pnpm lockfile and deterministic frozen install.
- Documented dependency direction and import-boundary checks.
- Focused behavioral coverage for accepted manual actions, loading, failure,
  empty, race, abort and session-expiry states.
- Contract validation at untrusted I/O boundaries.
- Passing strict typecheck, ESLint, Vitest and production build.
- Browser or integration evidence for preserved user flows when those flows
  change.
- Dependency and security verification at the risk level required by the
  project's delivery policy.

## Rollback

Restore the frontend manifests, lockfile, configuration, source and production
artifact from the approved baseline together. Do not mix package managers or
retain only part of a stack migration. Backend APIs and database schemas remain
unchanged unless separately approved and recorded.

## Project evidence

Keep application-specific baseline IDs, acceptance evidence, browser results,
known warnings and remaining risks in that application's feature record or
approved plan. Shared migration guidance must not depend on one app's routes,
endpoints, calculations or deployment details.
