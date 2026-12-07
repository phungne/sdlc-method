---
title: 'Harden game-topup frontend conventions and build gates'
type: refactor
ticket: ''
created: '2026-12-05'
status: built
baseline_revision: 'NO_VCS'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran:
  - quick
review_loop_iteration: 1
context:
  - ai-sdlc/core/delivery.md
  - ai-sdlc/knowledge/react-typescript/techstack.md
  - ai-sdlc/knowledge/react-typescript/bestpractices.md
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/knowledge/react-typescript/formatting.md
  - ai-sdlc/knowledge/react-typescript/frontend-conventions-gate.md
  - ai-sdlc/knowledge/react-typescript/frontend-migration-gate.md
  - ai-sdlc/knowledge/clean-architecture/forFrontEnd.md
  - ai-sdlc/projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
  - ai-sdlc/output/plan-update-game-topup-frontend-stack.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The game-topup frontend has shared conventions, but direct dependencies are range-based, Vite configuration lives outside `src`, production emits one 985.70 kB JavaScript chunk, locale values are repeated as literals, and domain type names/import layout are not fully convention-safe.

**Approach:** Make committed project configuration the source of truth: pin resolved direct versions, enforce formatting/import/JSX/type/naming rules with project scripts, move Vite configuration under `config`, split production output and lazy-load feature surfaces, centralize locale codes, verify translation-key parity, and migrate existing domain type names.

## Boundaries & Constraints

**Always:** Use pnpm; pin direct versions in root and frontend manifests; keep TypeScript strict; run committed tsconfig, ESLint and Prettier through package scripts; preserve runtime contracts, `/gold`, API schemas and locale behavior; keep generated route-tree suppression comments owned by the generator; prohibit suppressions in hand-written source.

**Never:** Depend on VS Code extensions or workspace settings for correctness; use `@ts-nocheck` or `/* eslint-disable */` in authored source; alter backend behavior; raise Vite warning limits merely to hide large chunks; reformat generated/vendor/build output.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|-----------------|----------------|
| STD-01 | Dependency install | A clean checkout with the committed manifests/lock | pnpm installs the exact direct versions without range specifiers or a second lock | CI/install fails visibly on lock drift |
| STD-02 | Convention violation | Wrong props/parameter type suffix, import order, JSX prop order, spacing, filename case, or suppression comment | Project lint or format check fails with an actionable diagnostic | No editor-only exception |
| STD-03 | Production build | Normal production build after config migration | Build succeeds with the frontend entry chunk below 500 kB and stable vendor chunks | Do not increase warning threshold to mask an oversized entry |
| STD-04 | Locale resource | Locale code use or locale JSON changes | Code uses central constants and every supported locale has the same non-empty translation keys | Missing/empty translations fail tests |
| STD-05 | Domain type migration | Existing consumers compile after `domain/types` renames | Interfaces/types follow `I`/`T` prefixes; props end `Props`; parameter object contracts end `Params` | No unsafe aliases or casts introduced to preserve old names |

</frozen-after-approval>

## Code Map

- `package.json`, `frontend/package.json`, `pnpm-lock.yaml` -- root and frontend direct ranges must become exact resolved versions; add exact ESLint plugins for import, React JSX, and filename checks through pnpm.
- `frontend/tsconfig.json`, `frontend/eslint.config.js`, `frontend/.prettierrc.json` -- committed toolchain source of truth. TypeScript remains strict; ESLint owns semantic/naming/order rules; Prettier owns formatting.
- `frontend/vite.config.mjs`, `frontend/package.json` -- move config to `frontend/config/vite.config.ts`, update dev/build/test config discovery, and add production chunking. Use `AppShell.tsx` lazy imports for non-active feature surfaces so the entry bundle does not eagerly include history/admin UI.
- `frontend/src/domain/types/{Pricing,History,Catalog}/` and consumers -- rename `FxStatus`, `PriceOption`, `PricePackage`, `PriceSnapshot`, `PriceRow`, `CatalogPackage`, `HistoryPoint`, `DraftRate`, and `DraftPackage` with `T`/`I` conventions; update exports and all consumers without changing shape.
- `frontend/src/application/usecases/*/*.types.ts` -- rename parameter-object contracts such as `ILoginVariables` and `ISaveCatalogVariables` to `ILoginParams`/`ISaveCatalogParams`.
- `frontend/src/infrastructure/{adapters,locales}/`, `presentation/features/appShell/`, `main.tsx` -- replace repeated `'vi-VN'`/`'en-US'` strings with centralized locale constants and derived `TLocale`.
- `frontend/public/locales/{vi-VN,en-US}/translation.json` and locale tests -- add an automated structural parity/non-empty-value check while preserving all 82 current keys.
- `ai-sdlc/knowledge/react-typescript/convention.md` -- document exact project-enforced rules in English, including generated-file exceptions, filename/export pairing, `Props`/`Params` suffixes, import and JSX-prop order, spacing between logical blocks, and prohibition on suppression comments.

## Tasks & Acceptance

**Execution:**
- [x] root/frontend manifests and lockfile -- pin resolved direct versions with pnpm and add exact tooling required for import/JSX/filename rules.
- [x] `frontend/{tsconfig.json,eslint.config.js,.prettierrc.json,package.json}` -- configure project-owned TypeScript, ESLint, Prettier, scripts, spacing, import order, props order, type prefixes/suffixes, filename rules, and suppression-comment prohibition.
- [x] `frontend/config/vite.config.ts`, `frontend/vite.config.mjs`, scripts -- relocate Vite config, retain aliases/proxy/router/test behavior, split vendor production chunks, disable inappropriate production overhead, and lazy-load feature surfaces where required for the 500 kB entry target.
- [x] `frontend/src/domain/types/` and direct consumers -- migrate domain type names; update parameter-object contracts to `Params`; preserve domain functions and data shapes.
- [x] locale modules, `main.tsx`, `AppShell.tsx`, locale JSON and tests -- centralize supported/default/fallback locale constants and prove key/value parity across every supported locale.
- [x] `ai-sdlc/knowledge/react-typescript/convention.md` -- update the shared convention; add concise architecture-gate/implementation evidence only under `ai-sdlc/knowledge/`.
- [x] affected authored files -- run the configured formatter and autofix only in scope, then inspect for mechanical-only changes.

**Acceptance Criteria:**
- AC01: WHEN `package.json` files are inspected or pnpm runs with the frozen lockfile, every direct dependency version shall be exact and installation shall succeed with no alternate package manager.
- AC02: WHEN authored TypeScript/TSX contains a naming, import, JSX-prop, spacing, filename, explicit-any, or suppression violation, the frontend lint/format/typecheck scripts shall fail.
- AC03: WHEN the frontend production build completes, it shall emit no chunk-size warning and the entry JavaScript chunk shall be below 500 kB.
- AC04: WHEN supported locale resources are tested, every locale shall use the centralized language constants and expose the same non-empty translation-key set.
- AC05: WHEN all domain consumers are compiled, migrated domain type names and props/parameter contracts shall pass strict TypeScript and preserve existing runtime output.
- AC06: The configured frontend format check, lint, typecheck, tests, and build shall all pass.

## Implementation Notes

- Pinned every direct root/frontend dependency to the resolved version and installed with the frozen pnpm lock.
- Added committed ESLint/Prettier/TypeScript checks for naming, import/JSX order, spacing, suppression comments, domain cores, paired constants/types, route wiring, hook placement, Props/Params suffixes, and BaseRequest-only Axios access.
- Moved Vite configuration to `frontend/config/vite.config.ts`; lazy feature loading and manual vendor chunks reduced the entry bundle from 985.70 kB to 17.23 kB with no chunk-size warning.
- Migrated domain behavior to class-based `domain/cores/<Name>/<Name>Core.ts` modules with paired `.types.ts` contracts, then updated consumers.
- Centralized locale identities into constants/types/runtime modules, added parity/non-empty resource tests, and restored localized lookup keys after quick review.
- Extracted route presentation into `IndexPage`, moved `useLocale` to `presentation/hooks/UseLocale`, and separated locale constants/types.
- Updated shared React/TypeScript `convention.md`, `formatting.md`, and the common frontend conventions/migration gates in English. Migration evidence remains separate from the conventions gate.
- Verification: frozen install pass; format pass; lint pass with one accepted TanStack Virtual compiler warning; strict typecheck pass; 26/26 Vitest tests pass; production build pass with 17.23 kB entry and no size warning.

Domain business logic uses class-based paired cores at
`src/domain/cores/<Logic>/<Logic>Core.ts` with
`<Logic>Core.types.ts`; data contracts remain under `src/domain/types`.
Locale constants, derived types and behavior are split into
`Locale.constants.ts`, `Locale.types.ts`, and `Locale.ts`. Route files remain
wiring-only, with routed page components in presentation modules. Vite and
Vitest use `frontend/config/vite.config.ts`, not a source-tree configuration.

## Plan Change Log

## Review Triage Log

- medium — patch — `Compare.tsx` and `History.tsx` use `t('pricingCore.funtapCost')` and `t('pricingCore.denominations')`, while both locale resources only define `funtapCost` and `denominations`; fix the lookup keys to preserve localized output.
- medium — patch — `Admin.test.tsx` registers the save-401 test inside `beforeAll`, so Vitest completed the suite without registering that accepted regression test; move it to the describe body.
- medium — patch — `package.json` format scripts omit `config/**/*.ts`, so the newly authored Vite TypeScript config bypasses the formatting gate; include the config folder.
- medium — patch — the ESLint infrastructure override disables Axios restriction for every service, weakening the approved BaseRequest-only boundary; retain the Axios restriction outside `BaseRequest`.
- medium — patch — component prop-suffix validation only inspects arrow components and no rule enforces the arrow-function component convention, so function-expression components can bypass the promised gate; enforce expression-style components.
- low — patch — `Locale.ts` still embeds `en-US` outside the locale constants module; derive the English locale from the centralized constants to prevent resolver/config drift.

## Design Notes

Use rule ownership, not duplicated tooling: Prettier determines formatting; ESLint `simple-import-sort` determines import order, React JSX sorting determines prop order, and TypeScript controls semantic types. Generated `src/routeTree.gen.ts` remains the only suppression-bearing file and stays ignored from authored-source policy because TanStack owns it.

Centralize locale identities in one runtime module and derive `TLocale` from that constant. Resource JSON remains infrastructure data; a focused test is the contract verifier because TypeScript cannot safely infer independently loaded HTTP resources at compile time.

Production chunking is accepted only when it improves the current baseline. The target is an entry below 500 kB, stable vendor chunks, and no threshold inflation.

The shared standards for this implementation are
[`frontend-conventions-gate.md`](../knowledge/react-typescript/frontend-conventions-gate.md)
and
[`frontend-migration-gate.md`](../knowledge/react-typescript/frontend-migration-gate.md).
They apply to every Bean Group React and TypeScript frontend. Keep generic
requirements in those documents; retain game-topup-specific acceptance IDs,
bundle measurements, test results and residual risks in this plan and the
project feature evidence.

Game-topup implementation evidence remains application-specific: 25 frontend
tests pass, frozen pnpm installation is clean, and production emits a 17 kB
entry chunk with no chunk-size warning. ESLint reports the existing TanStack
Virtual `incompatible-library` warning at `VirtualTable.tsx`; it is
informational while React Compiler is not enabled and the lint command passes
with no errors.

## Verification

**Commands:**
- `pnpm install --frozen-lockfile` -- expected: clean deterministic workspace install using exact direct versions.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend format:check` -- expected: all authored frontend files match committed Prettier.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend lint` -- expected: all convention and suppression rules pass.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend typecheck` -- expected: strict TypeScript and migrated names pass.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend test` -- expected: all tests pass, including locale parity/non-empty checks.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend build` -- expected: production build succeeds, no large-chunk warning, entry JS below 500 kB.
