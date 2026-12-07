---
title: 'Refactor Game Topup backend to TypeScript tooling'
type: refactor
ticket: ''
created: '2026-12-06'
status: built
baseline_revision: '232570c577ea7af25cc686d4d943f72ab4fe58c3'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - ai-sdlc/core/delivery.md
  - ai-sdlc/knowledge/implementation-knowledge-gate.md
  - ai-sdlc/knowledge/nodejs/bestpractices.md
  - ai-sdlc/knowledge/nodejs/convention.md
  - ai-sdlc/knowledge/nodejs/formatting.md
  - ai-sdlc/knowledge/nodejs/backend-clean-architecture.md
  - ai-sdlc/knowledge/clean-architecture/forBackEnd.md
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/projects/game-topup/AGENTS.md
  - ai-sdlc/projects/game-topup/frontend/eslint.config.js
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Game Topup's backend, serverless entry point, and backend-facing tests remain untyped `.mjs` modules and are excluded from the frontend's established TypeScript, ESLint, and Prettier quality gates. This makes boundary contracts, persistence records, runtime configuration, and deployment wiring easier to break during refactoring.

**Approach:** Migrate backend runtime and tests to strict TypeScript, extend the root toolchain and build/deployment wiring, and have backend linting reference a reusable rule baseline exported by the frontend ESLint configuration. Apply current Node.js and backend Clean Architecture knowledge without changing accepted HTTP contracts or product behavior.

**Success signal:** Backend TypeScript compiles strictly; root format, lint, typecheck, test, and build commands cover both backend and frontend and pass; local and Vercel entry points resolve the migrated modules; existing API tests remain green.

## Boundaries & Constraints

**Always:** Preserve endpoint paths, methods, payloads, authentication/session behavior, scheduled capture behavior, SQLite/Turso mappings, static asset behavior, and `/gold`; retain inward dependency direction; validate external data at adapters; use parameter-bound SQL; keep secrets and provider details out of responses and logs; prefix new type aliases with `T` and interfaces with `I`.

**Never:** Redesign the public API, rewrite the frontend, replace libSQL/SQLite, introduce speculative abstractions, loosen strict TypeScript with `any`, blanket assertions, or disabled lint rules, or reformat unrelated frontend files.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|---------------------------|----------------|
| INV-1 | Existing API traffic | Current supported requests | Responses remain contract-compatible | Existing status/error mapping remains unchanged |
| INV-2 | Invalid runtime configuration | Missing or malformed environment values | Startup/serverless initialization fails deterministically | Existing stable configuration error codes remain |
| INV-3 | Persistence operations | SQLite or Turso rows and writes | Typed adapters preserve document/revision/snapshot semantics | Driver failures propagate through current ownership boundary |
| INV-4 | Tooling regression | Backend source violates shared rules or types | Root quality gate fails | Diagnostic identifies the offending module |

</frozen-after-approval>

## Code Map

- `frontend/eslint.config.js` -- source of the reusable TypeScript rule baseline; preserve frontend-only React, browser, naming, and architecture overrides.
- `package.json`, `turbo.json`, `pnpm-lock.yaml` -- root ownership for backend format/lint/typecheck/test/build commands and pinned tooling.
- `backend/domain`, `backend/application`, `backend/adapters` -- existing Clean Architecture boundaries; add explicit contracts while preserving behavior and import direction.
- `backend/index.mjs`, `backend/runtime-config.mjs` -- composition root and environment validation to migrate to typed modules.
- `api/runtime.mjs`, `server.mjs`, `vercel.json` -- production/local entry points whose paths and execution model must remain deployable.
- `backend/test`, `test/*.test.mjs`, `test/fixtures` -- characterization and integration coverage to migrate with runtime imports.
- `public/engine.mjs` -- established shared runtime dependency; do not rewrite it, but type its consumed surface at the backend boundary.

## Tasks & Acceptance

**Execution:**
- [x] `frontend/eslint.config.js`, root ESLint/Prettier/TypeScript configs -- export and consume a shared strict TypeScript baseline while applying Node globals and backend scope.
- [x] `package.json`, `pnpm-lock.yaml`, `turbo.json` -- add pinned backend toolchain and root quality/build scripts without weakening frontend gates.
- [x] `backend/**/*.mjs` -- migrate domain, application, adapters, configuration, and composition root to strict `.ts` with explicit boundary contracts.
- [x] `api/runtime.mjs`, `server.mjs`, `vercel.json` -- migrate and rewire entry points for local execution and Vercel packaging.
- [x] `backend/test/**/*.mjs`, `test/**/*.mjs` -- migrate tests/fixtures and preserve all behavioral assertions.
- [x] Knowledge/gate record -- record applicable knowledge, diff compliance, verification evidence, and limitations in the permitted Bean Group knowledge location.

**Acceptance Criteria:**
- INV-1: WHEN the migrated test suite exercises existing endpoints, the system shall preserve all asserted response contracts and side effects.
- INV-2: WHEN root `format:check`, `lint`, and `typecheck` run, they shall cover backend TypeScript and pass alongside frontend checks.
- INV-3: WHEN root `test` and `build` run, they shall execute migrated backend tests and produce deployable frontend/backend artifacts without unresolved source imports.
- INV-4: WHEN backend lint configuration is inspected, it shall reference the frontend-exported shared TypeScript rules rather than duplicate an independent baseline.

## Implementation Notes

Verified implementation commit `99522282f57f2d2eeeaa61e707e4b7a696374f41`. Format, lint, strict typecheck, build, and Git whitespace checks passed. All 31 backend and 40 frontend tests passed. A local smoke check imported the Vercel handler and initialized and closed an in-memory SQLite runtime. Hosted Vercel and browser smoke checks were skipped. Final human acceptance remains pending.

The follow-up restores all strict compiler checks and includes the backend integration tests in the compiler project. Both adapters implement an application-owned storage contract. External JSON and database values are narrowed at their boundaries. Root ESLint imports the frontend's shared TypeScript rules and adds type-aware unsafe-value and assertion checks.

Existing paths, methods, payloads, and persisted schema remain the compatibility target. The shared POST-only and common error-envelope policy would require an API contract migration. The scope of this plan is TypeScript enforcement.

## Plan Change Log

## Review Triage Log

Quick review verified four actionable findings. The test script includes all TypeScript suites. ESLint covers the public engine declaration. The normalized response declaration includes its required schema version. The pricing result type is exported from its implementation to remove a type-only dependency cycle. Older entry-point references are addressed in the [backend TypeScript guide](../projects/game-topup/docs/knowledge/game-topup-backend-typescript.md).

## Design Notes

Keep the existing layers and responsibilities because they already follow the desired dependency direction. Add types at current seams first; extract only repeated contracts that are consumed across modules. Frontend-specific React/browser rules stay scoped to frontend files, while backend consumes only the exported language-agnostic TypeScript baseline.

## Verification

**Commands:**
- `pnpm format:check` -- all configured backend and frontend files are formatted.
- `pnpm lint` -- shared TypeScript rules and scoped frontend/backend rules pass.
- `pnpm typecheck` -- strict backend and frontend compilation passes.
- `pnpm test` -- all backend integration/unit and frontend tests pass.
- `pnpm build` -- production artifacts build and deployment paths resolve.
- `git diff --check` -- no whitespace errors exist in the implementation diff.
