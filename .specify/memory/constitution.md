<!--
SYNC IMPACT REPORT
==================
Version Change: 0.0.0 → 1.0.0
Modified Principles: N/A (Initial ratification)
Added Sections:
  - Five core principles: Code Elegance, Quality Excellence, Testing Standards, User Experience, Resiliency
  - Development Standards section
  - Quality Assurance section
Removed Sections: N/A
Templates Requiring Updates:
  ✅ plan-template.md - Constitution Check section aligns with new principles
  ✅ spec-template.md - User scenarios and success criteria align with UX principle
  ✅ tasks-template.md - Task structure supports quality and testing principles
Follow-up TODOs: None
-->

# Asaph AI Constitution

## Core Principles

### I. Code Elegance

Code MUST be expressive, maintainable, and leverage language idioms effectively.

**Non-Negotiable Rules**:
- Use declarative over imperative patterns where appropriate (LINQ, pattern matching, expression-bodied members)
- Prefer immutability by default (records for value objects, readonly fields, init-only properties)
- Apply Domain-Driven Design principles for domain modeling (aggregates, entities, value objects)
- Follow SOLID principles rigorously
- Eliminate code duplication through abstraction and composition
- Use meaningful names that communicate intent without needing comments
- Keep methods focused (single responsibility) and concise (<20 lines ideal)

**Rationale**: Elegant code reduces cognitive load, accelerates onboarding, minimizes bugs, and enables confident refactoring. It reflects craftsmanship and professionalism.

### II. Quality Excellence

All code MUST meet verifiable quality standards before merging.

**Non-Negotiable Rules**:
- Zero compiler warnings allowed in production builds
- Static analysis tools MUST pass (Roslyn analyzers, StyleCop, SonarLint)
- Code coverage MUST be ≥80% for new features (measured by line coverage)
- All code MUST follow consistent formatting (EditorConfig enforced)
- Dependency injection MUST be used for all external dependencies
- FluentResults or similar MUST be used for domain validation (no exceptions for business rule violations)
- XML documentation comments REQUIRED for all public APIs
- Cyclomatic complexity MUST NOT exceed 10 per method

**Rationale**: Quality gates prevent technical debt accumulation, ensure maintainability, and establish professional standards that compound over time.

### III. Testing Standards (NON-NEGOTIABLE)

Test-Driven Development is mandatory for all domain and application logic.

**Non-Negotiable Rules**:
- **TDD Workflow STRICTLY ENFORCED**: Write test → Verify test fails → Implement minimum code → Verify test passes → Refactor
- Unit tests REQUIRED for all domain entities, value objects, and use case interactors
- Integration tests REQUIRED for repository implementations and external service integrations
- Contract tests REQUIRED for all API endpoints and message contracts
- Each test MUST have exactly ONE assertion (single logical concept)
- Tests MUST be isolated (no shared state, no test interdependencies)
- Test naming convention: `MethodName_Scenario_ExpectedBehavior`
- Use Moq for mocking, FluentAssertions for assertions, xUnit as test framework
- Tests MUST run in <5 seconds for unit tests, <30 seconds for integration tests

**Rationale**: TDD ensures requirements are understood before implementation, provides living documentation, enables confident refactoring, and catches regressions immediately. Non-negotiable because untested code is unverifiable code.

### IV. User Experience

Every feature MUST deliver intuitive, delightful user value.

**Non-Negotiable Rules**:
- User stories MUST be independently testable and deliverable (vertical slices)
- User stories MUST be prioritized (P1, P2, P3) to enable MVP-first delivery
- Acceptance criteria MUST be written in Given-When-Then format
- Error messages MUST be actionable and user-friendly (no stack traces to end users)
- API responses MUST follow consistent patterns (standardized error formats)
- Performance budgets MUST be defined upfront (e.g., <200ms p95 for API calls)
- Accessibility standards MUST be met (WCAG 2.1 Level AA for web UIs)
- User validation REQUIRED before any implementation begins

**Rationale**: Technology exists to serve users. Features that don't deliver clear user value or are difficult to use represent wasted effort. UX-first thinking ensures we build the right thing, the right way.

### V. Resiliency

Systems MUST gracefully handle failures and recover automatically.

**Non-Negotiable Rules**:
- All external service calls MUST implement retry logic with exponential backoff
- Circuit breaker pattern REQUIRED for remote service dependencies
- Health check endpoints REQUIRED for all services
- Structured logging REQUIRED (use Serilog or similar) with correlation IDs
- All operations MUST have defined timeouts (no indefinite waits)
- Transient failures MUST be distinguished from permanent failures
- Database operations MUST use connection pooling and proper disposal patterns
- Graceful degradation REQUIRED when non-critical dependencies fail
- Observability REQUIRED: logs, metrics, and distributed tracing for all services

**Rationale**: Production systems fail. Resilient systems acknowledge this reality and design for recovery, visibility, and continuous operation under partial failure conditions.

## Development Standards

**Clean Architecture Compliance**:
- Core (Domain + Application) MUST NOT reference Infrastructure or Presentation
- Infrastructure MUST implement interfaces defined in Core
- Bootstrapper project manages dependency injection (no presentation-layer types)
- Use case interactors follow the Boundary pattern (request → interactor → boundary → presenter)

**Technology Stack**:
- Language: C# 10+ with latest language features
- Framework: .NET 6+ (LTS versions preferred)
- Web: ASP.NET Core Minimal APIs
- Testing: xUnit + Moq + FluentAssertions
- ORM: Entity Framework Core (when databases required)
- Validation: FluentResults for domain, FluentValidation for DTOs

**Version Control**:
- Feature branches MUST follow pattern: `###-feature-name`
- Commits MUST follow Conventional Commits specification
- PRs MUST include updated tests and documentation
- No direct commits to main branch

## Quality Assurance

**Pre-Merge Requirements**:
- All tests passing (unit + integration + contract)
- Code coverage ≥80%
- Static analysis passing (zero warnings)
- Documentation updated (README, XML comments, specs)
- Constitution compliance verified
- Peer review approved

**Continuous Integration**:
- Automated tests run on every PR
- Build failures block merging
- Coverage reports published
- Security scanning enabled (Dependabot, CodeQL)

**Performance Validation**:
- Performance budgets validated for each user story
- Load testing REQUIRED for APIs expecting >100 concurrent users
- Database query performance profiled (no N+1 queries)

## Governance

This constitution supersedes all other development practices and guidelines. All code reviews, pull requests, and architectural decisions MUST verify compliance with these principles.

**Amendment Process**:
1. Proposed changes MUST be documented with rationale
2. Team consensus REQUIRED for amendments
3. Version bump follows semantic versioning:
   - MAJOR: Backward-incompatible principle changes or removals
   - MINOR: New principles added or material expansions
   - PATCH: Clarifications, wording improvements, non-semantic changes
4. Migration plan REQUIRED for breaking changes
5. All dependent templates and documentation MUST be updated

**Complexity Justification**:
Any violation of these principles MUST be explicitly justified in writing, documented in the implementation plan's "Complexity Tracking" section, and approved by the team.

**Runtime Guidance**:
Refer to `.github/chatmodes/dotnet-cleanarchitecture.chatmode.md` for concrete implementation patterns, code examples, and project setup procedures.

**Version**: 1.0.0 | **Ratified**: 2025-10-10 | **Last Amended**: 2025-10-10