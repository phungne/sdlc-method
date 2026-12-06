# React and TypeScript tech stack

React and TypeScript frontends use a micro-frontend architecture in a Turborepo monorepo.

## Required technologies

| Technology | Purpose |
|---|---|
| Turborepo | Manage tasks, caching, and package boundaries in the micro-frontend monorepo. |
| pnpm | Sole package manager, workspace manager, and lockfile provider for the Turborepo monorepo. |
| Vite | Development server and production bundler. |
| React | UI runtime. |
| TypeScript | Required type system in `strict` mode. Keep these checks enabled when fixing errors. |
| ESLint | Enforce conventions and catch errors statically. |
| Vitest | Vite-integrated unit and component testing with scripts configured per package. |
| TanStack Query | Manage server state, caching, queries, and mutations between services and presentation. |
| TanStack Router | File-based, type-safe micro-frontend routing when required by the app. |
| Axios | HTTP client accessed only through infrastructure services and `BaseRequest`. |
| i18n-next backend | Load locale resources through the backend. Presentation accesses them through configuration or an i18n adapter. |
| Virtualso | Virtualized tables for large datasets. |
| Tailwind CSS | Utility styling with a standard base font size of `1rem`. |

## Usage boundaries

- Use pnpm for installation and scripts. Keep one package manager and lockfile per workspace.
- Share TypeScript, ESLint, Vite, and test configuration through monorepo packages or configuration, with app-specific or package-specific extensions as needed.
- Keep TanStack Query out of services. Use cases create queries and mutations for presentation.
- Access Axios through services and third-party table libraries through presentation wrappers.
- Keep theme, spacing, and font scale consistent. Use rem units for fonts by default with a standard root font size of `1rem`.

Confirm actual package and script names in each project's `package.json`, `turbo.json`, and lockfile before applying this guide. Use committed configuration for project-specific details.
