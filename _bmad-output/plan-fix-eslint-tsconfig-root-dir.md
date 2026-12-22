---
title: 'Fix frontend ESLint TSConfig root ambiguity'
type: bugfix
ticket: ''
created: '2026-12-22'
status: built
baseline_revision: 'd9a605afd3281236dd7641d3a0942e3a2beded0f'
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
  - knowledge/react-typescript/formatting.md
  - projects/game-topup/docs/knowledge/frontend-conventions/SKILL.md
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Game Topup's frontend ESLint configuration enables the TypeScript project service without an explicit root, so typescript-eslint finds both the frontend and parent project as candidate TSConfig roots and refuses to parse files.

**Approach:** Set the frontend ESLint parser's `tsconfigRootDir` explicitly to the directory containing its flat config while preserving all current lint rules and project-service behavior. Success is a clean frontend lint run without the TSConfig root parsing error.

</frozen-after-approval>

## Implementation Notes

This is a one-line, low-risk configuration correction. Reuse the established `import.meta.dirname` pattern already present in the parent Game Topup ESLint configuration; do not alter TypeScript projects, rule ownership, dependencies, or application behavior.

- Updated `projects/game-topup/frontend/eslint.config.js` to bind the TypeScript project service to the frontend config directory using `import.meta.dirname`.
- Preserved the existing project service and all lint rules; no TypeScript, dependency, or runtime configuration changed.
- Game Topup is a nested Git repository at `projects/game-topup`; review evidence therefore uses its own diff and baseline `5af786b917345b2d02ca9b0b4883e612644cec58` in addition to this workspace plan.
- Verification on 2026-12-22: `format:check`, `lint`, and `typecheck` all exited 0. No required checks were skipped; the change does not exercise application runtime behavior.

## Plan Change Log

## Review Triage Log

- `false` -- The initial root-workspace diff omitted the nested Game Topup repository change, but direct inspection of `git -C projects/game-topup diff -- frontend/eslint.config.js` confirms the promised parser configuration edit is present.
- `medium / patch` -- The plan initially listed verification expectations without execution evidence. Recorded the three successful checks, skipped-check status, and runtime limitation above.
- `false` -- The unrelated Emoji Gallery plan was pre-existing user work and was not modified or included in the Game Topup commit; the user explicitly authorized proceeding while leaving it untouched.
- `false` -- `_bmad-output` placement is required by the installed BMad Build workflow for its delivery artifact; application documentation and knowledge files were not changed.

## Verification

**Commands:**
- `pnpm --filter game-topup-frontend format:check` -- expected: the changed ESLint config satisfies committed Prettier formatting.
- `pnpm --filter game-topup-frontend lint` -- expected: ESLint completes without TSConfig root ambiguity or lint violations.
- `pnpm --filter game-topup-frontend typecheck` -- expected: TypeScript validation remains clean.

