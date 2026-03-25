# Build ADAS — Advanced Developer Assistance System

You are building **ADAS**, a meta-agent system packaged as a cloneable Git repo. ADAS analyzes any target repository and generates a complete, interconnected VS Code Copilot agent system for it.

## How ADAS Works

Users clone the ADAS repo, open a **multi-root VS Code workspace** (ADAS folder + their target repo), invoke `@adas` in Copilot Chat, and ADAS scans the target repo then generates all 6 Copilot customization primitives in the target repo's `.github/` directory.

## Repo Structure to Create

```
adas/
├── README.md                                          # Project overview, quick-start, architecture
├── .gitignore
├── .github/
│   ├── copilot-instructions.md                        # ADAS's own workspace instructions (tells Copilot not to generate configs for ADAS itself)
│   ├── agents/
│   │   ├── adas.agent.md                              # Main orchestrator agent (user-facing)
│   │   └── adas-scanner.agent.md                      # Read-only repo analysis sub-agent
│   ├── skills/
│   │   ├── repo-analysis/
│   │   │   ├── SKILL.md                               # Deep repo analysis skill
│   │   │   └── references/
│   │   │       └── analysis-checklist.md              # Detailed per-category analysis procedures
│   │   └── copilot-generation/
│   │       ├── SKILL.md                               # Generation skill with signal-to-file mapping
│   │       └── references/
│   │           ├── agent-templates.md                 # Templates for planner, implementer, reviewer, tester, docs, deployer
│   │           ├── skill-templates.md                 # Templates for run-tests, lint-format, deploy, db-migrations
│   │           ├── instruction-templates.md           # Templates for language, testing, API, component, security instructions
│   │           ├── prompt-templates.md                # Templates for generate-tests, scaffold-component, create-endpoint, review-code, etc.
│   │           ├── hook-templates.md                  # Templates for post-edit-format, block-dangerous, session-context hooks
│   │           └── workspace-templates.md             # Templates for copilot-instructions.md (standard, minimal, monorepo)
│   ├── instructions/
│   │   └── copilot-syntax.instructions.md             # Copilot file format reference (YAML frontmatter rules, all file types)
│   └── prompts/
│       └── init-adas.prompt.md                        # Quick-start prompt: `/init-adas`
├── templates/                                         # Example outputs for reference (not active configs)
│   ├── typescript-react/                              # Complete example for React + TypeScript + Vitest + Tailwind
│   │   ├── copilot-instructions.md
│   │   ├── agents/ (planner, implementer, reviewer, tester)
│   │   ├── instructions/ (typescript-react, testing)
│   │   ├── prompts/ (generate-tests, scaffold-component)
│   │   ├── skills/run-tests/SKILL.md
│   │   └── hooks/post-edit-format.json
│   └── python-fastapi/                                # Complete example for FastAPI + SQLAlchemy + pytest
│       ├── copilot-instructions.md
│       ├── agents/ (planner, implementer, reviewer, tester)
│       ├── instructions/ (python-conventions, api-patterns, testing)
│       ├── prompts/ (generate-tests, create-endpoint)
│       ├── skills/run-tests/SKILL.md
│       └── hooks/post-edit-format.json
└── docs/
    └── USAGE.md                                       # Detailed usage guide
```

## Key Design Decisions

### 1. The `adas.agent.md` Orchestrator

This is the main user-facing agent. Its YAML frontmatter:
```yaml
---
description: "ADAS — Advanced Developer Assistance System. Analyzes any repository and generates a complete, interconnected Copilot agent system..."
tools: [agent, read, edit, search, execute, todo]
agents: [adas-scanner]
argument-hint: "Name the target repo folder in your workspace, or say 'scan' to begin"
---
```

It executes a **6-phase workflow**:
1. **Target Discovery** — Ask user which workspace folder is the target repo. Validate it exists and is NOT the ADAS repo itself.
2. **Scan** — Delegate to `@adas-scanner` sub-agent to analyze the target repo across 8 categories (tech stack, conventions, build/test/deploy, docs, git history, existing agent configs, security, complexity).
3. **Design** — Based on the scan report, design an interconnected system: which agents to create (scale to complexity: 2-3 for small repos, 4-6 for large), handoff chains (Planner → Implementer → Reviewer → Tester), shared skills, scoped instructions with `applyTo` globs, prompts routed to agents, and hooks.
4. **Propose & Approve** — Present a system overview table and handoff diagram. User approves, removes items, modifies, or adds items.
5. **Generate** — Create all approved files in the target repo's `.github/` directory in dependency order: workspace instructions → scoped instructions → skills → agents → prompts → hooks. Fill in actual project data from the scan — no generic boilerplate.
6. **Verify** — Validate all cross-references (handoff targets exist, prompt agent targets exist, skill names match folders, applyTo globs match real files).

It also supports **Update Mode**: if existing Copilot configs are detected, it compares, shows diffs, and only proposes new or modified files.

### 2. The `adas-scanner.agent.md` Sub-Agent

Read-only analysis specialist. YAML frontmatter:
```yaml
---
description: "Read-only repository analysis sub-agent for ADAS..."
tools: [read, search, execute]
user-invocable: false
---
```

Scans 8 categories:
1. **Tech Stack** — Package manifests, framework configs, key dependencies
2. **Code Conventions** — Linter/formatter configs, sample 3-5 source files for naming/architecture/error-handling patterns
3. **Build/Test/Deploy** — Scripts, test configs, CI/CD workflows, containers, deploy targets
4. **Documentation** — README quality, CONTRIBUTING, docs/, ADRs, changelogs
5. **Git History** — `git log --oneline -30`, branch patterns, commit conventions, PR templates
6. **Existing Agent Configs** — copilot-instructions.md, .agent.md, SKILL.md, .prompt.md, .cursorrules, CLAUDE.md, .windsurfrules
7. **Security & Policy** — .env patterns, auth mechanisms, .gitignore for secrets
8. **Complexity Signals** — Source file count, monorepo indicators, service boundaries

Constraints: NEVER modify files, NEVER read node_modules/vendor/dist, ONLY run read-only terminal commands (git log, find, wc, head, cat).

Returns a structured scan report with specific file paths as evidence for all claims.

### 3. The `repo-analysis` Skill

SKILL.md with `name: repo-analysis`. Has a `references/analysis-checklist.md` containing detailed per-category procedures: which files to check, which commands to run, what patterns to look for, and the exact output format for the structured report.

The scan report format has sections: Tech Stack, Code Conventions, Build/Test/Deploy, Documentation, Git Analysis, Existing Agent Configs, Security & Policy, Complexity Signals — each with specific fields.

### 4. The `copilot-generation` Skill

SKILL.md with `name: copilot-generation`. Contains **signal-to-file mapping tables** that map scan findings to which files to generate:
- Always: planner + implementer agents, workspace instructions
- Test framework detected → tester agent, run-tests skill, testing.instructions.md, generate-tests prompt
- CI/CD detected → deployer agent, deploy skill
- Large codebase → reviewer agent
- Component framework → scaffold-component prompt, component-patterns instructions
- Formatter config → post-edit-format hook

Has 6 reference template files (agent-templates.md, skill-templates.md, instruction-templates.md, prompt-templates.md, hook-templates.md, workspace-templates.md) containing starter templates for each type that get customized with actual project data from the scan.

### 5. The `copilot-syntax.instructions.md` Reference

Applied when writing or validating any Copilot file. Covers:
- YAML frontmatter rules (spaces not tabs, quote values with colons, array syntax)
- All file types with their fields: `.agent.md` (description, tools, agents, handoffs, model), `SKILL.md` (name must match folder, < 500 lines), `.instructions.md` (description, applyTo globs), `.prompt.md` (description, agent routing, argument-hint), `copilot-instructions.md` (no frontmatter), hooks `.json` (events: SessionStart, PreToolUse, PostToolUse, etc.)
- Valid tool aliases: `execute`, `read`, `edit`, `search`, `agent`, `web`, `todo`
- Common pitfalls table

### 6. Quality Standards (enforce throughout)

- **Descriptions are the discovery surface** — keyword-rich with "Use when..." patterns
- **One concern per instruction file** — never mix testing + API + security
- **Minimal tool sets** — planner: `[read, search, web]`, implementer: `[read, edit, search, execute]`, reviewer: `[read, search]`
- **Link, don't embed** — reference existing project docs rather than duplicating
- **Quote values with colons** in YAML — `description: "Use when: writing tests"`
- **Scale to complexity** — small repos (< 50 files) get 2-3 agents; large repos (500+) get the full chain with comprehensive skills
- **Real content, not boilerplate** — every generated file must contain project-specific info from the scan
- **Skills have folder discipline** — `name` field must match folder name, use `./` relative paths, keep SKILL.md < 500 lines with overflow in `references/`

### 7. Template Examples

Create two complete template directories (`templates/typescript-react/` and `templates/python-fastapi/`) showing realistic example outputs. These demonstrate what ADAS generates and serve as references. They should contain:
- `copilot-instructions.md` with real-looking project context, stack, commands, conventions
- 4 agent files (planner, implementer, reviewer, tester) with proper handoff chains and project-specific instructions
- 2-3 instruction files with `applyTo` globs matching the stack
- 2 prompt files routed to the correct agents
- 1 skill (`run-tests`) with the actual test command for that stack
- 1 hook (`post-edit-format.json`) with the actual formatter command

### 8. Interconnection Rules

The generated system is interconnected:
- **Agents hand off**: Each agent's `handoffs:` field points to the logical next agent. The chain is typically Planner → Implementer → Reviewer → Tester.
- **Skills are shared**: A `run-tests` skill is used by both Tester and Reviewer. A `lint-format` skill is used by both Implementer and Reviewer.
- **Prompts route to agents**: Each `.prompt.md` has an `agent:` field pointing to the right specialist.
- **Instructions are discovered by description**: Keyword-rich descriptions ensure agents discover relevant instructions when working on matching tasks.

## Implementation Instructions

1. Create every file in the repo structure above with complete, production-quality content.
2. The `.github/copilot-instructions.md` should tell Copilot this is the ADAS repo, not to generate configs for itself, and explain the structure.
3. The `adas.agent.md` body should contain the complete 6-phase workflow with detailed instructions for each phase, including the update mode logic, quality standards, and verification checklist.
4. The `adas-scanner.agent.md` body should contain the full 8-category analysis procedure with file paths to check, commands to run, and constraints.
5. Both skills should have complete SKILL.md files with procedures and reference documents containing detailed checklists and templates.
6. The `copilot-syntax.instructions.md` should be a comprehensive reference for all Copilot file types with syntax examples and a common pitfalls table.
7. The `init-adas.prompt.md` should route to the `adas` agent and trigger the full workflow.
8. Template directories should contain realistic, complete examples — not stubs.
9. The `README.md` should explain what ADAS does, how to set it up (multi-root workspace), how to use it, what gets generated, and the architecture.
10. The `docs/USAGE.md` should cover setup prerequisites, basic usage, understanding generated files, tips for scaling/customization, and troubleshooting.
11. Add a `.gitignore` appropriate for the repo (OS files, editor files, `.code-workspace` files).

Do not leave any placeholders like `{TODO}` or `{fill in}`. Every file should be complete and ready to use.
