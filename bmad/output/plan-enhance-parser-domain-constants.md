---
title: 'Enhance parser domain constants'
type: refactor
ticket: ''
created: '2026-12-06'
status: in-progress
baseline_revision: ''
route: oneshot
route_source: auto
risk: medium
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context:
  - ai-sdlc/knowledge/react-typescript/convention.md
  - ai-sdlc/knowledge/clean-architecture/forFrontEnd.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `Parsers.ts` embeds pricing-domain values and validation literals, so the API boundary duplicates business vocabulary and makes contract changes error-prone.

**Approach:** Define reusable pricing constants and enum-like value sets in the domain, keep parser-only validation constants beside the parser, consume them in the parser and its types, and strengthen the shared frontend convention so all Bean Group projects apply the same ownership rule.

**Success signal:** The parser contains no inline VND, FX status, provider, provider-status, schema-version, benchmark-denomination, or regex literals, while its focused tests and frontend quality gates pass unchanged.

</frozen-after-approval>

## Code Map

- `ai-sdlc/projects/game-topup/frontend/src/domain/types/Pricing/Pricing.types.ts` -- currently owns the duplicated `TFxStatus` string union; derive it from domain runtime constants.
- `ai-sdlc/projects/game-topup/frontend/src/domain/constants/` -- existing home for business-significant runtime values; add pricing contract constants here without importing infrastructure.
- `ai-sdlc/projects/game-topup/frontend/src/infrastructure/services/utils/Parsers/Parsers.ts` -- API-boundary validation to consume domain vocabulary and local parser constants.
- `ai-sdlc/projects/game-topup/frontend/src/infrastructure/services/utils/__test__/Parsers.test.ts` -- focused regression coverage; preserve accepted and rejected payload behavior.
- `ai-sdlc/knowledge/react-typescript/convention.md` -- cross-project source of truth for constant ownership and enum-like closed value sets.

## Tasks & Acceptance

**Execution:**
- [ ] Add domain pricing constants for base currency, FX statuses, evidence providers/statuses, response schema version, and benchmark denomination; derive `TFxStatus` from the runtime status values.
- [ ] Add parser-local constants for the response error contract and ISO currency pattern, then replace all matching inline literals in `Parsers.ts`; derive provider cardinality from the provider collection.
- [ ] Update the shared React/TypeScript convention with a framework-neutral rule: closed business vocabularies and invariant IDs belong in domain constants/enums, while syntax-only patterns stay at their validation boundary.
- [ ] Run focused parser tests plus format check, lint, typecheck, and build.

**Acceptance Criteria:**
- WHEN pricing payloads are parsed, the system shall preserve all current acceptance and rejection behavior using named constants rather than duplicated business literals.
- WHEN TypeScript checks pricing status values, the system shall derive the type from the same runtime values used by validation.
- WHEN a Bean Group project introduces a repeated or business-significant identifier, status, provider, currency, schema version, or invariant number, the shared convention shall direct it to the owning domain rather than an infrastructure implementation.
- WHEN a regex expresses only boundary syntax, the shared convention shall keep it as a named constant beside that boundary rather than treating it as domain policy.

## Implementation Notes

This is a oneshot refactor because the expected production and guidance diff is under 100 lines and changes no external contract. Risk is medium because a mistaken value set could reject valid pricing responses or accept invalid evidence.

## Plan Change Log

## Review Triage Log

## Verification

**Commands:**
- `pnpm test -- src/infrastructure/services/utils/__test__/Parsers.test.ts` from `ai-sdlc/projects/game-topup/frontend` -- expected: focused parser suite passes.
- `pnpm format:check` -- expected: formatting passes.
- `pnpm lint` -- expected: lint passes.
- `pnpm typecheck` -- expected: TypeScript passes.
- `pnpm build` -- expected: production build passes.
