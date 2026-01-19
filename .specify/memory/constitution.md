<!--
Sync Impact Report:
Version change: 0.0.0 → 1.0.0 (initial constitution)
Added sections: All sections (initial creation)
Added principles: 7 core principles for ArenaDX development workflow
Templates requiring updates: 
✅ .specify/templates/plan-template.md (Constitution Check section)
✅ .specify/templates/spec-template.md (requirements alignment)
✅ .specify/templates/tasks-template.md (task categorization)
✅ .specify/templates/commands/*.md (generic guidance verification)
Follow-up TODOs: None
-->

# ArenaDX Constitution

## Core Principles

### I. Specification-First Development
Every feature MUST start with a complete specification including user stories, requirements, and success criteria. Specifications MUST be independently testable and approved before implementation begins. No code shall be written without a corresponding spec.

### II. CLI Interface
All functionality MUST be accessible via command-line interface. CLI tools MUST follow text in/out protocol: stdin/args → stdout, errors → stderr. All commands MUST support both JSON and human-readable output formats for programmatic and interactive use.

### III. Test-First Approach
Test-Driven Development is MANDATORY for all features. Tests MUST be written before implementation, verified to fail, then implementation must make tests pass. Red-Green-Refactor cycle MUST be strictly enforced with test coverage requirements.

### IV. Integration Testing
Integration tests are REQUIRED for all cross-component interactions. Focus areas: new library contracts, contract changes, inter-service communication, shared schemas, and end-to-end user journeys. Integration tests MUST validate system behavior beyond unit test boundaries.

### V. Observability
All components MUST implement structured logging and monitoring. Text I/O ensures debuggability. Every operation MUST log appropriate context, timing, and error information. Systems MUST expose health endpoints and metrics for operational visibility.

### VI. Versioning & Breaking Changes
All components MUST follow semantic versioning (MAJOR.MINOR.PATCH). Breaking changes require MAJOR version increment and migration documentation. Backward compatibility MUST be preserved within MINOR versions. All public APIs MUST be versioned.

### VII. Simplicity & YAGNI
Start simple and add complexity only when justified by requirements. YAGNI (You Aren't Gonna Need It) principles MUST guide development. Avoid over-engineering and premature optimization. Solutions MUST be as simple as possible while meeting requirements.

### VIII. Project-Specific Constraints (ArenaDX MVP)
- Windows-primary development: Prefer cross-platform libraries; handle long paths (≥260 chars); avoid Unix-specific tools.
- CLI-only MVP: Node.js 20+ / TypeScript / ESM; no GUI or web server in core.
- Sandboxing: Use temporary filesystem copies for battle execution (no Docker, no git worktrees).
- Judging: Weighted scoring — test pass rate 55%, diff size 25%, build success 20%.
- Safety: Require explicit y/N confirmation before git apply/commit; mask API keys in logs/output.
- Observability: Use Pino for structured logging; store battle artifacts in .arenadx/battles/.
- Dependencies: Restrict to proven/boring packages: commander, enquirer, fs-extra, simple-git, execa, pino.

## Technology Stack Requirements

### Development Environment
- Primary: Node.js 20+ with TypeScript/ESM; secondary languages only via justified extension
- CLI-based tooling for all development operations
- Git-based version control with feature branch workflow
- Structured specification format using Markdown

### Quality Assurance
- Automated testing framework integration
- Code quality gates and linting requirements
- Documentation generation from specifications
- Continuous integration validation

## Development Workflow

### Feature Development Process
1. **Specification Phase**: Complete feature spec with user stories and requirements
2. **Planning Phase**: Technical research and implementation plan
3. **Implementation Phase**: Test-first development with validation
4. **Integration Phase**: Cross-component testing and validation
5. **Documentation Phase**: Update all relevant documentation

### Code Review Requirements
- All changes MUST pass automated quality gates
- Peer review REQUIRED for all feature implementations
- Constitution compliance MUST be verified in all reviews
- Specifications MUST be updated before code approval

### Quality Gates
- Test coverage thresholds MUST be met
- Integration tests MUST pass for all changes
- Documentation MUST be current and accurate
- Performance benchmarks MUST be satisfied

## Governance

This constitution supersedes all other development practices and guidelines. Amendments require documentation, approval process, and migration plan for existing code.

### Amendment Procedure
- Proposed amendments MUST be documented with rationale
- Amendments require team review and consensus approval
- Migration plans MUST be provided for breaking changes
- All dependent templates and documentation MUST be updated

### Compliance Review
- All pull requests MUST verify constitution compliance
- Complexity MUST be justified with business value
- Violations require explicit approval and documentation
- Regular audits MUST verify ongoing compliance

### Versioning Policy
- Constitution versions follow semantic versioning
- MAJOR: Backward incompatible governance changes
- MINOR: New principles or expanded guidance
- PATCH: Clarifications and non-semantic refinements

**Version**: 1.0.0 | **Ratified**: 2026-01-18 | **Last Amended**: 2026-01-18