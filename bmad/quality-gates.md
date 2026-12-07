# Quality gates and review loops

The quality process has a **native BMAD layer** and a **Bean Group policy layer**. Native skills provide workflows; the local policy turns selected reviews into explicit approval gates.

## Gate flow

```mermaid
flowchart TD
    START["Work request"] --> IN["Native: choose relevant agent / skill"]
    IN --> REQ["Custom: BA + QA shape requirements"]
    REQ --> RG{"Requirement gate: scope, ACs, QA findings resolved?"}
    RG -->|No| RQ["Human resolves product choice"]
    RQ --> REQ
    RG -->|Yes| ARCH["Custom: SA1 architecture uses BA + QA artifacts"]
    ARCH --> CHECK["Custom: SA2 independently checks proposal against inputs"]
    CHECK --> AG{"Architecture gate: blockers resolved, rollback and coverage recorded?"}
    AG -->|No| AR["SA1 resolves; repeat SA2 check"]
    AR --> CHECK
    AG -->|Yes| IMPLEMENT["Native: bmad-build implements approved story/plan"]
    IMPLEMENT --> VERIFY["Custom: QA runs agreed tests"]
    IMPLEMENT --> CODE_REVIEW["Native: bmad-review / bmad-code-review, used as separate reviewer"]
    VERIFY --> EVIDENCE{"Implementation gate: tests, review, limitations and risks recorded?"}
    CODE_REVIEW --> EVIDENCE
    EVIDENCE -->|No / finding| FIX["Developer addresses finding"]
    FIX -->|Regression test needed| VERIFY
    FIX -->|Review needed| CODE_REVIEW
    EVIDENCE -->|Yes| APPROVAL{"Human records final approval"}
    APPROVAL -->|Rejected / changes requested| FIX
    APPROVAL -->|Approved| CLOSE["Close and preserve trace links"]

    classDef completed fill:#dcfce7,stroke:#166534,color:#14532d;
    classDef active fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef pending fill:#f1f5f9,stroke:#64748b,color:#334155;
    classDef blocked fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef rejected fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class START,IN,REQ,RG,ARCH,CHECK,AG,IMPLEMENT,VERIFY,CODE_REVIEW,EVIDENCE,APPROVAL,FIX,CLOSE pending;
    class RQ blocked;
    class CLOSE completed;
```

## Native BMAD gates and loops

- **Planning checkpoint:** the resolved local `bmad-build` asks the human to resolve open questions and approve the plan before implementation.
- **Implementation review:** the rendered build workflow stages a diff, runs configured verification, launches the selected review lens, classifies findings, patches or defers, and repeats review when patched.
- **Ticket dependencies:** the native ticket resolver treats `done` or `in-review` prerequisites as met; dropped prerequisites still block. Ticket and plan status are distinct, and unknown plan statuses can block a ticket. See [tickets.py help](../../bmad/_bmad/method/scripts/tickets.py) and [Build review step](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-04-review.md).
- **Risk-based testing:** TEA provides test design, automation, test review, traceability and NFR workflows. The exact test gate depends on the selected workflow and current config.

## Bean Group policy gates

The local [delivery policy](../../bmad/core/delivery.md) requires:

1. **Requirement Gate:** approved scope and acceptance criteria; QA findings and resolutions recorded; unresolved product choices escalated to a human.
2. **Architecture Gate:** SA1 uses BA and QA artifacts; SA2 independently checks the proposal; blocking findings resolved; architecture, rollback and requirement coverage recorded.
3. **Implementation Gate:** agreed tests and separate review evidence recorded with limitations and outstanding risks.
4. **Human Approval:** a human records final approval before closure.

Stable IDs link requirements to QA cases, architecture decisions, implementation tasks and evidence. Changing approved inputs reopens affected gates.

## Visual state vocabulary

All diagrams use green for **completed**, blue for **active**, gray for **pending/unknown**, amber for **blocked**, and red for **rejected**. A red rejection is a decision state, not the same as a review finding that has not yet been triaged.

## Sources

- [Local delivery gates](../../bmad/core/delivery.md)
- [Rendered build workflow](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md), [planning checkpoint](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-02-plan.md), [implementation verification](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-03-implement.md), [review and triage](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-04-review.md), [completion](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-05-present.md)
- [Ticket tree rules](../../bmad/_bmad/method/scripts/tickets.py)
- [TEA skill](../../.agents/skills/bmad-tea/SKILL.md)

