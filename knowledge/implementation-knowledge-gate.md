# Implementation knowledge gate

Apply this gate to every application code change, including direct edits and delegated implementation.

1. Before editing, identify the target project and technologies. Read the relevant shared guides and project knowledge. Record their paths and applicable constraints in the implementation plan. For a small direct edit, record them in the task handoff context. [Shared engineering knowledge](README.md)
2. Pass those paths and constraints to delegated implementers and reviewers. For BMad Build, include the source paths in the plan's `context:` so each participant can read them.
3. Before marking work built, compare the diff against the recorded constraints and run the applicable project checks. Apply the [verification evidence and waiver policy](verification-evidence.md): record evidence for the checks, distinguish skipped test types from skipped verification, and prove that any exercised runtime loaded the current change. Fix violations before handoff. Surface any unresolved conflict, stale runtime, or missing verification and leave the gate pending unless a valid human waiver explicitly covers it.

## Engineering decisions

Apply these considerations when designing, implementing, refactoring, or reviewing code. Scale the evidence to the change. A small edit can use a short handoff. For significant choices, record the existing implementation considered, the chosen owner, and the reason for the choice.

- Search the affected project for equivalent functions, services, hooks, components, types, constants, and domain models. Inspect their callers and tests before reusing or extending them. Preserve existing behavior.
- Choose representations by meaning and ownership. Keep obvious one-off literals local. Name stable business values; use a domain type, union, or enum when a closed set needs validation or exhaustive handling. Use configuration for values that vary by deployment or policy. Validate external values at the boundary and use approved secret storage for secrets.
- Keep functions cohesive, dependencies explicit, and business rules testable. Extract when it clarifies responsibility, supports meaningful reuse, or isolates behavior worth testing. Prefer simple composition and keep one-off logic local when extraction adds indirection.
- For every implementation task, define stable constants, enums, or domain types instead of scattering literals. Keep reusable business rules and domain logic in `domain/core` or `domain/utils` when that is the project layout, or in the nearest established domain boundary; do not put domain logic in UI, infrastructure, or framework adapters.
- Before completing a task, check the change for duplicate literals and responsibilities, hard-coded business values, and logic that belongs in a reusable domain helper. Split or extract when it improves clarity or reuse without adding speculative abstraction.
- Follow project dependency direction and module ownership. Check for cycles and cross-domain coupling. Keep business rules independent of infrastructure where the project defines that boundary.
- Prefer a suitable, maintained third-party library for complex logic or UI. Check existing dependencies first and keep usage behind the project's established interfaces or UI wrappers. Import only the exports or public submodules the feature uses. Avoid whole-library imports when a narrower supported import exists.
- Consider readability, DRY, SOLID, KISS, YAGNI, encapsulation, dependency cost, type safety, defensive validation, error handling, security, regression risk, performance, and accessibility where applicable. Treat these as decision criteria and apply patterns only when they solve an identified problem.

At handoff, list executed checks with their results and identify skipped checks, unavailable environments, fallback evidence, and remaining limitations. A failed required check keeps the gate pending. A request to skip tests does not create a passing result; record any human waiver separately from the derived verification decision. Record an existing failure separately only when a baseline comparison supports that classification.

For example, a React feature using an external UI library must respect the presentation wrapper rule. Verify the import boundary in the diff as well as the behavior in tests. [React and TypeScript conventions](react-typescript/convention.md)
