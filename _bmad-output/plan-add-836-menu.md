---
title: 'Add 836 gallery navigation menu'
type: feature
ticket: ''
created: '2026-12-15'
status: built
baseline_revision: '16894a781bd95e1c9b2e8c22c30d993f3f0e7ab0'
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

**Problem:** The public 836 emoji gallery exists at `/836`, but users navigating the main dashboard have no menu entry that exposes it.

**Approach:** Add a localized Emoji Gallery link with a suitable icon to the existing sidebar navigation. The link must navigate to `/836`, remain usable in collapsed and expanded sidebar states, and preserve the current dashboard, Gold, locale, and responsive navigation behavior; success is proven by the production browser smoke.

</frozen-after-approval>

## Implementation Notes

This is a low-risk oneshot because it extends the established `AppShell` link pattern and locale resources without changing routing or gallery behavior. Relevant ownership: `AppShell.tsx` owns sidebar items, both translation JSON files must retain key parity, `LocaleResources.test.ts` pins the resource count, and `test/migration-browser.py` exercises the real responsive sidebar.

- Added a Lucide Images menu item after Gold using the existing TanStack `Link` pattern, with localized accessible name and collapsed-sidebar title.
- Added English and Vietnamese labels, updated locale resource cardinality, and extended the production Chrome smoke to verify the responsive menu exposes an `/836` link.
- Verification passed for formatting, frontend lint, TypeScript, focused locale parity, production build, and Chrome migration smoke. The full frontend suite retained unrelated Admin/CatalogEditor timeouts already observed before this menu change; 67/69 tests passed in this run.

## Plan Change Log

## Review Triage Log

- `medium` — `test/migration-browser.py:218-227`: the initial smoke only checked the expanded menu link's `href`. Patched it to verify visibility in expanded mobile and collapsed desktop states, the collapsed title, actual navigation to `/836`, and the gallery heading at the destination.

## Verification

**Commands:**
- `pnpm --filter game-topup-frontend format:check` -- expected: changed frontend files match committed formatting.
- `pnpm --filter game-topup-frontend lint` -- expected: frontend conventions pass.
- `pnpm --filter game-topup-frontend typecheck` -- expected: strict TypeScript passes.
- `pnpm --filter game-topup-frontend test` -- expected: frontend tests pass except any baseline-confirmed unrelated failure.
- `pnpm build` -- expected: production build completes.
- `uv run --with playwright python test/migration-browser.py` -- expected: Chrome confirms the menu and existing responsive navigation behavior.
