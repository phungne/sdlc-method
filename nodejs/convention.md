# Node.js conventions

## Backend TypeScript

- Enable `strict`, `noUncheckedIndexedAccess`, and `exactOptionalPropertyTypes`. Keep implicit `any`, null checking, and unknown catch variables under strict mode. Type-check the backend, its entry points, and its TypeScript tests and fixtures.
- Prohibit explicit and implicit `any`, unsafe assignments, arguments, calls, member access, and returns. Prohibit type assertions, non-null assertions, and TypeScript suppression comments. Type contracts at module boundaries and let TypeScript infer local values from typed inputs.
- Treat unvalidated HTTP payloads, parsed JSON, provider responses, and database values as `unknown` at the boundary. Use a parser, schema, or type guard before accessing fields or passing values into application logic.
- In full-stack projects, reuse the frontend's shared TypeScript ESLint rules and Prettier settings. Scope browser and React rules to the frontend. Apply Node globals and type-aware lint rules to backend code, tests, and project-owned TypeScript declarations.
- Include backend and frontend checks in the project verification commands. Run formatting, lint, typecheck, tests, and build before handoff.

## Naming and modules

- Use `camelCase` for variables and functions, `PascalCase` for classes and types, and `UPPER_SNAKE_CASE` for truly immutable module constants. Choose descriptive names and avoid obscure internal abbreviations.
- Prefix TypeScript types with `T` and interfaces with `I`, as in `TUserStatus` and `IUserDTO`. For contracts shared with the frontend, follow the [React and TypeScript conventions](../react-typescript/convention.md) for naming, base DTOs, nullability, and restrictions on `any`, `unknown`, and type assertions.
- Give each function one clear responsibility. Separate parsing, validation, and side effects from business logic. Keep configuration loading, dependency initialization, and reusable logic in distinct modules.
- Use `const` by default and `let` for reassignment. Avoid `var`. Prefer `async`/`await` and always await, return, or explicitly handle promises.
- Export only what consumers need. Keep internal helpers private. Avoid barrel files that cause dependency cycles or obscure symbol origins.
