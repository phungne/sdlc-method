---
title: 'Localize Emoji Gallery'
type: feature
ticket: ''
created: '2026-12-15'
status: built
baseline_revision: '4ce1acdec6148de63fe5ba6d68b1611785d05692'
route: oneshot
route_source: auto
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - knowledge/implementation-knowledge-gate.md
  - knowledge/react-typescript/convention.md
  - knowledge/react-typescript/bestpractices.md
  - knowledge/react-typescript/formatting.md
  - knowledge/react-typescript/frontend-conventions-gate.md
  - knowledge/clean-architecture/forFrontEnd.md
  - projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The Emoji Gallery route is reachable from a localized menu, but its page copy, image labels, preview dialog, and actions are hardcoded in English.

**Approach:** Define matching English and Vietnamese translation keys for all user-facing Emoji Gallery text and consume them through the established locale hook. Preserve literal filenames and image URLs; success is proven when gallery behavior tests pass in both locales and locale-resource parity remains valid.

</frozen-after-approval>

## Implementation Notes

This is a low-risk oneshot because it replaces presentation literals with the existing `useLocale` translation function and passes translated strings through the current MUI wrapper contracts. The feature owns translation lookup; reusable wrappers remain i18n-agnostic. Tests will initialize isolated English/Vietnamese resources and keep filenames as literal values.

- Added eight parity-checked locale keys for collection copy, accessible labels, image alt text, preview title/action, close, and download.
- Kept MUI wrappers locale-neutral by extending their string props; `EmojiGallery` owns interpolation through `useLocale`. The asset manifest now retains the numeric identity needed by localized alt text without storing English copy.
- Added focused English and Vietnamese behavior coverage while preserving literal PNG filenames and URLs.
- Formatting, frontend lint, strict TypeScript, six focused locale/gallery tests, the production build, and Chrome migration smoke all passed.

## Plan Change Log

## Review Triage Log

## Verification

**Commands:**
- `pnpm --filter game-topup-frontend format:check` -- expected: changed frontend files match committed formatting.
- `pnpm --filter game-topup-frontend lint` -- expected: frontend conventions pass.
- `pnpm --filter game-topup-frontend typecheck` -- expected: strict TypeScript passes.
- `pnpm --filter game-topup-frontend exec vitest run --config config/vite.config.ts src/presentation/features/__test__/EmojiGallery.test.tsx src/infrastructure/locales/__test__/LocaleResources.test.ts` -- expected: localized gallery behavior and resource parity pass.
- `pnpm build` -- expected: production build completes.
- `uv run --with playwright python test/migration-browser.py` -- expected: real Chrome navigation and the localized gallery destination pass.
