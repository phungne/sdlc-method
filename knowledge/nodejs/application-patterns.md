# Node.js application patterns

Use these patterns for Node.js backend features that expose APIs, call third-party services, or process background work. They complement the shared [Node.js conventions](./convention.md), [best practices](./bestpractices.md), and [Clean Architecture guide](./backend-clean-architecture.md). Follow the project's framework, persistence, queue, API contract, and deployment configuration where they already define a choice.

## Organize by feature and boundary

Keep related business behavior together. A feature can start with only the files it needs; add boundaries when they make business rules, integrations, or tests independently changeable.

```text
src/
  modules/
    orders/
      domain/
      application/
      ports/
      adapters/
        http/
        persistence/
        providers/
  infrastructure/
    database/
    queue/
  config/
  main.ts
```

- `domain/` holds business rules and invariants without framework, database, or provider imports.
- `application/` coordinates a use case and depends on inner-layer contracts for I/O.
- `ports/` declares the capabilities a use case needs, such as an order repository or payment client.
- `adapters/` translates HTTP, database, queue, and provider-specific details to and from internal inputs and outputs.
- `infrastructure/` holds shared technical setup. `main.ts` or an equivalent composition root creates resources, injects adapters, registers routes and workers, and owns shutdown.

Avoid creating empty layers for simple CRUD. Do not introduce a generic repository or service layer that only forwards calls. Keep framework and driver types at their adapters, and avoid barrel files that hide dependencies or create cycles.

## API CRUD flow

Keep the inbound adapter focused on protocol concerns:

1. Parse and validate the request at the HTTP boundary; treat parsed or external data as `unknown` until validated.
2. Obtain the authenticated identity from trusted request context and pass the required identity or permissions explicitly to the use case.
3. Call one use case with an internal input. Enforce business invariants and resource-level authorization in the application/domain flow, not only in the route.
4. Persist through a port owned by the application layer. Let the persistence adapter map database records and enforce database constraints; bind query parameters rather than interpolating request values.
5. Map the result or known application error to the shared API response contract. Do not expose stack traces, SQL details, provider payloads, or secrets.

For Bean Group APIs, define and call every endpoint using `POST`, including reads, updates, and deletes. Every API request and response DTO must follow the shared error-field contract (`errorCode`, `errorMessage`, `error3rdParty`, and `error3rdMsg`); follow the [backend API and security conventions](../clean-architecture/forBackEnd.md) and existing project DTOs for field types and nullability.

Use transactions when a use case must update related records atomically. Define duplicate-submission behavior for retryable mutations and enforce it at the application and persistence boundaries. For collections, define bounded pagination and stable ordering instead of returning an unbounded result set.

## Request security and API boundaries

- Authenticate at the inbound adapter, then authorize each operation against the requested resource in the application flow. Never treat a client-supplied user, tenant, or owner ID as proof of access.
- Enforce request body, file, and collection size limits before expensive parsing or processing. Apply rate limits or other abuse controls to endpoints that are public, costly, or sensitive, using the project's existing infrastructure.
- Verify signatures and timestamps for inbound provider webhooks. Reject invalid or stale events and make accepted event handling idempotent.
- Validate and normalize input once at the boundary. Keep transport DTOs separate from domain values, and map known validation and authorization failures to the shared API response contract.
- Keep authorization decisions, credentials, personal data, and internal error details out of logs and public responses.

Follow the [backend API and security conventions](../clean-architecture/forBackEnd.md) for the mandatory endpoint and DTO rules. Use the [backend security review guide](../clean-architecture/backend-security-review.md) for broader security checks rather than duplicating its full checklist here.

## Persistence and data consistency

- Put schema changes in the project's migration workflow. For rolling deployments, make changes compatible with both the old and new application versions until the rollout completes.
- Use database constraints, such as unique and foreign-key constraints, to protect invariants under concurrent requests. An application-level check alone cannot prevent two requests from racing.
- Choose transaction boundaries around the business invariant that must remain atomic. Do not hold a database transaction open while waiting on a third-party network call.
- Use optimistic concurrency, locking, or another project-supported mechanism when concurrent updates could overwrite meaningful changes. Return a known conflict outcome instead of silently losing an update.
- Choose offset or cursor pagination based on the data and query requirements. Always validate and cap page sizes and use a deterministic ordering.
- Keep cross-system consistency explicit. For example, use the transactional outbox pattern when a committed database change must reliably produce a queue message or event.

## Runtime, observability, and resilience

- Validate required configuration once at startup and inject typed configuration and long-lived clients from the composition root. Do not read environment variables throughout business logic or create a new connection pool/client per request.
- Define request and dependency deadlines. Propagate cancellation when the framework or client supports it, and bound concurrency so slow dependencies cannot exhaust memory or connections.
- Use structured logs and propagate request/correlation IDs across provider calls and queued work. Record useful operational signals such as request latency, dependency failures, queue age, and exhausted retries without logging secrets or unnecessary personal data.
- Distinguish liveness from readiness. A liveness check reports whether the process can continue; readiness reports whether it should receive work based on the dependencies required to serve it.
- On shutdown, stop accepting new requests and jobs, drain in-flight work within a deadline, and close shared clients and pools. Follow the [Node.js operational practices](./bestpractices.md) for signal handling and resource cleanup.
- Keep CPU-intensive work off the event loop. Stream large payloads where practical, and bound input size, fan-out, and in-memory buffering. Add caching only when freshness, invalidation, and failure behavior are defined.

## Third-party integrations

Place provider-specific HTTP/SDK code in an adapter that implements an application-owned port. Keep provider request/response types, authentication, and error formats out of domain models and public API DTOs.

- Validate required configuration at startup and source credentials from the deployment environment or secret manager.
- Set explicit connection and request timeouts. Bound response sizes where supported, and validate provider responses before using them.
- Retry only transient failures and only when the operation is idempotent or protected against duplicate effects. Use bounded attempts with backoff; do not retry validation, authorization, or other permanent failures.
- Translate provider failures into a small set of internal outcomes. Preserve diagnostic context safely, redact sensitive fields, and let the HTTP adapter choose the public error response.
- Test use cases with a fake port. Test the real adapter separately for request mapping, response validation, timeout/retry behavior, and error translation.

## Background jobs

Use background processing for work that should not hold an API request open, needs independent retry, or can be processed asynchronously. Prefer a durable queue when work must survive process restarts or be retried across deployments; use in-process scheduling only when losing or restarting the work is acceptable.

- Enqueue a small, versionable payload containing validated identifiers and required business inputs, not live objects, credentials, or full request data.
- If a database change and enqueue must succeed together, use a transactional outbox or another project-supported atomic handoff; a database commit followed by a separate enqueue can lose the job.
- Make handlers idempotent because queues and workers may deliver a job more than once. Define the duplicate key or state transition that prevents repeating external effects.
- Bound concurrency, execution time, and retry attempts. Use backoff for transient failures; route exhausted or permanently invalid jobs to the queue's failure/dead-letter mechanism with enough redacted context for diagnosis.
- On `SIGTERM`, stop accepting new work, allow in-flight jobs to finish within a deadline, then close queue, database, and provider resources. Do not rely on cleanup after `SIGKILL`.

Test job logic as a use case with fake ports. Add adapter/integration tests for serialization, acknowledgement, retry classification, duplicate delivery, and shutdown behavior that the selected queue or runtime supports.

## Test design by boundary

- Unit test domain rules with deterministic inputs and no I/O.
- Test use cases with fake ports for success, business failures, authorization failures, and dependency failures.
- Test HTTP, database, provider, and queue adapters at their boundaries for contract mapping, validation, constraints, timeout/cancellation, and error translation.
- Add concurrency, transaction, duplicate-delivery, or idempotency tests when correctness depends on those guarantees.
- Keep tests independent of live third-party services. Use the project's test doubles or controlled local test servers for provider behavior.
- Reserve end-to-end tests for critical flows that need proof across multiple real application boundaries; do not make every business rule depend on a full server and database setup.

## Review checklist

- Is each request, provider response, and job payload validated at its boundary?
- Are authentication and resource authorization enforced, and do data limits prevent unbounded work?
- Do database constraints and transaction/concurrency choices protect the business invariants?
- Are duplicate submissions, job redelivery, deadlines, retries, cancellation, and shutdown behavior explicit?
- Can operators correlate a request or job across logs without exposing secrets or sensitive data?
- Are public errors consistent with the shared API contract and free of private or provider-internal data?
- Do tests cover pure rules, use-case outcomes, adapter failure modes, and the critical concurrency guarantees?
