# Artifact flow and traceability

The workspace has a configured BMAD output root at `ai-sdlc/output`. Product-specific durable evidence also lives beside each application. The local delivery policy asks teams to link these artifacts rather than copy requirements into disconnected documents.

```mermaid
flowchart LR
    INTENT["Human intent, research, existing project evidence"] --> DISCOVERY["Brief / analysis / decision record"]
    DISCOVERY --> REQUIREMENTS["Requirements and acceptance criteria<br/>stable REQ / INV / OKR IDs"]
    REQUIREMENTS --> QA["QA risk review and test cases"]
    REQUIREMENTS --> DESIGN["UX artifacts when needed"]
    REQUIREMENTS --> ARCH["Architecture / ADR / rollback"]
    QA --> GATE["Requirement gate evidence"]
    DESIGN --> GATE
    ARCH --> GATE
    GATE --> TICKETS["Program / initiative / epic / story tickets"]
    TICKETS --> PLAN["Build plan and task list"]
    PLAN --> CODE["Implementation changes"]
    CODE --> TESTS["Test results and verification evidence"]
    CODE --> REVIEW["Review findings and disposition"]
    TESTS --> RESULT["Implementation gate record"]
    REVIEW --> RESULT
    RESULT --> HUMAN["Human approval and closure"]
    HUMAN --> INDEX["Feature evidence index<br/>IDs, links, revisions, decisions"]
    INDEX -. trace links .-> REQUIREMENTS
    INDEX -. trace links .-> QA
    INDEX -. trace links .-> ARCH
    INDEX -. trace links .-> TICKETS
    INDEX -. trace links .-> PLAN
    INDEX -. trace links .-> TESTS
    INDEX -. trace links .-> REVIEW

    classDef completed fill:#dcfce7,stroke:#166534,color:#14532d;
    classDef active fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef pending fill:#f1f5f9,stroke:#64748b,color:#334155;
    classDef blocked fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef rejected fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class INTENT,DISCOVERY,REQUIREMENTS,QA,DESIGN,ARCH,GATE,TICKETS,PLAN,CODE,TESTS,REVIEW,RESULT,HUMAN,INDEX pending;
```

## Inputs and outputs

| Stage | Typical inputs | Outputs / evidence |
|---|---|---|
| Discovery | User intent, existing code and history | Brief, research, business case or decision artifact |
| Product definition | Discovery and measurable outcomes | Requirements, acceptance criteria, non-goals and trace IDs |
| Quality design | Requirements and risk | Negative paths, testability findings, test cases or strategy |
| Architecture / UX | Approved requirements and live project conventions | UX contracts, architecture, API/data decisions and rollback |
| Ticketing | Product and technical contracts | Program/initiative/epic/story hierarchy with dependencies |
| Build | Story, context files and plan | Code, focused tests and verification report |
| Review and approval | Unified diff, plan, test outputs and risks | Findings, triage, resolutions and human decision |

## Traceability invariants

- Keep a feature evidence index linking stable requirement IDs, acceptance criteria, tests, architecture decisions, implementation tasks, revisions and gate decisions.
- Trace evidence and review findings back to the original IDs.
- Reopen affected gates when approved inputs change.
- In the ticket store, a ticket is an input to a build plan; a plan status is not evidence that the final human approval was obtained.

## Where existing artifacts live

- Default configured root: [`ai-sdlc/output`](../../ai-sdlc/output) (resolved from [_bmad/config.toml](../../_bmad/config.toml)); no initiative or ticket tree was available at snapshot time.
- Vision feature evidence: [`ai-sdlc/projects/vision/docs/features`](../../ai-sdlc/projects/vision/docs/features).
- Game Top-up guidance and historical feature evidence: [`ai-sdlc/projects/game-topup`](../../ai-sdlc/projects/game-topup).
- The workspace says historical records under `docs/history` are evidence and `_migration-hold` is outside the active workflow: [AGENTS.md](../../AGENTS.md).

The table above describes the intended evidence path, not proof that each artifact exists for every project.

## Sources

- [BMAD configuration](../../_bmad/config.toml)
- [Delivery and traceability rules](../../ai-sdlc/core/delivery.md)
- [Workspace scope rules](../../AGENTS.md)
- [Native ticket-tree rules](../../_bmad/method/scripts/tickets.py)
- [Rendered build plan and artifact workflow](../../_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md)

