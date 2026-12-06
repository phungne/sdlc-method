# Node.js conventions

## Naming and modules

- Use `camelCase` for variables and functions, `PascalCase` for classes and types, and `UPPER_SNAKE_CASE` for truly immutable module constants. Choose descriptive names and avoid obscure internal abbreviations.
- Prefix TypeScript types with `T` and interfaces with `I`, as in `TUserStatus` and `IUserDTO`. For contracts shared with the frontend, follow the [React and TypeScript conventions](../react-typescript/convention.md) for naming, base DTOs, nullability, and restrictions on `any`, `unknown`, and type assertions.
- Give each function one clear responsibility. Separate parsing, validation, and side effects from business logic. Keep configuration loading, dependency initialization, and reusable logic in distinct modules.
- Use `const` by default and `let` for reassignment. Avoid `var`. Prefer `async`/`await` and always await, return, or explicitly handle promises.
- Export only what consumers need. Keep internal helpers private. Avoid barrel files that cause dependency cycles or obscure symbol origins.
