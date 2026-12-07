# Clean Architecture skill review

Target: `ai-sdlc/projects/game-topup/docs/knowledge/clean-architecture/SKILL.md`

## Architecture

- **High — stale frontend ownership conflicts with current knowledge.**
  The skill presents `public/app.mjs` as the browser-adapter source of truth and
  says a function contract usually suffices in this JavaScript project. The
  current frontend is React/TypeScript with presentation features,
  `domain/cores/*Core.ts`, `application/usecases/*UseCase.ts`, `ITopupGateway`,
  and `TopupService`. Reading the skill can make a new agent place code in the
  legacy public app or use an untyped function contract instead of the accepted
  migrated structure. **Fix:** make this skill a thin Topup Atlas adapter to the
  shared Clean Architecture and React/TypeScript knowledge; retain only
  app-specific facts such as legacy `/gold`, `public/engine.mjs` compatibility,
  `ITopupGateway`, and backend boundary behavior.

- **Medium — engine ownership is underspecified.**
  `public/engine.mjs` is still shared by backend and the migrated frontend, but
  the skill calls it “domain logic” without stating that the React frontend
  accesses it through `PricingCore` and infrastructure parsers at the current
  boundary. **Fix:** name the current adapters (`PricingCore`,
  `Parsers`, backend legacy adapter) and explain that the old ES module is a
  compatibility domain implementation, not the current frontend folder layout.

- **Medium — shared knowledge has an unresolved core-placement conflict.**
  `ai-sdlc/knowledge/clean-architecture/forFrontEnd.md` places `cores/` under
  application, while the React/TypeScript convention places `domain/cores/`
  as the source of truth and the codebase follows the latter. This skill cannot
  resolve which rule wins. **Fix:** update the shared Clean Architecture
  document to identify `domain/cores` as the business-rule location and
  reserve `application/usecases` for orchestration.

## Determinism

- **Low — import-cycle detection is left to human inspection.**
  The skill asks reviewers to flag cycles, but this is a deterministic graph
  check. **Fix:** run an existing dependency-cycle check when available or add
  one to the frontend toolchain; keep the prompt focused on interpreting
  boundary findings.

## Leanness

- **Medium — the “keep validation in the core” rule lacks its rationale.**
  It does not explain that API, tests, jobs or other callers can bypass the UI.
  **Fix:** state: “Keep business validation in the core even when the UI also
  validates input, because non-UI callers may bypass UI validation.”

## Trigger

- **High — the description cannot reliably load the skill.**
  Pre-pass reports `has_use_when: false`. **Fix:** use a short summary followed
  by explicit phrases, for example: “Clean Architecture guidance for Topup
  Atlas. Use when the user says ‘apply Clean Architecture’, ‘review dependency
  boundaries’, or ‘place frontend domain and use-case code’.”

- **Low — the summary is longer than the trigger canon recommends.**
  **Fix:** reduce the opening to a five-to-eight-word third-person summary.

## Pre-pass

- 380 tokens, one prompt file, no path or manifest findings.
- Validation: `bmod_kind: none`; valid plain skill.
- No findings for customization.
