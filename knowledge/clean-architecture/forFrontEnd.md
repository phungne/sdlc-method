# Clean Architecture for the frontend

Use this architecture for features with client-side rules, multi-step workflows, or several I/O sources. Organize by feature and separate business decisions from rendering and browser integration.

## Layer structure

| Layer | Directory | Responsibility |
|---|---|---|
| Domain | `types/` | Domain types and interfaces. `base.d.ts` defines wrappers for legacy types, such as `type TString = string \| undefined \| null`, to standardize missing and empty values. |
| Domain | `cores/<Logic>/<Logic>Core.ts` | Class-based business logic that groups related invariants, rules, calculations, and transitions. Keep its public contract in `<Logic>Core.types.ts`. |
| Domain | `utils/` | Shared project utilities, including UI-independent formatters and data conversion helpers. |
| Domain | `enums/`, `constants/` | Business enums and constants named in `UPPER_SNAKE_CASE`. |
| Application | `usecases/<Name>UseCase/` | Orchestration factories such as TanStack Query queries and mutations. Pair `<Name>UseCase.ts` with `<Name>UseCase.types.ts`; keep shared query keys and configuration outside `usecases/`. |
| Infrastructure | `configs/` | Wrap and normalize environment configuration. Keep direct environment variable access out of presentation and domain. |
| Infrastructure | `services/` | Implement API integration with class-based clients that use Axios through `BaseRequest`. It retrieves tokens and handles shared errors before passing specific errors to use cases. |
| Infrastructure | `adapters/` | Wrap browser and device libraries for local storage, cookies, and device permissions. Presentation uses these capabilities through the appropriate boundary. |
| Presentation | `components/` | Follow Atomic Design. Wrap all third-party UI libraries in this layer before features use them. |
| Presentation | `features/` | Application UI, pages, and flows. Each `.tsx` file contains only one component. |
| Presentation | `locales/` | Translation resources and i18n configuration. |
| Presentation | `hooks/` | Presentation hooks connecting the React lifecycle, UI, and use cases. |

## Boundaries and dependency direction

Follow this import direction.

```text
presentation -> application -> domain
           \-> infrastructure
infrastructure -> domain
```

Keep the domain independent of React, Axios, browser APIs, and I/O frameworks. Keep rendering and direct storage or API access out of application code. Presentation calls use cases or hooks. Infrastructure implements I/O and is wired at the app or feature entry point.

When the framework provides fetching and caching, use TanStack Query in
application use cases as the default integration between infrastructure
services and the UI. Put pure business rules in `domain/cores`.

## Applying the architecture to a feature

- In a multi-step form, the component owns display state, a `domain/cores`
  class decides valid states and steps, the event handler calls an application
  use case, and the service validates and maps the response at the API boundary.
- Derive values from state during render. Use presentation hooks to connect the React lifecycle to the UI or external systems.
- Keep local state near its consumers. Cache server data with TanStack Query. Lift state only when several parts share ownership or need synchronization.
- Place environment wrappers in `infra/configs`, storage, cookie, and permission wrappers in `infra/adapters`, and UI library wrappers in `presentation/components`.
- Validate and map data at API and storage boundaries. The backend determines access, final pricing, and business constraints affecting persisted data.

## Review checks

- Test pure core logic with input and output examples. Test components through user interactions and loading, empty, error, or success states.
- For retries or writes, check duplicate submissions, out-of-order results, and business error responses.
- Verify that components focus on display, DTOs are mapped at boundaries, and the core runs independently of React.
- Verify that presentation accesses Axios, environment variables, browser APIs, and third-party UI components through the appropriate adapters or wrappers.

See the [React and TypeScript tech stack](../react-typescript/techstack.md), [React and TypeScript conventions](../react-typescript/convention.md), [Clean Architecture for backend](./forBackEnd.md), and [React custom hooks guide](https://react.dev/learn/reusing-logic-with-custom-hooks).
