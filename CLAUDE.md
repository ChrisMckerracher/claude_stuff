# CLAUDE.md

This file provides guidance for Claude Code when working in this repository.

## Project Overview

Agent Ecosystem is a Claude Code plugin providing 7 specialized AI agents for software development workflows. It uses beads for task tracking and merge tree workflows for feature decomposition.

**Key Components:**
- **7 Specialist Agents:** Orchestrator, Architect, Product, Coding, QA, Code Review, Security
- **Spelunk System:** Persistent codebase exploration with hash-based cache validation
- **Merge Tree Workflows:** Decompose features into dependent tasks

## Build and Test Commands

```bash
# Run all tests
./scripts/test-ecosystem.sh

# Dashboard (TypeScript)
cd dashboard && npm install && npm run build
cd lib && npm install && npm run build

# Verify beads installation
bd --version
bd ready  # Show available tasks
```

## Code Style Guidelines

### Markdown Files
- Use ATX-style headers (`#` not underlines)
- Tables for structured data (commands, options, mappings)
- Code blocks with language hints
- Keep lines under 100 characters where practical

### TypeScript (lib/, dashboard/)
- ES modules with `.ts` extension
- Explicit type annotations for function parameters and returns
- Use interfaces over type aliases for object shapes
- Tests use `.test.ts` suffix

### Shell Scripts (scripts/, hooks/)
- Bash with `#!/bin/bash` shebang
- Use `set -e` for fail-fast behavior
- Quote variables: `"$VAR"` not `$VAR`

## Agent Ecosystem Patterns

### Authority Hierarchy
```
Human (ultimate authority)
  |
Architect Agent (drafts design first)
  |
Security Agent (VETO power)
  |
Product / Coding / QA (peer consensus)
  |
Code Review Agent (gatekeeper)
```

### Agent Modes
Most agents support two modes:
- **examine:** Read-only exploration, no changes
- **execute:** Take action (implement, review, etc.)

### Agent Layer Constraints
**Documentation-layer agents** (Architect, Product, QA):
- Read from `docs/`, `README.md`, config files
- Cannot read source code directly
- Delegate to Coding Agent via spelunk for codebase info

**Code-layer agents** (Coding, Security):
- Full source code access
- Write findings to `docs/spelunk/` for other agents

### Task Scope Rules
- Target 500 lines per task, max 1000
- No scope creep - if you discover new work, create a new bead
- Stay within assigned task boundaries

## LSP Usage Patterns

LSP is enabled by default in Claude Code 2.0.74+. Use LSP tool calls for:
- `documentSymbol` - Get symbols from a file
- `findReferences` - Find all references to a symbol
- `hover` - Get type information at a position
- `goToDefinition` - Navigate to symbol definition

**Tool Delegation Pattern:**
```
1. Plan: Determine what LSP calls are needed
2. Execute: Make LSP tool calls (you execute them)
3. Process: Filter results through lens specifications
```

Fallback chain: LSP -> AST (ast-grep/semgrep) -> Grep

## Important File Locations

| Path | Purpose |
|------|---------|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `agents/*.md` | Agent system prompts |
| `skills/*/SKILL.md` | Skill definitions |
| `commands/*.md` | Slash command definitions |
| `hooks/` | Git and session hooks |
| `lib/spelunk/` | Spelunk TypeScript implementation |
| `docs/plans/architect/` | Architecture design documents |
| `docs/spelunk/` | Generated codebase exploration docs |
| `docs/spelunk/_staleness.json` | Hash validation for spelunk docs |
| `docs/specs/features/` | Gherkin feature specs (BDD) |
| `tests/e2e/` | Playwright e2e tests generated from specs |
| `tests/e2e/playwright.config.ts` | Playwright config with video recording |

## Human Validation Gates

Four mandatory approval points where agents pause:

| Gate | When | Agent Says |
|------|------|------------|
| Design Review | After architect writes design doc | "Design draft complete. Review and approve/revise/discuss." |
| Decision Record | After design approval | "Decision record updated. Proceeding to decomposition." |
| Pre-Implementation | After decompose creates task tree | "Task tree created. Want me to spawn N Coding Agents?" |
| Pre-Commit | After implementation complete | "Ready to commit?" |

**Rules:**
- Never skip mandatory gates
- Silence is not approval - wait for explicit response
- Human can always request changes at any gate
- The Decision Record gate applies when the approved design includes a meaningful architecture
  choice, tradeoff, or approved exception. Create or update an ADR/decision record with
  context, decision, consequences, alternatives/reasoning, and a link back to the design doc
  before decomposition or implementation.

## Common Workflows

### Start New Feature
```
/product spec       # Write Gherkin feature spec (QA reviews)
/architect          # Co-design with human (reads spec if exists)
/architect          # Record accepted architecture decisions when required
/decompose          # Create task tree
/visualize          # See what's ready
```

### BDD Feature Spec Workflow
```
/product spec                    # Product writes Gherkin spec
                                 # QA reviews (conversational approval)
/architect                       # Architect reads spec, designs solution
/decompose                       # Break into tasks
/code                            # Implement features
/qa generate-tests <spec-path>   # QA generates Playwright tests from spec
                                 # Tests run with video recording
```

Gherkin specs → Playwright tests flow:
- Given/When/Then → arrange/act/assert
- Background → beforeEach hook
- Scenario Outline → parameterized tests
- Video captured on test retry for debugging

### Implement Task
```
/code               # Implement task (TDD)
/review             # Check quality
/security           # Security gate
/merge-up           # Merge to parent
```

## Plugin Development Notes

- Plugin root is the repository root
- Commands in `commands/` are exposed as `/command-name`
- Skills in `skills/*/SKILL.md` are invocable
- Hooks registered in `hooks/hooks.json`
- Test changes with `./scripts/test-ecosystem.sh`


<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:7510c1e2 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->
