# Clean Architecture for Node.js backends

Apply the [shared backend architecture and mandatory API conventions](../clean-architecture/forBackEnd.md). Express and MongoDB illustrate the boundaries below. Use the framework and database selected by the project.

| Boundary | Node.js responsibilities |
|---|---|
| Domain | Model business rules and invariants in plain TypeScript. Pass time or generated identifiers explicitly when business rules need them. |
| Application | Coordinate one operation and define the ports it needs, such as `IOrderRepository`. Use internal inputs and outputs that are independent of HTTP and persistence. |
| HTTP adapter | Register a `POST` route, validate the request DTO, obtain the authenticated identity, and call the use case. Map results and errors to the shared API contract and redact provider details. |
| Persistence adapter | Implement the repository port. Convert driver-specific identifiers and records to domain values. Use parameter binding with SQL and construct MongoDB filters from validated fields and server-defined operators. |
| Composition root | Create the database connection, adapters, and use cases, then register the routes and manage resource lifecycles. |

## Adopt incrementally

Choose an existing flow where business rules are coupled to the framework or database. Characterize the route contract, move business decisions into the domain or use case, and wrap existing persistence behind a port owned by the use case. Keep the established route and response shape during extraction. Apply the project's authorization, transaction, and retry requirements at their respective boundaries.

Test domain invariants and use cases with deterministic inputs and fake ports. Use integration tests to verify database mapping and constraints, and HTTP contract tests to verify request validation, authorization, response mapping, and error translation. Keep the existing structure for simple CRUD when there is no boundary that needs to be tested or changed independently.

See [Josh Batey's Express and MongoDB walkthrough](https://dev.to/bateyjosue/mastering-clean-architecture-in-nodejs-a-practical-guide-for-express-and-mongodb-4ajl) for the implementation pattern and [Wondel's Clean Architecture skill](https://skills.wondel.ai/skills/clean-architecture/) for guidance on dependency direction and boundary design.
