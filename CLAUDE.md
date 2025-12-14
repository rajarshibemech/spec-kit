# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 web application with TypeScript and Tailwind CSS v4. The project includes a comprehensive feature development workflow system called "Spec Kit" that provides structured workflows for specification, planning, and implementation of features.

## Common Commands

### Development
```bash
npm run dev        # Start development server on http://localhost:3000
npm run build      # Build production bundle
npm run start      # Start production server
npm run lint       # Run ESLint
```

### Testing
This project does not have a test suite configured yet. Tests would typically be added via Jest or Vitest for Next.js projects.

## Architecture

### Next.js App Structure

- **App Router**: Uses Next.js 16's App Router architecture (`app/` directory)
- **Layout**: Root layout in `app/layout.tsx` configures fonts (Geist Sans, Geist Mono) and global metadata
- **Pages**: Main page component at `app/page.tsx`
- **Styling**: Global styles in `app/globals.css` using Tailwind CSS v4 (PostCSS plugin)
- **Path Aliases**: `@/*` maps to project root (configured in `tsconfig.json`)

### Spec Kit Workflow System

The `.specify/` and `.cursor/commands/` directories contain a feature development workflow system:

**Workflow Commands** (available as Cursor slash commands):
1. `/speckit.constitution` - Create/update project constitution (development principles)
2. `/speckit.specify` - Create feature specification from natural language
3. `/speckit.clarify` - Identify and resolve underspecified areas in specs
4. `/speckit.plan` - Generate technical implementation plan
5. `/speckit.tasks` - Break plan into actionable, dependency-ordered tasks
6. `/speckit.checklist` - Generate custom validation checklists
7. `/speckit.analyze` - Cross-artifact consistency analysis
8. `/speckit.implement` - Execute implementation following task breakdown
9. `/speckit.taskstoissues` - Convert tasks to GitHub issues

**Key Workflow Principles**:
- Feature development follows a structured path: Constitution → Specify → Plan → Tasks → Implement
- Each feature gets its own branch (`[number]-[short-name]`) and spec directory (`specs/[number]-[short-name]/`)
- Specs are technology-agnostic and focus on WHAT/WHY (not HOW)
- Plans translate specs into technical design with tech stack decisions
- Tasks are organized by user story with clear priorities (P1, P2, P3)
- User stories should be independently testable increments

**Important Files**:
- `.specify/memory/constitution.md` - Project development principles (template to be filled)
- `.specify/templates/` - Templates for spec, plan, tasks, checklists
- `.specify/scripts/bash/` - Shell scripts for workflow automation
- `.cursor/commands/speckit.*.md` - Command definitions with execution logic

**Workflow Scripts**:
- `create-new-feature.sh` - Creates feature branch and initializes spec
- `setup-plan.sh` - Sets up planning context
- `check-prerequisites.sh` - Validates feature readiness
- `update-agent-context.sh` - Updates AI agent context with new tech stack

### TypeScript Configuration

- **Target**: ES2017
- **Strict Mode**: Enabled
- **JSX**: Configured for React
- **Module Resolution**: Bundler mode (Next.js optimization)
- Uses Next.js TypeScript plugin for enhanced type checking

## Development Guidelines

### When Working with Spec Kit

1. **Starting a New Feature**: Use `/speckit.specify` with a feature description to create the spec
2. **Planning Phase**: After spec approval, use `/speckit.plan` to generate technical design
3. **Task Breakdown**: Use `/speckit.tasks` to create executable task list organized by user story
4. **Implementation**: Use `/speckit.implement` to execute tasks (checks checklists first)
5. **Quality Gates**: Commands enforce quality checks before proceeding to next phase

### Spec Kit File Locations

- Feature specs live in: `specs/[number]-[short-name]/spec.md`
- Implementation plans: `specs/[number]-[short-name]/plan.md`
- Task breakdowns: `specs/[number]-[short-name]/tasks.md`
- Checklists: `specs/[number]-[short-name]/checklists/`
- API contracts: `specs/[number]-[short-name]/contracts/`
- Research docs: `specs/[number]-[short-name]/research.md`

### Code Style

- ESLint configured with Next.js recommended rules (core-web-vitals + TypeScript)
- Ignores: `.next/`, `out/`, `build/`, `next-env.d.ts`
- No specific test configuration yet

### Important Notes

- The Spec Kit system expects shell scripts to be executed from repository root
- When using Spec Kit scripts, always use absolute paths as returned by JSON output
- Single quotes in bash arguments require escape syntax: `'I'\''m Groot'` or use double quotes
- The constitution file (`.specify/memory/constitution.md`) is a template that needs values filled in
- Feature branches follow naming convention: `[number]-[short-name]` (e.g., `1-user-auth`)
