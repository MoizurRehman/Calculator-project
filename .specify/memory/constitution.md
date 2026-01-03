<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.0
Rationale: Material expansion of Code Quality and Readability principle (Principle III) with specific,
enforceable standards for type hints, docstrings, naming conventions, line length, and constants.

Modified principles:
  - III. Code Quality and Readability → Enhanced with specific requirements:
    * Type hints mandatory on all function parameters and return types
    * Docstrings mandatory for all functions
    * PEP 8 naming conventions (lowercase_with_underscores)
    * 100 character line length limit
    * Named constants required (no magic numbers)

Added sections: None
Removed sections: None

Templates requiring updates:
  ✅ .specify/templates/plan-template.md - No changes needed (references constitution generally)
  ✅ .specify/templates/spec-template.md - No changes needed (aligns with enhanced standards)
  ✅ .specify/templates/tasks-template.md - No changes needed (enhanced quality standards apply to all tasks)

Follow-up TODOs: None
-->

# Calculator Project Constitution

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)

Test-Driven Development (TDD) is mandatory for all code:
- Tests MUST be written before implementation code
- Red-Green-Refactor cycle MUST be strictly followed:
  1. Write failing test (Red)
  2. Write minimal code to pass test (Green)
  3. Refactor while keeping tests passing (Refactor)
- No code may be merged without corresponding tests
- All tests MUST pass before code review or merge

**Rationale**: TDD ensures code correctness from the start, drives better design through testability requirements, provides living documentation, and enables fearless refactoring.

### II. Type Safety

Strong typing MUST be enforced throughout the codebase:
- Python 3.12+ type hints are REQUIRED for all functions, methods, and class attributes
- Type annotations MUST be complete (no partial typing)
- Type checkers (mypy or similar) MUST be configured and pass without errors
- Generic types MUST be properly annotated (List[str], Dict[str, int], etc.)

**Rationale**: Type hints catch bugs at development time, improve IDE support, serve as inline documentation, and make code more maintainable and refactorable.

### III. Code Quality and Readability

Code MUST prioritize clarity and maintainability with the following enforceable standards:

**Type Hints (REQUIRED)**:
- All functions MUST include type hints on parameters and return types
- Example: `def add(a: float, b: float) -> float:`
- Generic types MUST be properly specified (List[str], Dict[str, int], Optional[int], etc.)

**Documentation (REQUIRED)**:
- All functions MUST include docstrings explaining what they do
- Example: `"""Add two numbers and return the sum."""`
- Complex functions SHOULD include parameter and return value documentation
- Complex logic MUST include explanatory inline comments

**Naming Conventions (REQUIRED)**:
- Follow PEP 8 naming conventions strictly:
  - Functions and variables: `lowercase_with_underscores`
  - Classes: `CapitalizedWords` (PascalCase)
  - Constants: `UPPERCASE_WITH_UNDERSCORES`
- Names MUST be descriptive and reveal intent
- Avoid single-letter names except for standard iterators (i, j, k) and mathematical operations (x, y)

**Code Formatting (REQUIRED)**:
- Lines MUST be under 100 characters
- Code MUST follow PEP 8 style guidelines
- Use consistent indentation (4 spaces per level)
- Functions SHOULD be small and focused on a single responsibility

**Constants and Magic Values (REQUIRED)**:
- No magic numbers or strings; use named constants
- Bad: `if x > 10:`
- Good: `MAX_POWER_EXPONENT = 10` then `if x > MAX_POWER_EXPONENT:`
- Configuration values MUST be defined as module-level constants

**Organization**:
- Code MUST be clean, well-organized, and self-documenting
- Related functionality SHOULD be grouped together
- Imports MUST be organized: standard library, third-party, local (per PEP 8)

**Rationale**: Explicit, enforceable standards eliminate ambiguity in code reviews, ensure consistency across the codebase, reduce bugs through self-documentation, speed up onboarding, and decrease maintenance costs.

### IV. Decision Documentation

Architecturally significant decisions MUST be documented:
- Architecture Decision Records (ADRs) MUST be created for decisions that:
  - Have long-term consequences (frameworks, data models, APIs, security patterns, platform choices)
  - Involve multiple viable alternatives with significant tradeoffs
  - Are cross-cutting and influence system design
- ADRs MUST document: context, decision, alternatives considered, rationale, and consequences
- ADRs are created via `/sp.adr` command after user consent

**Rationale**: Documenting decisions preserves institutional knowledge, prevents revisiting settled questions, helps new team members understand why choices were made, and provides audit trails for compliance.

### V. Object-Oriented Best Practices

Code MUST follow established OOP principles:
- **SOLID Principles**:
  - Single Responsibility: Each class has one reason to change
  - Open/Closed: Open for extension, closed for modification
  - Liskov Substitution: Subtypes must be substitutable for base types
  - Interface Segregation: Many specific interfaces better than one general
  - Dependency Inversion: Depend on abstractions, not concretions
- **DRY (Don't Repeat Yourself)**: Eliminate code duplication through abstraction
- **KISS (Keep It Simple, Stupid)**: Favor simplicity over clever complexity
- Dataclasses MUST be used for data structures (leveraging @dataclass decorator)

**Rationale**: These principles create maintainable, flexible, and robust object-oriented designs that scale as requirements evolve.

### VI. Version Control

All project artifacts MUST be tracked in Git:
- All source code, tests, configuration, and documentation MUST be committed
- Commit messages MUST be clear and descriptive
- Commits SHOULD be atomic (one logical change per commit)
- Sensitive data (secrets, credentials, tokens) MUST NEVER be committed
- Environment-specific configuration MUST use .env files (gitignored)

**Rationale**: Version control provides history, enables collaboration, facilitates rollback, and serves as backup and deployment source.

## Technical Standards

### Language and Runtime
- **Python Version**: 3.12 or higher REQUIRED
- **Package Manager**: UV package manager REQUIRED for all dependency management
- **Virtual Environment**: MUST use UV-managed virtual environments

### Dependency Management
- All dependencies MUST be declared in project configuration (pyproject.toml or requirements.txt)
- Dependency versions SHOULD be pinned for reproducibility
- Unused dependencies MUST be removed promptly

### Project Structure
- Source code in `src/` directory
- Tests in `tests/` directory (mirroring src/ structure)
- Configuration files in project root
- Documentation in `docs/` or inline with code

## Quality Assurance

### Testing Requirements
- **Framework**: pytest REQUIRED for all testing
- **Test Coverage**: Minimum 80% code coverage REQUIRED
- **Test Types**:
  - Unit tests MUST cover individual functions and classes
  - Integration tests SHOULD cover component interactions
  - Contract tests SHOULD verify external interfaces
- All tests MUST pass before merge
- Coverage reports MUST be generated and reviewed

### Code Quality Gates
The following gates MUST pass before code review:
1. All tests pass (pytest)
2. Type checking passes (mypy or equivalent)
3. Code coverage meets 80% minimum threshold
4. Linting passes (ruff, flake8, or similar)
5. No security vulnerabilities detected

### Performance Standards
- Code SHOULD be performant for expected use cases
- Performance regressions MUST be justified and documented
- Optimization MUST NOT sacrifice readability without clear benefit

### Security Standards
- Input validation MUST be performed at system boundaries
- SQL injection, XSS, and other OWASP Top 10 vulnerabilities MUST be prevented
- Secrets MUST be stored in environment variables or secure vaults, never in code
- Dependencies MUST be regularly updated to patch security vulnerabilities

## Governance

### Constitution Authority
This Constitution supersedes all other development practices and guidelines. When conflicts arise, this document takes precedence.

### Amendment Process
Amendments to this Constitution require:
1. Documentation of proposed changes with rationale
2. Review and approval from project stakeholders
3. Version increment following semantic versioning:
   - MAJOR: Backward-incompatible principle removals or redefinitions
   - MINOR: New principle/section additions or material expansions
   - PATCH: Clarifications, wording fixes, non-semantic refinements
4. Update of dependent templates and documentation

### Compliance Review
- All pull requests MUST be reviewed for constitutional compliance
- Code reviews MUST verify adherence to all principles
- Violations MUST be corrected before merge
- Complexity or principle deviations MUST be justified in writing and approved

### Templates and Tooling
- `.specify/templates/` contains official templates aligned with this Constitution
- Templates MUST be kept in sync with constitutional principles
- Development tools and scripts SHOULD enforce constitutional requirements where possible

**Version**: 1.1.0 | **Ratified**: 2026-01-03 | **Last Amended**: 2026-01-03
