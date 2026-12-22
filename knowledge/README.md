# Shared engineering knowledge

These guides apply to Bean Group projects that use the relevant technology. When planning, implementing, or verifying work, read the relevant sections and cross-check them against the project's ADRs, configuration, lockfiles, and verification commands. Use the actual configuration to determine versions and tools. Game Topup has its own [project knowledge](../projects/game-topup/docs/knowledge/).

Each technology guide includes `bestpractices.md`, `convention.md`, and `formatting.md`. React and TypeScript also include `techstack.md`. Keep shared formatting rules in the corresponding `formatting.md` and load only the files relevant to the technology in use.

Add or revise reusable engineering rules in the existing shared guide that owns the topic. Keep app-specific guidance in the project's `docs/knowledge/` and BMad plans in the configured output folder.

- [Implementation knowledge gate and engineering decisions](implementation-knowledge-gate.md)
- [Verification evidence and waivers](verification-evidence.md)
- [Engineering governance setup and Game Topup pilot](engineering-governance.md)

## Technologies

- [Node.js](nodejs/): [best practices](nodejs/bestpractices.md), [conventions](nodejs/convention.md), [application patterns](nodejs/application-patterns.md), [formatting](nodejs/formatting.md)
- [React and TypeScript](react-typescript/README.md): [tech stack](react-typescript/techstack.md), [best practices](react-typescript/bestpractices.md), [conventions](react-typescript/convention.md), [formatting](react-typescript/formatting.md)
- [React and TypeScript frontend conventions gate](react-typescript/frontend-conventions-gate.md)
- [React and TypeScript frontend migration gate](react-typescript/frontend-migration-gate.md)
- [Rust](rust/): [best practices](rust/bestpractices.md), [conventions](rust/convention.md), [formatting](rust/formatting.md)
- [SQLite](sqlite/): [best practices](sqlite/bestpractices.md), [conventions](sqlite/convention.md), [formatting](sqlite/formatting.md)

## Architecture and deployment

- [Clean Architecture for the backend](clean-architecture/forBackEnd.md)
- [Clean Architecture for Node.js backends](nodejs/backend-clean-architecture.md)
- [Backend security review](clean-architecture/backend-security-review.md)
- [Clean Architecture for the frontend](clean-architecture/forFrontEnd.md)
- [Deployment and CI/CD](cicd/deployment.md)
- [Deploying Node.js and Vite to Vercel](cicd/vercel-deployment.md)
