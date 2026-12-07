# Clean Architecture for the backend

Use this architecture for workflows that coordinate multiple business rules, data sources, or external integrations. Keep business rules independent of protocols, frameworks, and storage so they can be tested through explicit inputs and outputs.

## Boundaries and dependency direction

| Layer | Responsibility |
|---|---|
| Domain | Business models, calculations, and constraints. Accept time or reference data as inputs when rules require them. |
| Application | Coordinate use cases, enforce business authorization, set transaction boundaries, and declare the I/O capabilities required by use cases. |
| Inbound adapter | HTTP handler, CLI, or consumer. Parse and validate input, obtain identity from the authenticated context, invoke the use case, and map the result to the protocol. |
| Outbound adapter | Implement storage, API calls, event publication, or clock access. Map driver or provider data and errors at the boundary. |
| Composition root | Wire use cases to concrete adapters and manage resource lifecycles. |

Source imports point from adapters toward application and domain. Use cases call contracts owned by an inner layer for I/O. Adapters implement the contracts and are injected at the composition root. A contract may be a function, TypeScript interface, or Rust trait. Keep HTTP DTOs, framework types, and SQL records in adapters.

## Mandatory API and security conventions

- Define and call every API endpoint using HTTP `POST`, including reads, updates, and deletes. Do not create endpoints using `GET`, `PUT`, `PATCH`, or `DELETE`.
- Use parameterized queries, prepared statements, or a query builder or ORM with parameter binding for every SQL query. Keep request values out of SQL concatenation or interpolation. Validate inputs and enforce least-privilege database access.
- Include `errorCode`, `errorMessage`, `error3rdParty`, and `error3rdMsg` in the shared shape of every API request and response DTO. Specify field types and whether null or empty values are allowed. Keep names and fields consistent across endpoints.
- Hash passwords with a one-way password hashing algorithm such as Argon2id or bcrypt and a salt managed by a trusted library. Never store plaintext or reversibly encrypted passwords. Keep passwords out of logs, errors, events, and responses.
- Keep private data and secrets out of API responses, logs, source code, public configuration, and error messages. Remove or redact password hashes, tokens, API keys, private keys, connection strings, internal details, and stack traces before they leave through an outbound adapter.
- Follow the [Node.js conventions](../nodejs/convention.md) for TypeScript types and interfaces. Use the same naming and nullability rules in contracts shared with the frontend.

## Applying the architecture to a feature

- In an order creation use case, the handler maps the request to inputs such as item ID and quantity. The domain checks quantity and business constraints. The application coordinates order persistence and inventory deduction in one transaction when both must succeed together. The database adapter implements the transaction.
- Distinguish business errors from infrastructure errors. A use case can return a typed out-of-stock error. The HTTP adapter selects the status and response body defined by the API contract.
- Define duplicate handling in the use case for operations that can be resubmitted and enforce it through storage. Handle side effects outside the database according to the feature's consistency requirements.
- Keep the existing structure for simple CRUD. Extract a module or port when a boundary needs testing, an integration needs replacement, or a rule needs reuse.

## Review checks

- Domain tests run without a server, database, or network.
- Test use case success and significant failure paths with fake adapters. Use integration tests with the real driver for mapping, constraints, and rollback when needed.
- Trace the entry point to the business rules, resource authorization, and error handling. Look for reversed imports, dependency cycles, or provider data leaking into the core.
- Verify that endpoints use only `POST`, SQL queries bind parameters, requests and responses include all required error fields, passwords are securely hashed, and private data is protected.

See [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).
