# End-to-end workflow

This diagram joins two layers that must not be conflated: the **native BMAD capabilities** available in this installation, and the **Bean Group delivery gates** that add explicit reviews and approvals. The sequence is illustrative; teams can use only the stages relevant to their work.

```mermaid
flowchart TD
    I["Human intent / problem"] --> D{"Discovery needed?"}
    D -->|Yes| A["Mary — bmad-agent-analyst"]
    D -->|No| P["John — bmad-agent-pm"]
    A --> P
    P --> R["Requirements / PRD / decision artifact"]
    R -->|Ticket tree needed| PO["Sofia — bmad-agent-po"]
    R -->|UX needed| UX["Sally — bmad-agent-ux-designer"]
    R -->|Architecture needed| AR["Winston — bmad-agent-architect"]
    PO --> STORY["Epic / story with acceptance and trace IDs"]
    UX --> DESIGN["UX artifacts"]
    AR --> DESIGN
    STORY --> PLAN["Amelia — bmad-build: clarify and plan"]
    DESIGN --> PLAN
    PLAN --> Q{"Plan questions resolved and human approves?"}
    Q -->|No / revise| PLAN
    Q -->|Yes| BUILD["Implement from approved plan"]
    BUILD --> TEST["Murat / TEA: agreed tests and quality evidence"]
    BUILD --> REVIEW["bmad-review or bmad-code-review"]
    TEST --> GATE{"Implementation evidence acceptable?"}
    REVIEW --> GATE
    GATE -->|Findings| FIX["Address findings and repeat affected checks"]
    FIX --> TEST
    FIX --> REVIEW
    GATE -->|Yes| HUMAN{"Bean Group human approval"}
    HUMAN -->|Changes requested| FIX
    HUMAN -->|Approved| CLOSE["Record result, links, revisions and gate decision"]
    CLOSE --> DONE["Complete"]

    classDef completed fill:#dcfce7,stroke:#166534,color:#14532d;
    classDef active fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef pending fill:#f1f5f9,stroke:#64748b,color:#334155;
    classDef blocked fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef rejected fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class I,D,A,P,R,PO,UX,AR,STORY,PLAN,BUILD,TEST,REVIEW,Q,GATE,HUMAN,FIX,CLOSE pending;
    class DONE completed;
```

## What is native versus customized

**Native BMAD:** the installed Method, Core Tools, TEA and Toolsmith skills; optional analysis, product, UX and architecture work; ticket hierarchy; and the `bmad-build` workflow for planning, implementation, review and presentation. Native skill descriptions route work to the matching skill; they do not make every role above mandatory for every change.

**Bean Group customization:** [delivery.md](../../bmad/core/delivery.md) requires BA/QA requirement review, SA1/SA2 architecture review, developer + QA + separate code reviewer, and a final human approval before closure. It also requires evidence and trace links. The local rendered [build workflow](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md) adds its own plan approval checkpoint and step-file process.

The human gates in this diagram represent the **local delivery policy** and explicit checkpoints in the **rendered build workflow**. They should not be read as a universal requirement of every native BMAD skill.

## Branch behavior

- Discovery, UX and architecture are optional branches selected by the work.
- Planning with unresolved questions returns to the human; the rendered build workflow does not silently decide them.
- Review/test findings return to implementation and the affected checks repeat.
- Rejection or non-approval does not close the work.

## Sources

- [BMad Method roster](../../.agents/skills/bmod-method/roster.toml)
- [TEA roster](../../.agents/skills/bmod-tea/roster.toml)
- [Amelia / build entry point](../../.agents/skills/bmad-agent-dev/SKILL.md)
- [Bean Group delivery gates](../../bmad/core/delivery.md)
- [Rendered build workflow](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md), [plan step](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-02-plan.md), [review step](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-04-review.md), and [presentation step](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/step-05-present.md)

