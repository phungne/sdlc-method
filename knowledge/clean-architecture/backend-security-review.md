# Backend security review

Use this guide when reviewing Bean Group backend source code, configuration, or tests. Record scope, evidence, and fix verification in a single report. See [Pentest Copilot](https://github.com/bugbasesecurity/pentest-copilot) for session organization and findings tracking. The backend criteria come from the [workspace conventions](forBackEnd.md).

- Identify the repository, commit, routes, and access permissions to review. Use synthetic test data and redact sensitive evidence.
- Check routing and API contract tests. Verify that business routes use only `POST`, authorization applies to the target resource, and request and response DTOs include `errorCode`, `errorMessage`, `error3rdParty`, and `error3rdMsg`.
- Trace input to SQL queries. Confirm that values are bound through the driver or ORM. Map allowed choices for dynamic column names or sort directions to server-defined constants.
- Check password hashing against the backend conventions. Review serializers, logs, and error handling for exposure of private data or secrets. Map provider errors to safe values before returning them through the API.
- For each finding, record the code location, impact, fix, and defensive regression check. Distinguish unverified items from findings with evidence.
