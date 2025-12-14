<!--
Sync Impact Report:
- Version change: 1.1.0 → 1.2.0
- Modified principles:
  - Technology Standards section significantly expanded with Next.js 15+ Best Practices
  - Code Modularity Principles enhanced with React Server Components guidance
  - File Organization updated with Next.js 15+ conventions
- Added sections:
  - "Next.js 15+ Best Practices" subsection with comprehensive modern patterns
  - Server Components vs Client Components guidelines
  - Data fetching patterns (fetch API, streaming, caching)
  - Performance optimization standards
  - Metadata and SEO best practices
- Removed sections: N/A
- Templates requiring updates:
  ✅ plan-template.md - Constitution Check section aligns with principles
  ✅ spec-template.md - User story priorities and independent testing align
  ✅ tasks-template.md - Task organization by user story aligns with principles
- Follow-up TODOs: None
- Rationale for MINOR bump: Materially expanded Next.js guidance with modern best practices from v15+ applicable to current v16 installation
-->

# Spec Kit Constitution

## Core Principles

### I. Specification Before Implementation

Every feature MUST begin with a technology-agnostic specification that defines WHAT users need and WHY, never HOW to implement it. Specifications are written for business stakeholders, not developers, and focus on user value and measurable outcomes.

**Rationale**: Separating requirements from implementation enables better architecture decisions, prevents premature technology lock-in, and ensures features solve actual user problems rather than implementing assumed solutions.

### II. Structured Workflow Phases

Feature development MUST follow this sequential workflow: Constitution → Specify → Clarify → Plan → Tasks → Implement. Each phase has defined inputs, outputs, and quality gates that MUST pass before proceeding.

**Rationale**: A structured workflow ensures consistent quality, reduces rework from missed requirements, and provides clear checkpoints for stakeholder alignment. Each phase builds on validated outputs from previous phases.

### III. Independent User Stories

User stories MUST be independently testable increments, each delivering standalone value. Stories are prioritized (P1, P2, P3) with P1 representing the minimum viable product. Each story can be developed, tested, deployed, and demonstrated independently.

**Rationale**: Independent stories enable incremental delivery, parallel development, and early validation. Teams can deliver value story-by-story rather than waiting for complete feature implementation.

### IV. Technology-Agnostic Success Criteria

Success criteria MUST be measurable, technology-agnostic, and focused on user outcomes. Criteria must avoid implementation details (frameworks, databases, APIs) and instead measure user-facing metrics like task completion time, system capacity, or satisfaction rates.

**Rationale**: Technology-agnostic criteria ensure specifications remain valid across implementation changes and technology evolution. User-focused metrics align development with actual business value.

### V. Quality Gates and Validation

Every workflow phase MUST complete validation checklists before proceeding to the next phase. Specifications must have no unresolved clarifications (max 3 clarification markers allowed initially). Plans must pass constitution checks. Tasks must map to user stories with clear dependencies.

**Rationale**: Quality gates prevent defects from propagating downstream where they are exponentially more expensive to fix. Early validation reduces rework and ensures deliverables meet standards.

### VI. Task Organization by User Story

Implementation tasks MUST be organized by user story, not by technical layer. Each user story gets its own implementation phase with all necessary components (models, services, endpoints, tests) grouped together. Tasks within stories are marked for parallel execution where possible.

**Rationale**: Story-based organization enables independent implementation and testing of each story. It prevents cross-story dependencies that block progress and allows teams to deliver working increments.

### VII. Documentation as Code

All feature artifacts (specs, plans, tasks, contracts, data models, research) MUST live in version-controlled `specs/[number]-[short-name]/` directories alongside code. Documentation follows the same branching, review, and merge process as code.

**Rationale**: Co-locating documentation with code ensures specifications stay synchronized with implementation. Version control provides audit trails and enables documentation to evolve with the codebase.

## Quality Gates

### Specification Phase Gates

- No implementation details (languages, frameworks, APIs) present
- All mandatory sections completed with concrete details
- Maximum 3 [NEEDS CLARIFICATION] markers (only for critical scope/security/UX decisions)
- Requirements are testable and unambiguous
- Success criteria are measurable and technology-agnostic
- User stories have clear priorities and independent test criteria

### Planning Phase Gates

- All NEEDS CLARIFICATION markers from spec resolved via research
- Constitution check passes (or violations explicitly justified)
- Technology choices documented with rationale in research.md
- Data model entities mapped to user stories
- API contracts defined for all user interactions
- File structure specified for repository

### Task Phase Gates

- All tasks organized by user story in priority order
- Each task has unique ID, clear description, and file path
- Parallel tasks marked with [P] indicator
- Dependencies explicitly documented
- Each user story phase is independently completable
- Setup and foundational phases clearly separated from user stories

### Implementation Phase Gates

- All checklists reviewed (implementation can proceed with user confirmation if incomplete)
- Tests written before implementation (if TDD approach specified)
- Each task marked complete only when fully functional
- User stories validated independently before moving to next priority
- Code follows project style and linting rules

## Development Workflow

### Feature Initialization

1. Generate concise short-name (2-4 words) capturing feature essence
2. Check remote branches, local branches, and specs directories for highest existing number
3. Create branch `[number]-[short-name]` and directory `specs/[number]-[short-name]/`
4. Initialize spec.md from template with user's feature description

### Specification Development

1. Parse feature description and extract actors, actions, data, constraints
2. Fill spec template with concrete details, making informed guesses for unclear aspects
3. Generate specification quality checklist and validate all items
4. Present max 3 clarification questions to user if critical decisions needed
5. Update spec with clarification answers and re-validate

### Technical Planning

1. Run setup script to establish planning context
2. Research all technical unknowns and document decisions in research.md
3. Define data model with entities mapped to user stories
4. Generate API contracts for all user interactions
5. Update agent context files with new technology decisions
6. Validate plan against constitution principles

### Task Generation

1. Load spec (for user stories) and plan (for tech stack and structure)
2. Generate Setup phase (project initialization)
3. Generate Foundational phase (blocking prerequisites for all stories)
4. Generate one phase per user story in priority order (P1, P2, P3...)
5. Generate Polish phase (cross-cutting concerns)
6. Document dependencies and parallel execution opportunities

### Implementation Execution

1. Check all checklists for completeness (warn user if incomplete)
2. Setup project structure and ignore files based on technology stack
3. Execute tasks phase-by-phase following dependency order
4. Mark tasks complete immediately after finishing
5. Validate each user story independently at checkpoints
6. Report progress and halt on blocking failures

## Technology Standards

### Next.js Application Standards

- Use Next.js 16 with App Router architecture (not Pages Router)
- TypeScript strict mode enabled
- ESLint with Next.js recommended rules (core-web-vitals + TypeScript)
- Tailwind CSS v4 via PostCSS plugin
- Path aliases via `@/*` mapping to project root

### Next.js 15+ Best Practices

#### Server Components by Default

- All components MUST be React Server Components by default
- Only add `'use client'` directive when client-side interactivity is required
- Client components needed for: event handlers, browser APIs, hooks (useState, useEffect)
- Keep client components small and leaf-level in the component tree
- Pass server-fetched data to client components via props

**Rationale**: Server Components reduce JavaScript bundle size, enable server-side data fetching without waterfalls, and improve initial page load performance.

#### Data Fetching Patterns

- Use native `fetch()` API with Next.js automatic caching and revalidation
- Fetch data in Server Components at the component level (colocation)
- Use `async/await` directly in Server Components
- Leverage Next.js caching: `fetch(url, { cache: 'force-cache' })` for static data
- Use `fetch(url, { next: { revalidate: 3600 }})` for time-based revalidation
- Use `fetch(url, { cache: 'no-store' })` for dynamic, always-fresh data
- Implement Suspense boundaries with loading.tsx for streaming

**Rationale**: Native fetch with automatic caching eliminates need for client-side data fetching libraries, reduces waterfall requests, and enables streaming UI for better perceived performance.

#### Route Handlers and API Routes

- Create API endpoints using Route Handlers in `app/api/*/route.ts`
- Export async functions: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`
- Return `Response` objects or use `NextResponse` for enhanced functionality
- Handle errors with try-catch and appropriate HTTP status codes
- Use Route Handlers for: webhooks, API proxies, server actions that need REST endpoints

#### Performance Optimization

- Use `<Image>` component from `next/image` for automatic optimization
- Implement dynamic imports with `next/dynamic` for code splitting
- Use `loading.tsx` files for instant loading states with Suspense
- Leverage `<Link>` component's automatic prefetching
- Minimize client-side JavaScript by maximizing Server Component usage
- Use `generateMetadata()` for dynamic SEO instead of `<Head>` components

#### Metadata and SEO

- Define static metadata via exported `metadata` object in layouts and pages
- Use `generateMetadata()` for dynamic metadata based on params
- Implement proper OpenGraph and Twitter Card metadata
- Set appropriate viewport and theme-color metadata
- Use structured data (JSON-LD) for rich search results

### Code Modularity Principles

- **Separation of Concerns**: Separate data fetching, business logic, and presentation
- **Component Isolation**: Each component MUST have a single, well-defined responsibility
- **Reusability**: Extract common patterns into shared utilities and components
- **Clear Dependencies**: Use explicit imports, avoid circular dependencies
- **Type Safety**: Leverage TypeScript's type system for compile-time guarantees
- **Server/Client Boundary**: Clearly mark client components, keep server components pure
- **Composition over Inheritance**: Favor component composition over complex hierarchies

### File Organization

- Application code in `app/` directory following App Router conventions
- Route segments: `app/[route]/page.tsx` for pages
- Layouts: `app/[route]/layout.tsx` for nested layouts
- Loading states: `app/[route]/loading.tsx` for Suspense boundaries
- Error boundaries: `app/[route]/error.tsx` for error handling
- Global styles in `app/globals.css` with CSS variables for theming
- Shared utilities in `lib/` directory
- Shared components in `components/` directory (organized by domain or feature)
- Type definitions in `types/` directory or colocated with features
- Server actions in `actions/` directory or colocated with features
- TypeScript target ES2017 with bundler module resolution

### Code Quality

- All code MUST pass ESLint checks before commit
- TypeScript strict mode MUST NOT be circumvented
- No unused variables or imports
- Consistent formatting (enforced by ESLint)
- Functions should be small, focused, and testable (max 50 lines preferred)
- Avoid deep nesting (max 3 levels preferred)
- Use meaningful variable and function names that convey intent
- Avoid premature optimization - prioritize readability first
- Document complex logic with clear comments explaining "why", not "what"
- Prefer explicit over implicit (no magic numbers, clear conditions)

### Component Design Standards

- Components should be pure functions with predictable outputs
- Props should be immutable - never mutate incoming props
- Use TypeScript interfaces for prop types
- Destructure props at function signature for clarity
- Provide meaningful default prop values where appropriate
- Keep component files focused - one primary component per file
- Colocate related components, tests, and styles when beneficial

## Governance

### Constitution Authority

This constitution supersedes all other development practices and documentation. When conflicts arise between this constitution and other guidance, the constitution takes precedence.

### Amendment Process

Amendments to this constitution require:
1. Documented justification for the change
2. Impact analysis on existing templates and workflows
3. Version bump following semantic versioning (MAJOR.MINOR.PATCH)
4. Updates to all dependent templates and command files
5. Sync Impact Report prepended as HTML comment

### Compliance Verification

All feature specifications, plans, and implementations MUST verify compliance with constitution principles. Violations must be explicitly justified with rationale for approval. Complexity must always be justified against the simplest solution.

### Semantic Versioning Rules

- **MAJOR**: Backward-incompatible changes (principle removals or redefinitions)
- **MINOR**: New principles added or materially expanded guidance
- **PATCH**: Clarifications, wording improvements, non-semantic refinements

### Development Guidance

Runtime development guidance is provided in `CLAUDE.md` for AI agents and README.md for human developers. These files must stay synchronized with constitution principles.

**Version**: 1.2.0 | **Ratified**: 2025-12-14 | **Last Amended**: 2025-12-14
