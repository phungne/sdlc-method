# Rust best practices

## Ownership and control flow

- Borrow data for read-only access. Transfer ownership when the receiver needs to retain it. Accept `&str`, `&[T]`, or another suitable reference when container-specific behavior is unnecessary.
- Clone only when separate ownership is required. Address borrow checker errors at the ownership boundary. Explain intentionally expensive clones in a name or comment when helpful.
- Prefer clear iterators and pattern matching. Keep business steps easy to debug and use early returns to clarify the success path.
- Use safe abstractions whenever they suffice. Keep each `unsafe` block small and document the safety invariant guaranteed by callers or surrounding code.

## Errors, async, and observability

- Return `Result` for recoverable file, database, and network failures. Add context and preserve the source when propagating errors. Prefer structured errors in libraries and project-standard wrappers in applications.
- Reserve panics for broken internal invariants or unrecoverable states. Avoid `unwrap` on untrusted runtime data. In `expect` messages, explain the invariant.
- Use the async runtime's facilities for blocking I/O and CPU-intensive work. Avoid holding locks across `.await` and define timeouts and cancellation for external I/O.
- Log errors at the boundary that owns the handling decision. Keep secrets and sensitive data out of error context.

## Documentation, testing, and quality

- Use `///` to document non-obvious public APIs, including purpose, invariants, errors, and panics. Make examples runnable as doctests when appropriate.
- Place unit tests near the module for local logic and integration tests at the public contract. Name tests for behavior and conditions. Keep them independent of execution order and shared state.
- Run `cargo clippy --all-targets --all-features -- -D warnings` and `cargo test --all-features` when supported. If targets or features conflict, use the project's documented command matrix.
- Keep `#[allow(...)]` exceptions scoped to the smallest possible item. Document intentional design exceptions.

See the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [Rust Book error handling chapter](https://doc.rust-lang.org/book/ch09-00-error-handling.html), and [Clippy usage](https://doc.rust-lang.org/clippy/usage.html).
