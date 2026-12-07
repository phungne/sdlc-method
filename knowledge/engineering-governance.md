# Engineering governance setup and Game Topup pilot

## Audit and decisions

The Bean Group workspace is a local parent directory. Game Topup is an independent Git repository at `ai-sdlc/projects/game-topup`. Vision and Top War are sibling scopes and are outside this pilot. The workspace has root Codex and Copilot instruction adapters. Game Topup has neither adapter tracked in its own repository. Standalone and hosted sessions therefore need an explicit delivery path for the workspace policy.

Game Topup uses Node.js ESM, a React and TypeScript frontend with Vite, pnpm and Turbo, and libSQL. Backend code separates domain, application, and adapters. Reuse candidates include price validation and estimation in [the price domain module](../projects/game-topup/backend/domain/prices.mjs). Use the [project knowledge](../projects/game-topup/docs/knowledge/) for frontend conventions and architecture. Use the shared index to select only the relevant technology guides.

Installed BMad module manifests report Method, Core Tools, and Toolsmith 7.2.0 and TEA 4.10.3. Winston checks architecture and ownership. Amelia and BMad Build apply the implementation gate and carry evidence into handoff. BMad Review covers independent quality findings. Murat and TEA cover risk, acceptance, and test evidence. BMad Project Context, Toolsmith, and Eval support instruction maintenance, skill changes, and effectiveness checks. Use the [delivery policy](../core/delivery.md) for gate ownership.

The existing invocation paths already cover discovery, code review, and maintenance. The missing piece was a shared pre-edit decision checklist inside the [implementation gate](implementation-knowledge-gate.md). A separate skill would add activation and maintenance overhead and could be skipped by routine coding tasks. The workspace adapters are 1,081 bytes for Codex and 388 bytes for Copilot. Keep both as pointers and load the checklist and detailed guides on demand.

The [Agent Skills specification](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx) supports progressive disclosure. The public [OpenAI skill catalog](https://github.com/openai/skills) and [Anthropic skill catalog](https://github.com/anthropics/skills) are candidate sources for future gaps. The installed BMad workflows and the canonical gate cover this pilot without an external skill. Before importing one, verify functional coverage, host support, recent maintenance, per-skill license, script and dependency permissions, context cost, and whether the workflow can reference local policy.

## Setup and discovery

Open Bean Group as the workspace and select Game Topup for edits. Codex received the workspace `AGENTS.md` in this session. For Copilot, confirm that the active surface includes the workspace instruction file using its references or diagnostics. When starting from the standalone Game Topup repository locally, explicitly supply the canonical gate and project knowledge paths from a mounted Bean Group checkout. For hosted GitHub use, first choose a versioned way to make the canonical policy available inside the checkout. A relative link to a parent workspace cannot supply files absent from that checkout. [Codex instruction discovery](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) · [Copilot custom instructions](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)

```mermaid
flowchart TD
  A[Workspace agent instructions] --> G[Implementation knowledge gate]
  B[BMad Build workspace customization] --> G
  G --> K[Relevant shared and Game Topup guides]
  K --> D[Discover reuse and evaluate design]
  D --> I[Implement and self-review]
  I --> Q[Run applicable checks and independent review]
  Q -->|Required check fails| I
  Q -->|Evidence recorded| H[Handoff and approval]
```

## Quality gates

From Game Topup run applicable existing scripts with pnpm. Use `pnpm format:check`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` for a full code-change check. The frontend ESLint config already enforces selected import boundaries and restricts lint suppressions. Node tests and Vitest cover the backend and frontend respectively. The tracked capture-prices workflow is operational automation. Confirm a required pull request check exists before relying on branch protection.

Treat required command failures as blocking. Review duplication, magic values, complexity, and wider dependency cycles as advisory findings unless they violate a documented requirement or existing rule. Record exceptions with scope, rationale, and owner. A future CI change should baseline existing results, then enforce applicable findings for new changes. Evaluate secret scanning and dependency alerts using repository-native controls before adding hooks or packages. Markdown guides agent decisions. Executed checks and independent review provide enforcement evidence.

## Validation

| Scenario | Method and result |
|---|---|
| A. Business statuses and a fee | Desk check. Use a domain-owned representation for a closed set and choose named policy or validated configuration for a fee according to its owner and lifecycle. |
| B. Duplicate functions | Static inspection located `validatePrices` and `estimatePackages` in the backend domain. An agent behavior run remains pending. |
| C. Premature abstraction | Desk check. Keep a clear one-use literal and operation local. |
| D. Dependency direction | Static inspection found project layers and frontend import restrictions. Review an incoming adapter dependency in domain code against the relevant project boundary. |
| E. Project isolation | Static path inspection found separate project scopes. Cross-client behavior remains pending. |
| F. BMad compatibility | Executed local customization resolution for the BMad Build workflow. Full build, review, and QA execution remains pending for an application change. |
| G. Failed quality check | Executed Node syntax checks on isolated in-memory fixtures. Valid input exited 0 and malformed input exited 1 with a syntax error. This covers failure signaling for the Node check. |

## Maintenance and change log

When a mistake recurs, capture the examples and classify the cause as knowledge, instruction scope, skill discovery, workflow, or missing automation. Baseline a representative case, update the smallest canonical source, and rerun the case in a fresh agent context. Record the result, remaining limits, and decision in this log. Obtain explicit approval before weakening a mandatory rule.

- 2026-12-06. Added engineering decision criteria to the existing implementation gate, linked the gate from the knowledge index, and simplified the BMad Build customization to point to the canonical source. Recorded the Game Topup pilot setup, inspection, and validation.
