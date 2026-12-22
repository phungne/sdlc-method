---
name: bean-group-delivery
description: Applies Bean Group BMad delivery gates. Use when the user asks to plan, implement, review, verify, or resume an application feature in the Bean Group workspace.
---

Read [the delivery policy](../../../bmad/core/delivery.md), [the shared engineering knowledge index](../../../knowledge/README.md), and [the verification evidence policy](../../../knowledge/verification-evidence.md). Identify the selected project and current gate, then invoke the relevant installed BMad skill. Load the related historical record when resuming work so open findings, deferred decisions, and prior environment limitations remain visible.

Before advancing a gate, trace each acceptance criterion to applicable evidence and classify every gap as a product defect, environment limitation, external dependency, or explicit human waiver. A request for no new unit tests limits that test type; it does not waive other applicable checks. A request to skip verification leaves the derived gate pending unless a valid waiver records the accepted risk.

When runtime evidence is used, confirm the exercised process loaded the current change. Record fallback evidence when the preferred tool or environment is unavailable, along with the behavior that remains unverified. Advance the gate only when required evidence passes or a valid human waiver covers each remaining gap, and record the decision in the project's feature index.
