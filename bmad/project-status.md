# Project and task status

**Snapshot date:** 2026-12-05. Status below is source-reported evidence, not a fresh application test or live board query. The installation check is fresh; project artifacts may have their own older dates.

## BMAD execution state

| Item | Observed state | Evidence / qualification |
|---|---|---|
| BMAD installation | **Current** | Setup status: `current: true`; shared scripts and custom gitignore current; no problems or missing skills |
| Installed modules | **Current** | Core Tools 7.2.0, BMad Method 7.2.0, TEA 4.10.3, Toolsmith 7.2.0; all update states current |
| Active initiative | **None configured** | `core.active_initiative` did not resolve; only `core.output_folder` resolved |
| Ticket tree | **Unavailable / not verifiable** | `tickets.py status` returned `no active initiative`; no ticket status should be inferred |
| Output folder contents | **No BMAD output artifacts found** | No files were listed under `ai-sdlc/output` during discovery |
| Agent roster | **Registered** | Nine agents, one Product Team group; no roster problems |

## Project evidence

| Project / feature | Evidence-backed status | What is not established |
|---|---|---|
| Vision — project refinement | **Needs evidence / not fully accepted** | BA evidence accepts HTTP/SQLite behavior only; direct browser UAT is explicitly not recorded; data/independent evidence remains open in feature records |
| Vision — prediction | **Build and recorded checks reported passing; acceptance incomplete** | The verification record says user acceptance and evidence for any statistical advantage remain `needs-evidence`; results do not prove an advantage |
| Vision — historical backtest v2 | **Result recorded; claim rejected/not supported** | The 2026-12-03 report says the 80% claim is not supported for either game; publisher reconciliation remains open per ADR context |
| Game Top-up | **Project exists; current execution status unknown** | README documents product behavior and commands, but no current BMAD ticket or task-state evidence was found |
| Top War workspace | **Current execution status unknown** | Workspace guidance and app materials exist, but no active BMAD initiative/task status was found |

### Status map

```mermaid
flowchart TD
    INSTALL["BMAD installation: current"] --> ROSTER["9 registered agents<br/>1 Product Team group"]
    INIT["Active initiative: none configured"] --> TREE["Ticket status: unavailable"]
    TREE --> OUTPUT["No BMAD output artifacts discovered"]
    VISION1["Vision project refinement"] --> V1["BA HTTP/SQLite evidence recorded"]
    V1 --> V2["Direct browser UAT: needs-evidence"]
    VISION2["Vision prediction"] --> V3["Recorded build/verification passed"]
    V3 --> V4["User acceptance and advantage claim: needs-evidence"]
    BACKTEST["Vision backtest v2"] --> V5["80% claim not supported"]
    TOPUP["Game Top-up"] --> UNKNOWN1["Execution state unknown"]
    TOPWAR["Top War"] --> UNKNOWN2["Execution state unknown"]

    classDef completed fill:#dcfce7,stroke:#166534,color:#14532d;
    classDef active fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a;
    classDef pending fill:#f1f5f9,stroke:#64748b,color:#334155;
    classDef blocked fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef rejected fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class INSTALL,ROSTER,V1,V3 completed;
    class INIT,TREE,OUTPUT,V2,V4,UNKNOWN1,UNKNOWN2 pending;
    class V5 rejected;
```

## Customizations found

- [`_bmad/config.toml`](../../_bmad/config.toml) sets project name, output folder, TEA execution defaults and method topology.
- [`_bmad/custom/rules.toml`](../../_bmad/custom/rules.toml) adds shared engineering-knowledge guidance for development, architecture and TEA roles.
- [`_bmad/custom/bmad-state.user.toml`](../../_bmad/custom/bmad-state.user.toml) records that the first-run offer was made.
- The local [rendered `bmad-build` snapshot](../../_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/manifest.json) captures resolved customization including automatic routing, a pinned Quick review lens, and custom implementation handoff instructions. The rendered workflow and its steps are linked from [workflow-overview.md](workflow-overview.md).
- No changes were made to BMAD-managed files or these customizations.

## Evidence sources

- BMAD status was read using the installed [setup status command](../../.agents/skills/bmad/scripts/setup.py), [module catalog](../../.agents/skills/bmad/scripts/modules.py), and [roster resolver](../../_bmad/scripts/roster.py).
- Active initiative and output path were checked through [resolve_config.py](../../_bmad/scripts/resolve_config.py); ticket status was queried using [tickets.py](../../_bmad/method/scripts/tickets.py).
- Vision: [refinement requirements](../../ai-sdlc/projects/vision/docs/features/project-refinement/requirements.md), [BA verification](../../ai-sdlc/projects/vision/docs/features/project-refinement/ba-verification.md), [review](../../ai-sdlc/projects/vision/docs/features/project-refinement/review.md), [verification](../../ai-sdlc/projects/vision/docs/features/project-refinement/verification.md), [prediction requirements](../../ai-sdlc/projects/vision/docs/features/prediction/requirements.md), [prediction verification](../../ai-sdlc/projects/vision/docs/features/prediction/verification.md), and [backtest result](../../ai-sdlc/projects/vision/docs/features/historical-backtest-v2/result.md).
- Game Top-up: [project README](../../ai-sdlc/projects/game-topup/README.md).
- Workspace scope: [AGENTS.md](../../AGENTS.md) and [workspace README](../../README.md).

**Unknown means no authoritative status evidence was found; it does not mean pending, blocked, or failed.**

