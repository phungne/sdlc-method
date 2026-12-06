# Node.js formatting

## Precedence

If rules differ, follow committed project configuration and scripts first, then local conventions in `AGENTS.md` or project docs, then these technology guidelines, and finally standard formatter defaults. Keep repository-wide reformatting separate from functional changes.

## General rules

- Let the formatter determine whitespace, line breaks, commas, and brackets. Preserve stable formatter output.
- Pin formatter and linter versions through dependencies, the toolchain, or CI. Match editor format-on-save configuration and versions to CI.
- Use UTF-8, LF, one final newline, and no trailing whitespace. Follow `.editorconfig` where present.
- Let the formatter set line width. Keep prose and comments readable, and preserve URLs, tables, generated files, and strings that cannot be split.
- Format changed files only. Keep formatter and configuration changes in a separate commit or PR where possible to preserve blame history.
- Format generated code, vendor code, build output, and lockfiles only with the tools that own them.

## JavaScript, TypeScript, and React

- Use the project's formatter, typically Prettier or Biome. If absent, agree on scope and script or CI integration before adding one.
- Use the formatter for style and the linter for errors, bug patterns, and conventions beyond formatting. Avoid conflicting lint rules that only enforce formatting.
- Sort imports using the configured project tool. Otherwise, follow existing grouping and avoid bulk reordering in unrelated changes.
- Run repository scripts such as `npm run format:check`, `npm run lint`, and `npm run typecheck`. Verify script names per app.

## Markdown, JSON, YAML, and TOML

- Keep headings hierarchical, leave blank lines around headings, lists, and code fences, and label code fences when the language is known. Use relative paths for internal links.
- Use a standard JSON formatter or parser and omit comments. Indent YAML with spaces and quote ambiguous values. Follow project tooling conventions for TOML.
- Preserve large data files and fixtures when formatting would change test meaning or make the diff difficult to review.

## Minimum checks

Before handoff, run formatting checks for changed files, followed by the lint, typecheck, test, and build scripts the project provides. Limit auto-fixes to the change scope and inspect the diff for unexpected formatter or import reordering changes.

See [Prettier rationale](https://prettier.io/docs/rationale), [typescript-eslint shared configs](https://typescript-eslint.io/users/configs/), [Rust Style Guide](https://doc.rust-lang.org/style-guide/), and [Cargo.toml conventions](https://doc.rust-lang.org/style-guide/cargo.html).
