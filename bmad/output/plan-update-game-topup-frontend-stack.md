---
title: 'Update game-topup frontend stack'
type: refactor
ticket: ''
created: '2026-12-05'
status: built
baseline_revision: 'cca819c2ac4557622c4d00b01521ab8c501c5d9a'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran:
  - quick
review_loop_iteration: 0
context:
  - ai-sdlc/knowledge/react-typescript/techstack.md
  - ai-sdlc/knowledge/react-typescript/bestpractices.md
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/knowledge/clean-architecture/forFrontEnd.md
  - ai-sdlc/projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
  - ai-sdlc/projects/game-topup/docs/features/game-topup-migration/README.md
  - ai-sdlc/projects/game-topup/docs/features/game-topup-migration/architecture.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The React frontend predates the shared React/TypeScript standard: it uses npm locks, direct fetch calls, hand-built state orchestration, query-string navigation, embedded i18n, unvirtualized tables, Material UI without wrappers, and no ESLint or frontend unit-test harness.

**Approach:** Migrate the existing React application to the new mandatory stack while preserving current product behavior, API contracts, accessibility, locale persistence, manual-refresh semantics, and the legacy `/gold` route. Reopen and record the frontend architecture gate because this intentionally supersedes the former React/MUI-only decision.

## Boundaries & Constraints

**Always:** Keep TypeScript `strict`, one pnpm lockfile, Turborepo task boundaries, Vite, React, TanStack Query, type-safe TanStack routing, Axios through a service `BaseRequest`, backend-loaded i18next resources, Tailwind with a `1rem` root font, virtualized large tables, Vitest, ESLint, clean inward dependencies, and observable loading/error/empty/success states. Preserve API schemas and legacy `/gold`.

**Never:** Do not change backend pricing calculations or endpoint contracts, add a second package manager, move request calls into presentation, weaken type checks, replace established user flows with speculative features, or reformat unrelated backend/legacy files.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|---------------------------|----------------|
| F01 | Initial compare view | No cached snapshot | Render the first-load prompt; do not request prices until the user refreshes | No request error state |
| F02 | Repeated refresh | Refresh while one request is active | One request runs and the previous valid snapshot remains visible | A failed refresh preserves that snapshot and exposes retry |
| F03 | History navigation | Range, currency, or view changes | Router/query state updates and TanStack Query returns the matching cache/loading state | Out-of-order or aborted requests cannot overwrite current results |
| F04 | Locale load/reload | User changes locale; resource missing or network fails | Switch persisted locale and formatters; otherwise use the valid fallback locale | Surface a readable language-load failure, never raw unvalidated data |
| F05 | Admin catalog | Stale/conflicting ETag, invalid rate, expired session | Retain editable state, reject invalid writes, identify field/auth/conflict, and reload only on user action | Do not silently lose the operator's draft |

</frozen-after-approval>

## Code Map

- `ai-sdlc/projects/game-topup/package.json` -- root backend scripts and dependencies; becomes the Turborepo/pnpm workspace owner without changing server behavior.
- `frontend/package.json`, `frontend/tsconfig.json`, `frontend/vite.config.mjs` -- frontend dependency and build boundary; no lint/test scripts or Router/Tailwind plugins today.
- `frontend/src/main.tsx`, `frontend/src/presentation/App.tsx` -- composition root and hand-built `view` routing; migrate to providers and generated file routes.
- `frontend/src/adapters/http.ts` -- direct fetch gateway with unsafe narrowing; replace with Axios `BaseRequest`, parsers and services at the I/O boundary.
- `frontend/src/application/topup.ts` -- injected action factory; convert to query/mutation options while retaining domain contracts.
- `frontend/src/presentation/ComparePage.tsx`, `HistoryPage.tsx`, `AdminPage.tsx` -- user flows and MUI direct imports; consume application hooks and wrapped UI components.
- `frontend/src/presentation/i18n.ts`, `frontend/src/adapters/browserLocale.ts` -- inline translation catalogs and persistence; convert to backend-loaded i18next resources while retaining locale behavior.
- `frontend/src/domain/*.ts` -- pricing/history/catalog rules; keep framework-free and preserve accepted calculations.
- `docs/features/game-topup-migration/{README,architecture}.md` -- feature index and superseded MUI architecture decision; record the revised gate, revision coverage, rollback and evidence.

## Tasks & Acceptance

**Execution:**
- [x] English gate record under `ai-sdlc/knowledge/react-typescript/` -- add the new standard, gate coverage and rollback decision before implementation.
- [x] root/package and workspace configs -- replace npm/yarn locks with pnpm, add Turborepo tasks, and preserve backend scripts and deployment entry points.
- [x] `frontend/package.json`, `tsconfig.json`, `vite.config.mjs` -- add strict lint/test/query/router/i18n/Tailwind/virtualization/HTTP dependencies and shared scripts/config.
- [x] `frontend/src/infrastructure/services/` -- implement Axios `BaseRequest`, typed parsers, endpoint services and explicit transport errors.
- [x] `frontend/src/application/usecases/` -- define TanStack Query keys/options and mutations for latest prices, history, session and catalog.
- [x] `frontend/src/routes/` and `main.tsx` -- add file-based TanStack Router with validated `view` search state and provider composition.
- [x] `frontend/src/presentation/components/` -- wrap third-party controls, chart and virtual table; migrate layout styling to Tailwind with one `1rem` root.
- [x] `frontend/src/presentation/features/` -- split each page into one-component modules with separate props types and preserve current accessibility/state transitions.
- [x] `frontend/src/infrastructure/locales/` and `public/locales/` -- load Vietnamese/English resources through i18next HTTP backend with Vietnamese fallback and persisted selection.
- [x] `frontend/src/**/__test__/` -- add focused parser, query-state, routing and component behavior tests for the matrix.
- [x] `README.md` and the English knowledge gate record -- update commands, evidence and the limitation that `/gold` remains legacy.

**Acceptance Criteria:**
- AC01: WHEN run from a clean checkout, the documented pnpm/Turbo install, lint, typecheck, test and build commands shall complete without npm or yarn lockfiles.
- AC02: WHEN any migrated presentation module is inspected, it shall import application contracts and wrapped components, not Axios, fetch, environment variables, browser storage, or raw third-party UI exports.
- AC03: WHEN the browser flows are repeated, compare manual refresh, history filtering, locale reload, authentication, catalog conflict and save behavior shall match the accepted baseline.
- AC04: WHEN API payloads are malformed, requests race, or resources fail to load, the frontend shall show an explicit typed failure state without stale overwrite or unsafe assertion.
- AC05: WHEN source and browser suites run, TypeScript, ESLint, Vitest, Turbo build and focused Playwright regression checks shall all pass with the existing backend and legacy routes.

## Implementation Notes

Named frontend modules use a dedicated PascalCase folder and implementation/types pair. Presentation components add the Atomic Design level (`components/atoms|molecules|organisms/<Component>/<Component>.tsx`); the React gateway lives in `components/providers/`. Hooks use `UseName/useName.ts`; domain, service, use-case, utility, and application contracts use their matching module folders and `<Name>.types.ts`. Routing is consolidated under `presentation/Router/` with nested named modules. Tests live in sibling `__test__/` folders at the nearest module parent. The gateway provider remains presentation-owned; application options stay React-independent. Tailwind compositions use `presentation/utils/MergeClass/mergeClass.ts`, and Prettier is the frontend formatting source of truth. Feature folders retain lowercase-camel names (`compare/`, `history/`, `admin/`, `appShell/`).

Final verification passed on 2026-12-05: frozen pnpm install, Prettier, ESLint (0 errors; one documented TanStack Virtual compiler warning), strict typecheck, 25 backend tests, 24 frontend tests, Turbo/Vite build, Playwright smoke, and the high-severity audit gate. Audit retained 3 low and 1 moderate findings. Backend endpoint contracts are unchanged; only locale JSON static delivery was added.

## Plan Change Log

## Review Triage Log

- medium — patch — F01/F03/AC04: `Parsers.ts` dropped the baseline package/currency/evidence validation, allowing malformed snapshots into calculations; restore strict validation with the existing engine normalizer and explicit history constraints.
- medium — patch — F04/AC03: `main.tsx` and route locale switching can save or retain a locale whose resource failed; initialize/switch atomically and restore the last loaded locale.
- medium — patch — F05/AC03: Catalog GET/PUT 401 leaves the authenticated editor active; any 401 must return the admin flow to login.
- medium — patch — F03/AC03: Route `currency` accepts unsupported uppercase codes; validate against the domain currency list.
- medium — patch — AC05/F01-F05: Browser and component evidence does not exercise failed locale loading, raced/aborted history, concurrent refresh, invalid/conflict catalog, or expired-session recovery; add focused tests that prove each behavior.
- medium — patch — Workspace documentation rule: New gate evidence must be English and located under `ai-sdlc/knowledge/`; move the revision record there and remove the added content from `docs/features`.
- low — patch — React convention: `invalid` and `IndexRoute` use function declarations; convert them to arrow functions without changing behavior.

All seven entries were fixed with focused patches and re-verified. A subsequent scan found migrated domain declaration syntax in three files; those were also converted to typed arrow-function exports and focused tests passed.

## Design Notes

Keep MUI only behind presentation wrappers while Tailwind owns application layout. Retain MUI Charts through a chart wrapper to avoid changing accepted chart behavior. Use `BaseRequest` for Axios transport only; services parse unknown payloads, application owns query cache/invalidation, and presentation owns only user-facing state. Use `view` as a validated TanStack route search value so existing `/?view=history` links remain valid.

## Verification

**Commands:**
- `pnpm install --frozen-lockfile` -- passed with pnpm 11.5.1 and one workspace lockfile.
- `pnpm --filter game-topup-frontend format:check` -- passed: all frontend source/config files use Prettier.
- `pnpm lint` -- expected: no lint violations in migrated frontend.
- `pnpm typecheck` -- expected: strict TypeScript success.
- `pnpm test` -- expected: frontend Vitest and backend Node tests pass.
- `pnpm build` -- expected: Turbo completes frontend and production artifact build.
- `uv run --with playwright python test/migration-browser.py` -- expected: migrated browser regression scenarios pass.
- `npm audit` is intentionally not the verifier after the package-manager migration; run `pnpm audit --audit-level=high` -- expected: no newly introduced high-severity finding.
