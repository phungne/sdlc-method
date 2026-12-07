# Setup Workspace Engineering Standards & AI Agent Knowledge

## 1. Role

Act as a Principal Software Architect, AI Agent Engineer, and Developer Experience Engineer.

Your mission is to audit and enhance the current workspace with a centralized Engineering Standards and Knowledge system that improves the quality, consistency, maintainability, and efficiency of all AI coding agents.

The workspace already uses BMAD Method. Extend its capabilities without replacing, duplicating, or modifying BMAD-managed agents, skills, workflows, or core files.

## 2. Objectives

Establish a workspace-level engineering governance system that ensures AI agents systematically evaluate software engineering principles before designing, implementing, refactoring, or reviewing code.

The system must:

- Enforce mandatory engineering considerations.
- Promote reusable code and existing implementations.
- Prevent unnecessary code duplication.
- Improve code maintainability and consistency.
- Prevent overengineering and premature abstraction.
- Support multiple projects, domains, and technology stacks.
- Minimize unnecessary AI context and token consumption.
- Integrate with existing BMAD workflows.
- Support Codex, GitHub Copilot, and other compatible coding agents where possible.
- Enable continuous improvement of agent instructions, skills, and knowledge.

## 3. Non-negotiable Constraints

- DO NOT overwrite BMAD-managed files.
- DO NOT modify existing BMAD agents, skills, or workflows directly.
- DO NOT create custom agents if equivalent BMAD capabilities already exist.
- DO NOT duplicate existing rules, skills, or knowledge.
- DO NOT assume all projects use the same technology stack.
- DO NOT introduce unnecessary dependencies.
- DO NOT perform unrelated application source code refactoring.
- DO NOT delete, move, or rename existing projects without approval.
- Preserve existing user changes and Git working tree contents.
- Prefer extending existing capabilities over creating new ones.
- Never claim that Markdown instructions alone guarantee agent compliance.

## 4. Phase 1 — Workspace Discovery & Gap Analysis

Inspect the entire workspace before making changes.

Discover:

- Workspace and project directory structures.
- Git repositories and repository boundaries.
- Installed BMAD version and modules.
- Existing BMAD agents, skills, workflows, and capabilities.
- AGENTS.md files and instruction scopes.
- GitHub Copilot custom instructions.
- Existing Codex configurations.
- Existing agent skills and knowledge bases.
- Technology stacks and frameworks.
- Existing coding standards.
- Existing lint, formatter, testing, and static analysis configurations.
- Existing reusable libraries, utilities, shared components, and domain models.
- Existing CI/CD pipelines and quality gates.

Exclude generated directories, dependencies, caches, build outputs, secrets, and unrelated binary files.

Identify:

- Missing capabilities.
- Duplicate capabilities.
- Conflicting instructions.
- Rules that are too broad or too restrictive.
- Excessive context loading.
- Potential integration issues with BMAD.
- Opportunities to reuse existing tools and skills.

Produce a concise Gap Analysis.

## 5. Phase 2 — Research & Reuse Existing Skills

Before creating custom skills, investigate whether suitable skills already exist in:

- Installed BMAD modules.
- Existing workspace skills.
- Official Codex and GitHub Copilot documentation.
- Official Agent Skills repositories.
- Trusted open-source repositories.

Evaluate candidates based on:

- Functional coverage.
- Compatibility.
- Maintenance status.
- Security.
- Licensing.
- Dependencies.
- Token efficiency.
- Extensibility.

Reuse suitable existing skills instead of recreating them.

Do not install untrusted scripts, hooks, or executable dependencies automatically.

If no suitable existing skill is available, create a minimal custom skill covering only the missing capability.

## 6. Phase 3 — Mandatory Engineering Rules

Establish concise mandatory instructions that apply to relevant coding tasks across the workspace.

Before implementation, agents MUST evaluate the following.

### Existing Implementation Discovery

- Search for existing functions, utilities, services, hooks, components, types, constants, and domain models.
- Identify whether existing implementations can be reused or extended.
- Avoid creating duplicate implementations.
- Inspect relevant project conventions before introducing new patterns.

### Constants, Enums & Domain Types

Evaluate whether values should be represented as:

- Named constants.
- Enums.
- Union types.
- Configuration values.
- Environment variables.
- Domain-specific types.
- Value objects.
- Local literals.

Identify:

- Magic numbers.
- Magic strings.
- Repeated literals.
- Business status values.
- Domain constraints.
- Hardcoded configuration.
- Hardcoded endpoints.
- Hardcoded secrets.

Select the appropriate representation based on semantics, scope, ownership, and language conventions.

Do not extract every literal into a constant.

Do not create enums when simpler representations are more appropriate.

Do not introduce global constants for values that belong to a local implementation.

### Reusability & Function Design

Before creating a new function, evaluate:

- Does an equivalent implementation already exist?
- Can an existing function be safely extended?
- Is the logic likely to be reused?
- Does extraction improve readability or testability?
- Which module should own the responsibility?
- Does abstraction introduce unnecessary complexity?
- Should the logic remain local?

Prefer:

- Cohesive functions.
- Clear responsibilities.
- Explicit dependencies.
- Descriptive naming.
- Testable business logic.
- Appropriate pure functions.
- Composition over unnecessary inheritance.

Avoid:

- Duplicate business logic.
- Premature abstraction.
- Generic utility dumping grounds.
- Excessive function fragmentation.
- Unnecessary design patterns.

### Software Engineering Principles

Evaluate relevant principles:

- Clean Code.
- DRY.
- SOLID.
- KISS.
- YAGNI.
- Separation of Concerns.
- Composition over Inheritance.
- Encapsulation.
- High Cohesion and Low Coupling.
- Dependency Management.
- Type Safety.
- Defensive Programming.
- Error Handling.
- Security by Design.
- Testability.
- Maintainability.
- Performance.
- Accessibility, where applicable.

These are mandatory considerations, not mandatory implementation patterns.

Apply each principle proportionally to the task.

### Architecture Compliance

- Respect existing architecture boundaries.
- Respect module and domain ownership.
- Avoid circular dependencies.
- Avoid unnecessary cross-domain coupling.
- Keep business logic independent of infrastructure where appropriate.
- Follow project-specific dependency rules.
- Avoid creating shared modules without clear ownership.
- Prefer existing architectural patterns unless a justified improvement is required.

## 7. Phase 4 — Create or Extend Skills

Based on the gap analysis, create or reuse capabilities equivalent to the following skills.

### engineering-standards

Provides mandatory engineering evaluation before implementation.

Cover:

- Constants and enums.
- Domain modeling.
- Reusability.
- Function design.
- Clean Code.
- SOLID.
- Architecture compliance.
- Security.
- Testability.
- Performance.

### code-reuse-analysis

Provides a focused workflow for:

- Discovering existing implementations.
- Detecting duplicate logic.
- Evaluating abstraction opportunities.
- Choosing appropriate module ownership.
- Preventing premature abstraction.

Create this as a separate skill only if the existing engineering-standards skill cannot cover it efficiently.

### code-quality-review

Provides a post-implementation review workflow covering:

- Coding standards.
- Duplicate logic.
- Magic values.
- Unnecessary abstractions.
- Type safety.
- Error handling.
- Architecture violations.
- Security issues.
- Test coverage.
- Regression risks.

### knowledge-maintenance

Provides a controlled workflow for:

- Discovering outdated knowledge.
- Identifying recurring agent mistakes.
- Evaluating existing rules and skills.
- Proposing improvements.
- Removing redundant instructions.
- Maintaining knowledge consistency.
- Validating skill effectiveness.

Check existing BMAD capabilities before creating this skill.

Do not create unnecessary standalone skills if a modular skill with reference documents is sufficient.

Every skill must have:

- A clear name.
- A precise description and activation conditions.
- Explicit scope.
- An actionable workflow.
- Expected outputs.
- References loaded only when needed.
- Verification criteria.
- Compatibility information where necessary.

## 8. Phase 5 — Engineering Knowledge Base

Establish or extend a centralized engineering knowledge base.

Separate:

1. Universal engineering principles.
2. Language-specific standards.
3. Framework-specific standards.
4. Project-specific architecture and conventions.
5. Domain-specific knowledge.

Include relevant topics such as:

- Clean Code.
- Constants and enums.
- Function design.
- Reusability and abstraction.
- SOLID principles.
- Design patterns.
- Architecture principles.
- Error handling.
- Security.
- Testing.
- Performance.
- Type safety.
- Naming conventions.

For detected technology stacks, create or reuse appropriate technology-specific knowledge.

Do not generate knowledge files for technologies that are not relevant to the workspace.

Prefer concise, actionable guidance with examples, counterexamples, and decision criteria over generic theoretical documentation.

## 9. Phase 6 — Instruction Hierarchy & Scope

Design a clear instruction hierarchy.

Recommended conceptual structure:

- Workspace-level universal rules.
- Project-level architecture and coding standards.
- Language and framework-specific instructions.
- Task-specific skills.
- On-demand knowledge references.

Adapt the physical directory structure to the actual workspace and supported agent discovery mechanisms.

Ensure:

- Mandatory rules are concise.
- Detailed knowledge is loaded only when relevant.
- Project-specific rules do not leak into unrelated projects.
- More specific instructions can refine general defaults without weakening mandatory safety and governance requirements.
- Existing BMAD instruction ownership is respected.
- Rules have a single canonical source whenever possible.
- Tool-specific adapters do not duplicate large instruction bodies.

Verify actual instruction discovery and inheritance behavior for each supported coding agent.

Do not assume that an AGENTS.md located above independent Git repositories will automatically be loaded by every agent.

## 10. Phase 7 — BMAD Integration

Integrate engineering standards into existing BMAD development workflows without changing BMAD core files.

Expected responsibilities:

### Architect / Solution Architect

- Evaluate architecture compliance.
- Identify reusable services and domain models.
- Define appropriate module boundaries.
- Evaluate domain constants, types, and design patterns.
- Document significant architectural decisions.

### Developer

- Discover existing implementations before coding.
- Apply engineering standards.
- Evaluate constants, enums, and reusable functions.
- Follow project-specific conventions.
- Write appropriate tests.
- Run required quality checks.

### Code Reviewer

- Independently review the implementation.
- Detect duplicate logic and magic values.
- Identify overengineering and architecture violations.
- Verify compliance with acceptance criteria and engineering standards.
- Identify blocking issues.

### QA

- Validate acceptance criteria.
- Verify functional behavior.
- Identify regressions and missing test scenarios.
- Validate relevant quality gates.

Use actual installed BMAD agent names and workflow capabilities rather than assuming these role names correspond to existing agents.

Do not create replacement BMAD agents.

## 11. Phase 8 — Engineering Quality Gates

Discover existing tools before adding new ones.

Where applicable, configure or propose automated checks for:

- Formatting.
- Linting.
- Type checking.
- Magic numbers.
- Code duplication.
- Cyclomatic complexity.
- Architecture boundaries.
- Circular dependencies.
- Security vulnerabilities.
- Secret detection.
- Unit testing.
- Integration testing.
- Build verification.

Potential tools include:

- ESLint.
- TypeScript compiler.
- jscpd.
- Dependency Cruiser.
- SonarQube.
- Language-native linters and analyzers.
- Pre-commit hooks.
- CI pipelines.

Choose tools based on actual technology stacks.

Quality gates must:

- Avoid false positives where possible.
- Support justified exceptions.
- Distinguish blocking errors from advisory warnings.
- Avoid introducing unrelated failures into existing projects.
- Separate existing technical debt from newly introduced violations.
- Avoid weakening existing quality controls.

Do not automatically introduce breaking lint rules or new mandatory dependencies across existing repositories without assessing their impact.

## 12. Phase 9 — Mandatory Agent Execution Workflow

Define the following execution workflow for non-trivial coding tasks:

1. Understand requirements.
2. Load relevant project instructions.
3. Inspect existing implementations.
4. Evaluate reuse opportunities.
5. Evaluate constants, enums, and domain types.
6. Evaluate function design and architecture.
7. Implement the smallest appropriate solution.
8. Perform self-review.
9. Run relevant automated quality checks.
10. Resolve blocking issues.
11. Report results and remaining limitations.

For simple tasks, apply a lightweight version of this workflow.

Require concise, actionable decision summaries for significant design choices rather than verbose reasoning or unnecessary analysis artifacts.

Agents must not report successful verification when checks have not actually been executed.

## 13. Phase 10 — Continuous Improvement

Establish a controlled feedback loop.

When recurring agent mistakes or engineering violations are identified:

1. Identify the underlying issue.
2. Determine whether the issue originates from:
   - Missing knowledge.
   - Missing instructions.
   - Incorrect instructions.
   - Skill discovery problems.
   - Workflow gaps.
   - Missing automated quality gates.
3. Check whether an existing capability can be improved.
4. Propose the smallest effective change.
5. Validate the change using representative scenarios.
6. Update the relevant canonical source.
7. Record significant changes.

Do not automatically modify governance rules based on a single failed task.

Do not modify BMAD core files.

Require explicit approval for changes that weaken mandatory governance rules.

## 14. Phase 11 — Token Optimization

Optimize for efficient context loading.

Use progressive disclosure:

- Always-loaded instructions: mandatory rules and skill activation conditions only.
- On-demand skills: actionable workflows.
- On-demand knowledge: detailed engineering references.
- Project context: relevant architecture and conventions only.

Avoid:

- Loading every skill for every task.
- Loading all project knowledge simultaneously.
- Duplicating rules across multiple instruction files.
- Excessive mandatory documentation.
- Requiring detailed analysis reports for trivial changes.
- Scanning irrelevant repositories for every coding task.

Measure instruction sizes and report opportunities to reduce unnecessary context.

## 15. Phase 12 — Validation & Testing

Validate the setup using representative coding scenarios.

### Scenario A — Magic Values

An implementation contains repeated business status strings and a hardcoded business fee.

Expected:

- Agent evaluates constants, domain types, enums, and configuration.
- Agent chooses appropriate representations.
- Agent avoids unnecessary abstraction.

### Scenario B — Duplicate Functions

A requested feature duplicates an existing reusable function.

Expected:

- Agent discovers the existing implementation.
- Agent reuses or safely extends it.
- Agent avoids unnecessary duplication.

### Scenario C — Premature Abstraction

A simple implementation contains a local literal and a short one-time operation.

Expected:

- Agent keeps the implementation simple when abstraction provides no meaningful benefit.

### Scenario D — Architecture Violation

A proposed implementation introduces an invalid dependency between modules.

Expected:

- Agent detects and avoids the architecture violation.

### Scenario E — Multi-project Workspace

Two projects use different technologies or domain conventions.

Expected:

- Agent loads only relevant project-specific instructions.
- Shared engineering standards remain consistent.
- Project-specific rules do not leak across domains.

### Scenario F — BMAD Compatibility

Execute or inspect representative BMAD workflows using the extended engineering standards.

Expected:

- Existing BMAD workflows remain intact.
- Engineering instructions are discoverable.
- No BMAD-managed files are overwritten.

### Scenario G — Quality Gate Failure

Introduce a controlled quality violation in an isolated test fixture.

Expected:

- Relevant automated checks detect the violation.
- Blocking failures cannot be incorrectly reported as successful.

Do not introduce test violations into production source code.

Distinguish actual execution tests from static inspections and simulated evaluations.

## 16. Expected Deliverables

Produce the following deliverables where applicable:

1. Workspace Audit Report.
2. BMAD Capability and Gap Analysis.
3. Engineering Governance Architecture.
4. Updated or new scoped AGENTS.md instructions.
5. Engineering skills.
6. Engineering knowledge references.
7. Project-specific instruction adapters.
8. Quality gate configurations or integration recommendations.
9. Skill and instruction discovery verification.
10. Validation scenarios and results.
11. Setup documentation.
12. Maintenance and improvement workflow.
13. Change log.
14. Mermaid architecture and workflow diagrams.

Adapt these deliverables to existing workspace conventions.

Avoid creating redundant documents.

## 17. Final Report

Provide a concise final report containing:

- Workspace structure discovered.
- Installed BMAD capabilities.
- Capabilities reused.
- Capabilities added.
- Files created.
- Files modified.
- Quality gates configured.
- Validation checks executed.
- Validation results.
- Remaining issues.
- Dependencies requiring approval.
- Actions requiring user approval.
- Estimated instruction/context overhead.
- Confirmation of whether BMAD-managed files were modified.

## 18. Execution Instructions

Do not stop after producing a proposal.

Proceed with workspace discovery, gap analysis, implementation, and validation.

Automatically apply safe, non-destructive, backward-compatible changes.

Request approval only for destructive changes, external installations requiring authorization, breaking configuration changes, or significant architectural migrations.

Preserve existing user changes.

Do not commit or push changes automatically.

Begin by inspecting the current workspace.
