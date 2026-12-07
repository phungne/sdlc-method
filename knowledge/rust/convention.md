# Rust conventions

## Naming, modules, and APIs

- Use `snake_case` for modules, files, functions, and variables, `UpperCamelCase` for structs, enums, and traits, and `SCREAMING_SNAKE_CASE` for constants and statics.
- Choose names that reflect roles and units. Keep item names concise within their module, as in `user::User`. Avoid unclear abbreviations.
- Keep modules focused and public APIs small. Use `pub(crate)` for crate-only sharing. Re-export deliberately at boundaries and avoid glob exports in public APIs.
- Design types to make invalid states difficult to represent. Use enums for mutually exclusive cases and newtypes when primitives have distinct semantics or invariants.
