# BMAD workflow map

This index describes the BMAD installation and the Bean Group workflow evidence found on **2026-12-05**. These documents are read-only visualizations; they do not define or change BMAD behavior.

## Documents

- [End-to-end workflow](workflow-overview.md)
- [Agent interactions](agent-interactions.md)
- [Agent and skill map](agent-skill-map.md)
- [Quality gates](quality-gates.md)
- [Artifact flow and traceability](artifact-flow.md)
- [Project execution status](project-status.md)

## Installation snapshot

The setup check reported BMAD **current**, with no installation problems, missing skills, duplicate skills, pending questions, or module updates:

| Module | Installed version | Skills |
|---|---:|---:|
| Core Tools | 7.2.0 | 11 |
| BMad Method | 7.2.0 | 13 |
| Test Architect (TEA) | 4.10.3 | 9 |
| Toolsmith | 7.2.0 | 2 |

The live roster reports nine registered agents and one group, **The Product Team**. The four module records list 35 BMAD skills. The separate workspace skill [bean-group-delivery](../../.agents/skills/bean-group-delivery/SKILL.md) is a local delivery overlay, not an installed BMAD module skill. The official skill roster and modules are listed in [agent-skill-map.md](agent-skill-map.md).

## Evidence and interpretation

- **Native BMAD** means installed module skills, ticket-tree mechanics and their shipped workflow instructions.
- **Bean Group customization** means the local delivery gates, rule overlays, and rendered `bmad-build` snapshot. These are not universal BMAD requirements.
- A sequence in these diagrams describes a supported route or local policy, not proof that the agents ran in that order.
- Project status is based on files present in the workspace. Missing or stale evidence is marked unknown or needs-evidence; no execution is inferred.

### State colors

Flowcharts use the same palette throughout:

| State | Color |
|---|---|
| Completed | Green `#dcfce7` |
| Active | Blue `#dbeafe` |
| Pending / unknown | Gray `#f1f5f9` |
| Blocked | Amber `#ffedd5` |
| Rejected | Red `#fee2e2` |

## Source index

- [Installation and versions](../../bmad/_bmad/config.toml), module records under [`.agents/skills/`](../../.agents/skills/), and the [setup status command](../../.agents/skills/bmad/scripts/setup.py).
- [Registered roster](../../.agents/skills/bmod-method/roster.toml), [TEA roster](../../.agents/skills/bmod-tea/roster.toml), and [roster resolver](../../bmad/_bmad/scripts/roster.py).
- [Local delivery gates](../../bmad/core/delivery.md), [workspace instructions](../../AGENTS.md), and [custom rules](../../bmad/_bmad/custom/rules.toml).
- [Rendered build workflow](../../bmad/_bmad/render/bmad-build/0215e37d9799/5888ca81054731ae88da/workflow.md) and its linked step files.
- The [project-status evidence list](project-status.md) identifies project artifact sources.

