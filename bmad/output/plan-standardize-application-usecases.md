---
title: 'Standardize application use-case modules'
type: refactor
ticket: ''
created: '2026-12-05'
status: built
baseline_revision: 'NO_VCS'
route: full
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran:
  - quick
review_loop_iteration: 1
context:
  - ai-sdlc/core/delivery.md
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/knowledge/react-typescript/formatting.md
  - ai-sdlc/knowledge/react-typescript/frontend-conventions-gate.md
  - ai-sdlc/knowledge/clean-architecture/forFrontEnd.md
  - ai-sdlc/projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
  - ai-sdlc/projects/game-topup/frontend/eslint.config.js
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `application/usecases` currently mixes inconsistent folder/file/function names with shared query-key constants, so builders cannot infer module responsibility or enforce one-to-one naming from the path.

**Approach:** Rename each use-case folder and implementation file with the `UseCase` suffix, make the exported function use the matching lower-camel symbol, pair public contracts as `<UseCase>.types.ts`, move application constants/configuration into `application/constants` or `application/configs`, and enforce the layout in ESLint.

## Boundaries & Constraints

**Always:** Preserve TanStack Query behavior, query/mutation option shapes, gateway boundaries, cache invalidation, 401 session-expiry handling, existing callers, and strict TypeScript; use PascalCase for folder/file use-case stems and lower camel for function symbols.

**Never:** Move infrastructure behavior into use cases, change API/domain contracts, leave backward-compatibility re-export aliases in the old locations, or place runtime constants/types inside a use-case implementation file.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|-----------------|----------------|
| APP-01 | Use-case import | A caller imports a valid application operation | The path `<Verb><Subject>UseCase/<Verb><Subject>UseCase` and exported `<verb><Subject>UseCase` function are consistent | A missing path/symbol fails typecheck |
| APP-02 | Query or mutation | A valid use case receives its gateway/query client inputs | It returns the same TanStack option object and preserves retry, cache, invalidation, and error behavior | 401 and request errors behave exactly as before |
| APP-03 | Shared key | Query use cases reference a shared query-key constant | They import from `application/constants/QueryKeys`, not from `application/usecases` | A key/misplaced constant fails ESLint |
| APP-04 | Convention violation | A new use-case file lacks the `UseCase` suffix or exported symbol mismatch | Project ESLint reports the exact naming/layout violation | No editor extension is required |

</frozen-after-approval>

## Code Map

- `frontend/src/application/usecases/{LogIn,LogOut,CheckSession,ExpireSession,LoadCatalog,LoadHistory,RefreshPrices,SaveCatalog}/` -- rename each folder to `<CurrentName>UseCase`, rename implementation/type files with the same stem, and rename exports to matching lower camel (`loginUseCase`, etc.) while retaining all TanStack Query behavior.
- `frontend/src/application/usecases/QueryKeys/` -- this is a shared constant collection, not a use case. Move its runtime value to `frontend/src/application/constants/QueryKeys/QueryKeys.constants.ts` and its contract to `QueryKeys.types.ts`.
- `frontend/src/presentation/` consumers and focused tests -- update every import and function call; no runtime UI behavior should change.
- `frontend/eslint.config.js` -- add local application rules that require the `UseCase` suffix for use-case folders/files, exact lower-camel export naming, paired `.types.ts`, and prohibit use-case-contained runtime constants/config.
- `ai-sdlc/knowledge/react-typescript/{convention,formatting}.md` and `frontend-conventions-gate.md` -- document and gate the shared React/TypeScript application-layer convention in English.

## Tasks & Acceptance

**Execution:**
- [x] `frontend/src/application/usecases/` -- move/rename all real use cases to `<Name>UseCase/<Name>UseCase.ts`; rename their exports consistently and keep behavior unchanged.
- [x] `frontend/src/application/usecases/*/*.types.ts` -- pair each public contract as `<Name>UseCase.types.ts`; retain `Params` suffixes.
- [x] `frontend/src/application/constants/QueryKeys/` -- move query-key constants/types out of `usecases`; update all internal and presentation/test imports.
- [x] `frontend/src/presentation/` -- update all consumers without compatibility aliases and verify query/mutation UI behavior remains unchanged.
- [x] `frontend/eslint.config.js` -- enforce use-case folder/file/function consistency and constant/config placement.
- [x] `ai-sdlc/knowledge/react-typescript/` -- update shared convention, formatting policy, and frontend conventions gate evidence.

**Acceptance Criteria:**
- AC01: WHEN the application tree is inspected, every module under `application/usecases` shall use a `UseCase`-suffixed paired folder/file and its exported function shall match the lower-camel filename stem.
- AC02: WHEN application constants/configuration are inspected, they shall live under `application/constants` or `application/configs`, not inside a use-case implementation.
- AC03: WHEN login, logout, session, catalog, history, and price flows run, they shall preserve current TanStack Query option, cache, retry, invalidation, and 401 behavior.
- AC04: WHEN a naming/placement violation is introduced, project ESLint shall fail under the committed package script.
- AC05: The frontend format, lint, strict typecheck, all tests, and production build shall pass.

## Implementation Notes

- Renamed all application operations to `<Name>UseCase/<Name>UseCase.ts` and matching lower-camel exports; updated every presentation/test consumer without compatibility aliases.
- Moved shared query keys to `application/constants/QueryKeys/` as `QUERY_KEYS`; paired its contract in `QueryKeys.types.ts`.
- Added ESLint enforcement for use-case layout, matching export, paired `*.types.ts`, `.ts` implementation-only paths, `Params` contracts, and prohibition of inline object/runtime constants in use-case implementations.
- Updated shared React/TypeScript convention, formatting guidance, and frontend conventions gate evidence in English.
- Verification after quick-review patches: format pass, lint pass with one accepted TanStack Virtual warning, strict typecheck pass, 26/26 Vitest tests pass, and production build pass.

## Plan Change Log

## Review Triage Log

- false — Quick claimed trailing React Query imports would make the committed lint gate fail; direct `pnpm lint` completed with zero errors, so the claimed acceptance failure does not occur. The placement defect is pre-existing and not introduced by this rename.
- medium — patch — `usecase-module-layout` covers only `.ts`, so a `.tsx` file can bypass the use-case naming/export check; include TypeScript and TSX files while retaining route/component exceptions elsewhere.
- medium — patch — parameter contract enforcement only recognizes named `TSTypeReference` annotations, so inline object types can keep public contracts inside implementations; reject inline type literals and anonymous destructuring contracts in use cases.

## Design Notes

Use `UseCase` only for application operations. Shared factories such as query keys are values with ownership in `application/constants`; placement is part of the architecture, not cosmetic. Export functions remain arrow functions and keep React-independent TanStack option factories.

Example:

```text
application/usecases/LoadCatalogUseCase/LoadCatalogUseCase.ts
application/usecases/LoadCatalogUseCase/LoadCatalogUseCase.types.ts
```

`LoadCatalogUseCase.ts` exports `loadCatalogUseCase`; `QueryKeys.constants.ts` exports `QUERY_KEYS`.

## Verification

**Commands:**
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend format:check` -- expected: all changed TypeScript and docs match project formatting.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend lint` -- expected: all use-case/constant naming and placement checks pass.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend typecheck` -- expected: strict TypeScript resolves every renamed import/symbol.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend test` -- expected: all existing query, auth, catalog, history, and locale tests pass.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend build` -- expected: production build succeeds.
