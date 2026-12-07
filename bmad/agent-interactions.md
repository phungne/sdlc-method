# Agent interactions

The diagrams show supported collaboration patterns, not recorded executions. Native BMAD skills can be invoked independently; the local delivery policy supplies the explicit cross-role gates.

## Native capability route

```mermaid
sequenceDiagram
    actor Human
    participant Mary as Mary — bmad-agent-analyst
    participant John as John — bmad-agent-pm
    participant Sofia as Sofia — bmad-agent-po
    participant Sally as Sally — bmad-agent-ux-designer
    participant Winston as Winston — bmad-agent-architect
    participant Amelia as Amelia — bmad-build / bmad-agent-dev
    participant Murat as Murat — bmad-tea
    participant Review as bmad-review / bmad-code-review

    Human->>Mary: Optional discovery, research or business case
    Mary-->>John: Evidence and analysis when product framing follows
    Human->>John: Define outcome, scope and success measure
    John-->>Human: Product requirements / decision artifact
    opt Ticket tree or board work
        Human->>Sofia: Refine scope into epics and stories
        Sofia-->>Human: Ordered tickets, criteria and readiness
    end
    opt UX contract is useful
        Human->>Sally: Map journeys, states and design direction
        Sally-->>Human: UX/design artifacts
    end
    opt Architecture decisions are needed
        Human->>Winston: Design against requirements and live code
        Winston-->>Human: Architecture decision / contract
    end
    Human->>Amelia: Build a story, feature or bug
    Amelia->>Amelia: Clarify, plan, implement, verify and review
    opt Risk-based test strategy or test work
        Amelia->>Murat: Test design, automation or evidence
        Murat-->>Amelia: Test findings and verification guidance
    end
    Amelia->>Review: Independent review when selected
    Review-->>Amelia: Findings
    alt Findings require a change
        Amelia->>Amelia: Fix and repeat affected verification
    else No blocking findings
        Amelia-->>Human: Summary, verification and remaining risks
    end
```

## Bean Group required delivery sequence

This second sequence is **custom workflow** from [ai-sdlc/core/delivery.md](../../ai-sdlc/core/delivery.md), not a claim that the native skills enforce these handoffs automatically.

```mermaid
sequenceDiagram
    actor Human
    participant BA as Analyst / PM / PO
    participant QA as TEA
    participant SA1 as Winston — SA1
    participant SA2 as Fresh-context architecture reviewer
    participant Dev as Amelia / developer
    participant Reviewer as Separate code reviewer

    Human->>BA: Product need and evidence
    BA->>QA: Draft requirements and acceptance criteria
    QA-->>BA: Risk, negative-path and testability findings
    BA->>BA: Resolve QA findings
    BA-->>Human: Requirement gate evidence
    Human->>Human: Record scope and approval, escalate open product choices
    Human->>SA1: Approved BA + QA artifacts
    SA1->>SA2: Proposed architecture for independent check
    SA2-->>SA1: Findings against both input artifacts
    SA1->>SA1: Resolve blocking findings
    SA1-->>Human: Architecture, rollback and requirement coverage
    Human->>Dev: Approved implementation contract
    Dev->>QA: Implemented change and test evidence
    QA-->>Dev: Test results and blockers
    Dev->>Reviewer: Change for independent review
    Reviewer-->>Dev: Review findings
    alt Affected check is blocked
        Dev->>Dev: Fix and rerun affected tests and review
    else Evidence complete
        Dev-->>Human: Limitations, evidence and outstanding risks
        Human->>Human: Record final approval before closure
    end
```

## Interpretation notes

- Mary, John, Sofia, Sally, Winston, Amelia, Murat and Smithy are the registered roster members. Smithy (`bmad-toolsmith`) builds/maintains BMad tools and is not part of routine application delivery.
- A native review skill can be used without the Bean Group's two-stage architecture review. The separate-reviewer and final-human-approval requirements come from the local delivery gates.
- A role shown as optional is not an implicit owner or completed action. See [project-status.md](project-status.md) for what evidence exists now.

## Sources

- [Registered Method roster](../../.agents/skills/bmod-method/roster.toml)
- [Registered TEA roster](../../.agents/skills/bmod-tea/roster.toml)
- [Registered Toolsmith roster](../../.agents/skills/bmod-toolsmith/roster.toml)
- [Agent skill definitions](../../.agents/skills/)
- [Local delivery gates](../../ai-sdlc/core/delivery.md)
- [Native build workflow](../../.agents/skills/bmad-build/SKILL.md) and [resolved local build workflow](../../_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md)

