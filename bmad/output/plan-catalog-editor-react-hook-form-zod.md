---
title: 'Use React Hook Form and Zod in CatalogEditor'
type: refactor
ticket: ''
created: '2026-12-05'
status: draft
baseline_revision: ''
route: full
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context:
  - ai-sdlc/core/delivery.md
  - ai-sdlc/knowledge/react-typescript/techstack.md
  - ai-sdlc/knowledge/react-typescript/bestpractices.md
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
  - ai-sdlc/output/plan-update-game-topup-frontend-stack.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `CatalogEditor` owns editable catalog state with manual `useState` transitions and validates the submitted draft through a separate imperative check, which leaves form state, field validity, and dynamic currency rows disconnected.

**Approach:** Use React Hook Form as the presentation form state owner, one Zod schema as the catalog form validator and submit transformer, and `useFieldArray` for dynamic currency rows. Preserve the accepted admin behavior: immutable VND rows, draft retention while switching packages, save mutation, conflict reload, and field-level request errors.

## Boundaries & Constraints

**Always:** Keep strict TypeScript; keep domain rules for supported currencies, positive amounts, unique currency codes, VND/denomination equality, and complete currency coverage for the 235000 package; show invalid fields accessibly; preserve all unsaved package edits when changing the selected package.

**Never:** Do not move mutation or gateway code into the form layer, alter catalog API payloads or backend behavior, weaken existing validation, lose draft data during package changes, or introduce a second package manager.

## I/O & Edge-Case Matrix

| ID | Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----|----------|--------------|-----------------|----------------|
| R08-A | Valid edit | Supported unique codes and positive amounts for every package | Submit one `CatalogPackage[]` payload through the existing save mutation | No client validation error |
| R08-B | Invalid field | Empty/unsupported code, non-positive/non-finite amount, duplicate code, missing VND, or incomplete required currencies | Keep the draft, block the mutation, and mark the affected input or row invalid | Preserve row/package context and show `invalidCatalog` |
| R08-C | Switch package | Unsaved changes in one denomination, then another is selected | Each package retains its edited values and returns them when reselected | No reset or data loss |
| R08-D | Dynamic rates | Add or remove a non-VND row | React Hook Form owns the row lifecycle and schema validates the resulting package | VND rows remain non-removable and disabled |

</frozen-after-approval>

## Code Map

- `frontend/package.json` and `pnpm-lock.yaml` -- add direct `react-hook-form`, `@hookform/resolvers`, and `zod` dependencies through pnpm; keep the existing single-lockfile workspace.
- `frontend/src/domain/catalog.ts` -- owns draft creation and catalog validation today. Reuse it as the single source for Zod field/package rules and numeric `CatalogPackage[]` transformation instead of duplicating validation in the component.
- `frontend/src/presentation/features/admin/CatalogEditor/CatalogEditor.tsx` -- replace manual draft state and imperative submit validation with `useForm` while retaining locale, mutation, request error, conflict, saved, and package selection UX.
- `frontend/src/presentation/features/admin/CatalogEditor/` -- add the smallest nested rates editor needed for `useFieldArray`; receive context through React Hook Form and keep VND rows immutable.
- `frontend/src/presentation/features/admin/CatalogEditor/CatalogEditor.test.tsx` -- add focused component behavior tests for valid submission, blocked invalid submission, dynamic rows, and retained edits across package selection.

## Tasks & Acceptance

**Execution:**
- [ ] `frontend/package.json`, `pnpm-lock.yaml` -- install React Hook Form, its Zod resolver, and Zod as direct frontend dependencies with pnpm.
- [ ] `frontend/src/domain/catalog.ts` -- define exported form schema/types, field-level refinements, and submission output; keep `createDraft`, `validateDraft`, and `validRate` behavior compatible where useful.
- [ ] `frontend/src/presentation/features/admin/CatalogEditor/CatalogEditor.tsx` -- wire `useForm`/`zodResolver`, package selection, submit mutation, form errors, and immutable VND behavior.
- [ ] `frontend/src/presentation/features/admin/CatalogEditor/` -- extract a focused nested `useFieldArray` editor and props contract for add/remove/register behavior if the parent becomes unclear.
- [ ] `frontend/src/presentation/features/admin/CatalogEditor/CatalogEditor.test.tsx` -- prove valid save, invalid blocking, row lifecycle, and draft retention.
- [ ] `ai-sdlc/knowledge/` -- record the implementation-gate evidence in English after verification, without altering unrelated historical migration records.

**Acceptance Criteria:**
- AC01: WHEN a valid catalog is submitted, `CatalogEditor` shall send the same numeric catalog payload and call reload on success.
- AC02: WHEN any catalog or rate violates the Zod schema, the component shall not call the save gateway and shall expose invalid form controls plus the localized `invalidCatalog` alert.
- AC03: WHEN the operator switches packages, edits shall remain registered in the same form and reappear without loss.
- AC04: WHEN a non-VND rate is added or removed, React Hook Form shall own the field-array transition and the VND row shall remain disabled and protected from removal.
- AC05: The configured frontend lint, typecheck, focused tests, and build shall complete successfully.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Verification

**Commands:**
- `pnpm --dir ai-sdlc/projects/game-topup exec eslint frontend/src/domain/catalog.ts frontend/src/presentation/features/admin/CatalogEditor` -- expected: no lint violations in the changed frontend files.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend typecheck` -- expected: strict TypeScript success.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend test -- CatalogEditor.test.tsx` -- expected: all focused CatalogEditor behavior tests pass.
- `pnpm --dir ai-sdlc/projects/game-topup --filter game-topup-frontend build` -- expected: production Vite build succeeds.
