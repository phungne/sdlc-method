# Node.js best practices

## Toolchain and modules

- Choose a supported LTS release for new runtimes. Pin it through `engines`, a version file, or an image and align local development, CI, build, and deployment.
- Use the repository package manager and lockfile. For npm, run `npm ci` in CI. Keep package manager changes separate from unrelated work and use one lockfile.
- Follow the package's ESM or CommonJS convention. Prefer ESM for new packages and set `"type": "module"` explicitly. Use `require` and `import` consistently.
- Define development, verification, and run commands in the `scripts` section of `package.json`. Reuse these scripts in CI.

## System boundaries and errors

- Validate environment variables at startup and fail fast with actionable messages. Supply secrets through the deployment system and keep secrets, tokens, cookies, and sensitive data out of logs.
- Validate untrusted data at HTTP, queue, file, and database boundaries. Normalize it once and pass explicit internal types into the core.
- Throw or return `Error` objects. Preserve `cause` and add context when wrapping errors. Catch errors only to recover, map them, or add context.
- Set timeouts for external I/O. Retry only idempotent operations or operations with duplicate handling, using backoff and bounded attempts.
- Keep synchronous I/O and CPU-intensive work off the request event loop. Use a suitable worker, job, or process.

## Operations and testing

- On shutdown, long-running services must stop accepting requests, wait for in-flight work within a deadline, and close connections. Handle `SIGTERM` explicitly. Cleanup cannot run on `SIGKILL`.
- Use structured logs with appropriate levels and correlation or request IDs when supported. Log each error at the layer that owns the handling decision.
- Unit test pure logic. Integration test I/O boundaries, timeouts, cancellation, and shutdown. Use `node:test` when sufficient or use the project's chosen test runner.
- Run the existing format, lint, typecheck, test, and build scripts before handoff. In plain JavaScript projects without linting or type checking, run `node --check` on the entry point.

See [Node.js releases](https://nodejs.org/en/about/previous-releases), [package entry points](https://nodejs.org/api/packages.html), [event loop guidance](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop), and [asynchronous error handling](https://nodejs.org/api/errors.html).
