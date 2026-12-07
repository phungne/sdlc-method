# BMad delivery

Open the workspace root in Codex or Copilot and invoke `bmad`. Choose the project before creating an initiative. Keep evidence in that project's `docs/features/<feature-id>/`. Reuse BMad artifacts as the source for requirements, architecture, tasks and results. Keep one index of links, IDs, revisions and gate decisions per feature.

| Stage | BMad workflow and evidence |
|---|---|
| BA ↔ QA | Analyst and PM/PO draft requirements and acceptance criteria. TEA reviews risk, negative paths and testability. BA resolves findings with QA. |
| Requirement Gate | Record approved scope, acceptance criteria, QA findings and their resolutions. Escalate unresolved product choices to the human. |
| SA1 → SA2 | SA1 uses BMad Architect and reads both BA and QA artifacts. SA2 reviews independently in a fresh context, checks against both inputs, then records findings against SA1's proposal. |
| Architecture Gate | Resolve blocking findings and record accepted architecture, rollback and requirement coverage before build. |
| Developer → QA + Code Reviewer | Use BMad Build. QA executes the agreed tests, and a separate reviewer uses BMad Review. Return blockers to the developer and repeat the affected checks. |
| Implementation Gate → Human Approval | Record test and review evidence, limitations and outstanding risks. A human records final approval before closure. |

Use stable requirement and acceptance IDs. Link each acceptance criterion to QA cases, architecture decisions, implementation tasks and verification evidence. Link evidence and findings back to the original IDs. Reopen affected gates when their approved inputs change.

Use the [shared engineering knowledge index](../../knowledge/README.md) to load only the files relevant to the selected project's technology and role: best practices, conventions and formatting for the stack; Clean Architecture for boundary/design decisions; and CI/CD deployment guidance for pipeline or release work. Reconcile shared guidance with the project's ADRs, configuration, lockfile and commands. Game-topup's app-specific guides are in its `docs/knowledge`. Vision keeps its domain and Rust/SQLite knowledge in the same relative directory and retains temporal backtesting, random baseline comparison and independent statistical review.
