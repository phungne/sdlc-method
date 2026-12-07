# BMAD Workflow Visualization

Analyze the existing BMAD installation and generate Markdown-based workflow visualization using Mermaid diagrams.

## Discovery

Inspect:

- Installed BMAD version and modules.
- Registered agents and skills.
- Existing workflow definitions.
- Agent responsibilities and dependencies.
- Input/output artifacts.
- Quality gates and review loops.
- Current project and task statuses.
- Existing BMAD customizations.

## Generate Documentation

Create the following documents under knowledge/bmad/:

1. README.md — Navigation index.
2. workflow-overview.md — End-to-end workflow flowchart.
3. agent-interactions.md — Agent sequence diagrams.
4. agent-skill-map.md — Agent and skill relationships.
5. quality-gates.md — Verification and approval workflow.
6. artifact-flow.md — Input/output and traceability flow.
7. project-status.md — Current project execution status.

## Visualization Requirements

- Use Mermaid fenced code blocks.
- Support VS Code Markdown Preview.
- Use consistent colors for completed, active, pending, blocked and rejected states.
- Display actual agent and skill names.
- Show workflow branches, review loops and human approval gates.
- Clearly distinguish native BMAD behavior from custom workflows.
- Include source file references.
- Mark unknown or unverified states explicitly.
- Do not invent execution data.

## Protection Rules

- NEVER overwrite BMAD.
- Treat BMAD-managed files as read-only.
- Do not modify existing agents, skills, prompts or workflows.
- Do not modify application source code.
- Do not create new agents or skills.
- Do not install additional dependencies unnecessarily.
- Generate documentation only under knowledge/bmad/.
- Preserve existing documents and customizations.

Validate Mermaid syntax and report all generated files.

Execute the task directly.
