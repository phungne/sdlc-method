# Agent and skill map

The installation check found **35 skills** across four current project-scoped modules. The live roster resolver found **nine registered members**, no roster problems, and the group **The Product Team**. A skill is an executable capability; a roster member is an agent identity backed by a skill. They are related but not interchangeable.

Separate from those module skills, the workspace installs [bean-group-delivery](../../.agents/skills/bean-group-delivery/SKILL.md), a local delivery overlay. It is not counted among the 35 BMAD module skills and does not add a roster agent.

## Registered agents

| Agent name | Registered skill | Responsibility |
|---|---|---|
| Mary | `bmad-agent-analyst` | Business analysis, discovery, market/domain research and evidence |
| John | `bmad-agent-pm` | Product scope, outcomes, PRDs and product decision artifacts |
| Sofia | `bmad-agent-po` | Program/initiative/epic decomposition, tickets, ordering and board state |
| Sally | `bmad-agent-ux-designer` | UX strategy, journeys, design systems and UI audits |
| Winston | `bmad-agent-architect` | Architecture, technical trade-offs, ADRs and readiness |
| Amelia | `bmad-agent-dev` | Developer entry point; routes builds through `bmad-build` |
| Murat | `bmad-tea` | Test architecture, risk-based testing and quality advice |
| Smithy | `bmad-toolsmith` | Skill, agent, workflow and module authoring/maintenance |
| The BMad Agent | `bmad` | Installation/module guidance, routing and BMad help; a skill, not a member of the returned roster |

The registered **The Product Team** group includes Mary, John, Sally, Winston and Amelia. Sofia, Murat and Smithy are registered members but not in that group.

## Skills by installed module

```mermaid
flowchart LR
    CORE["Core Tools 7.2.0"] --> C1["bmad"]
    CORE --> C2["bmad-advanced-elicitation"]
    CORE --> C3["bmad-brainstorming"]
    CORE --> C4["bmad-customize"]
    CORE --> C5["bmad-deep-recon"]
    CORE --> C6["bmad-facilitate"]
    CORE --> C7["bmad-forge-idea"]
    CORE --> C8["bmad-ingest"]
    CORE --> C9["bmad-party-mode"]
    CORE --> C10["bmad-review"]
    CORE --> C11["bmad-shard-pro"]

    METHOD["BMad Method 7.2.0"] --> M1["bmad-agent-analyst"]
    METHOD --> M2["bmad-agent-architect"]
    METHOD --> M3["bmad-agent-dev"]
    METHOD --> M4["bmad-agent-pm"]
    METHOD --> M5["bmad-agent-po"]
    METHOD --> M6["bmad-agent-ux-designer"]
    METHOD --> M7["bmad-build"]
    METHOD --> M8["bmad-build-auto"]
    METHOD --> M9["bmad-code-review"]
    METHOD --> M10["bmad-project-context"]
    METHOD --> M11["bmad-qa-generate-e2e-tests"]
    METHOD --> M12["bmad-retrospective"]
    METHOD --> M13["bmad-walkthrough"]

    TEA["Test Architect (TEA) 4.10.3"] --> T1["bmad-tea"]
    TEA --> T2["bmad-tea-teach-me-testing"]
    TEA --> T3["bmad-tea-automate"]
    TEA --> T4["bmad-tea-evaluate"]
    TEA --> T5["bmad-tea-framework"]
    TEA --> T6["bmad-tea-nfr"]
    TEA --> T7["bmad-tea-test-design"]
    TEA --> T8["bmad-tea-test-review"]
    TEA --> T9["bmad-tea-trace"]

    TOOLSMITH["Toolsmith 7.2.0"] --> S1["bmad-toolsmith"]
    TOOLSMITH --> S2["bmad-eval"]

    classDef completed fill:#dcfce7,stroke:#166534,color:#14532d;
    classDef active fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef pending fill:#f1f5f9,stroke:#64748b,color:#334155;
    classDef blocked fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef rejected fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class CORE,METHOD,TEA,TOOLSMITH,C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11,M1,M2,M3,M4,M5,M6,M7,M8,M9,M10,M11,M12,M13,T1,T2,T3,T4,T5,T6,T7,T8,T9,S1,S2 pending;
```

## Responsibility and relationship guide

| Skill family | Skills | Relationship to agents / workflow |
|---|---|---|
| BMad guidance | `bmad`, `bmad-facilitate`, `bmad-customize`, `bmad-party-mode` | BMad Agent helps route; Facilitate creates/updates/validates structured artifacts; Customize handles overrides; Party Mode runs group discussions |
| Analysis and ideation | `bmad-agent-analyst`, `bmad-agent-pm`, `bmad-brainstorming`, `bmad-forge-idea`, `bmad-deep-recon`, `bmad-ingest`, `bmad-advanced-elicitation` | Mary and John are registered agents; other skills support research, ideation and refinement |
| Product/UX/architecture | `bmad-agent-po`, `bmad-agent-ux-designer`, `bmad-agent-architect` | Sofia owns ticket refinement/board; Sally owns UX; Winston owns architecture |
| Build and code review | `bmad-agent-dev`, `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-review`, `bmad-project-context`, `bmad-walkthrough`, `bmad-retrospective` | Amelia is the developer identity; Build implements; review skills inspect; context, walkthrough and retrospective support adjacent work |
| Quality engineering | `bmad-tea`, `bmad-tea-teach-me-testing`, `bmad-tea-automate`, `bmad-tea-evaluate`, `bmad-tea-framework`, `bmad-tea-nfr`, `bmad-tea-test-design`, `bmad-tea-test-review`, `bmad-tea-trace`, `bmad-qa-generate-e2e-tests` | Murat is the registered TEA; workflows cover test design, automation, quality evidence and traceability |
| Toolsmith and content tools | `bmad-toolsmith`, `bmad-eval`, `bmad-shard-pro` | Smithy owns authoring/maintenance; eval measures skill behavior; shard-pro structures long documents |

The broad family table is descriptive, not a mandatory agent chain. Skills can be invoked independently. Module membership is verified from the installed module records and the setup status output.

## Sources

- [Current module records](../../.agents/skills/bmod-core-tools/bmod.toml), [Method](../../.agents/skills/bmod-method/bmod.toml), [TEA](../../.agents/skills/bmod-tea/bmod.toml), [Toolsmith](../../.agents/skills/bmod-toolsmith/bmod.toml)
- [Method agent group and members](../../.agents/skills/bmod-method/roster.toml), [TEA members](../../.agents/skills/bmod-tea/roster.toml), [Toolsmith member](../../.agents/skills/bmod-toolsmith/roster.toml)
- [Roster discovery implementation](../../bmad/_bmad/scripts/roster.py)

