# Verification evidence and waivers

Use this policy when planning, implementing, reviewing, or closing an application change. Verification proves the changed behavior at the strongest practical boundary; a missing tool or credential changes the available evidence, not the meaning of a passing gate.

## Evidence levels

Record each applicable level as passed, failed, unavailable, or not applicable, with the command or observation that supports the result.

| Level | Evidence | Typical use |
|---|---|---|
| Static | Formatting, lint, type checking, syntax, schema, or build checks | Structural correctness and toolchain integration |
| Automated behavior | Unit, component, contract, or integration tests with assertions on changed outcomes | Deterministic rules and controlled boundaries |
| Runtime integration | The built application or service exercised through its real local entry point | Wiring, process configuration, persistence, and cross-component behavior |
| Browser or client | The supported client exercises the changed user journey | Rendering, interaction, accessibility, and client/server state |
| Live external system | The change runs against the intended third-party service or configured environment | Credentials, permissions, delivery, provider behavior, and operational readiness |

Lower-level evidence does not silently substitute for a required higher level. When a level is unavailable, record the missing capability, the attempted command or prerequisite check, the fallback evidence used, and the residual behavior that remains unverified.

## Interpreting test constraints

Treat these instructions differently:

- **No new unit tests** limits new unit-test files or cases. Run relevant existing checks and add or use integration, runtime, browser, or manual evidence where needed.
- **Do not run unit tests** excludes that command for the current work. It does not waive lint, type checking, build, integration, runtime, browser, or live verification unless the user explicitly excludes those too.
- **Skip all testing or verification** is a requested waiver, not a passing result. Keep the derived verification decision pending or failed, record the unverified acceptance criteria and risks, and apply a human waiver only through the contract below.

Deleting or weakening tests is an implementation change. A request not to add tests does not authorize deleting existing regression coverage unless the removal is explicitly in scope and replacement evidence is identified.

## Environment and runtime readiness

Check prerequisites early enough to change the plan: repository location, package manager and lockfile, required executables, browser path, credentials, permissions, ports, services, and network access. Prefer a project-supported alternative when the default tool is unavailable, and state why the alternative observes the same behavior.

For long-running processes, prove that the exercised runtime loaded the current change. Record its working directory, command or process identity, listening endpoint, and a response or version signal tied to the current code. A successful check against a stale process is not evidence for the change.

Fixture or mock evidence can close behavior that intentionally excludes the live dependency. It cannot establish credentials, permissions, provider delivery, or other live-system claims. Keep those claims open or explicitly out of scope.

## Gate decision

A feature can reach `DONE` when every acceptance criterion has applicable passing evidence, or when remaining gaps have a valid human waiver. An unavailable tool is not automatically blocking when equivalent evidence covers the same observable behavior; document the equivalence and residual risk. Missing live evidence remains blocking when live integration is itself an acceptance criterion or is needed to establish permissions, delivery, destructive effects, or operational readiness.

Keep the gate `OPEN` or pending when a required check failed, a blocking review finding remains, the running system is stale or unknown, or required evidence is absent without a valid waiver. Report implementation completion separately from verification and acceptance.

## Human waiver contract

A waiver records an accepted risk; it does not turn missing evidence into a pass. Record all of the following:

- Waiver ID and the acceptance criteria, checks, or environments it covers.
- Reason the evidence cannot or will not be obtained now.
- Named approver and role, with approval date.
- Expiry or the event that ends the waiver.
- Residual risk and affected users or operations.
- Monitoring or containment while the waiver is active.
- Remediation owner, target date, and the evidence required to close it.

Security vulnerabilities and unverified destructive or access-control behavior require resolution rather than a verification waiver. Preserve the derived gate result alongside any human override so later work can see the original gap.
