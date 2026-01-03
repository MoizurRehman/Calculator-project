# Implementation Plan: Basic Calculator Operations

**Branch**: `1-calculator-operations` | **Date**: 2026-01-03 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/1-calculator-operations/spec.md`

## Summary

Implement four basic arithmetic operations (addition, subtraction, multiplication, division) as pure functions with comprehensive type hints, docstrings, and 100% test coverage. This is a library implementation using a functional programming approach with Python 3.12+ features, following strict TDD methodology.

**Technical Approach**: Simple, functional design with standalone pure functions. No classes, no state, no external dependencies. Functions accept two numeric inputs and return a single numeric result. All operations use Python's built-in arithmetic operators with standard IEEE 754 floating-point behavior.

## Technical Context

**Language/Version**: Python 3.12+
**Primary Dependencies**: None (stdlib only for implementation); pytest, mypy for development
**Storage**: N/A (stateless functions)
**Testing**: pytest with 100% coverage requirement
**Target Platform**: Python 3.12+ compatible environments
**Project Type**: Single library project
**Performance Goals**: Standard arithmetic performance (microseconds per operation)
**Constraints**:
- Pure functions only (no side effects)
- IEEE 754 floating-point arithmetic
- 100 character line length limit
- 100% test coverage
**Scale/Scope**: 4 functions, ~40-50 lines of implementation code, ~200-300 lines of test code

## Constitution Check

*GATE: Must pass before implementation. Re-check during code review.*

### ✅ Constitutional Compliance

| Principle | Requirement | Plan Compliance |
|-----------|-------------|-----------------|
| **I. Test-First Development** | TDD mandatory, Red-Green-Refactor | ✅ Plan specifies TDD workflow; tests written before implementation |
| **II. Type Safety** | Python 3.12+ type hints required | ✅ All functions use `int \| float` parameter types, `float` return type |
| **III. Code Quality - Type Hints** | All functions must have type hints | ✅ Specified in function signatures |
| **III. Code Quality - Docstrings** | All functions must have docstrings | ✅ Specified for each function |
| **III. Code Quality - Naming** | `lowercase_with_underscores` | ✅ Functions: `add`, `subtract`, `multiply`, `divide` |
| **III. Code Quality - Line Length** | Lines under 100 characters | ✅ Simple functions will comply |
| **III. Code Quality - Constants** | No magic numbers | ✅ No constants needed (pure arithmetic) |
| **IV. Decision Documentation** | ADRs for significant decisions | ✅ Division by zero handling documented below |
| **V. OOP Best Practices** | Single responsibility, SOLID | ✅ Each function has single responsibility |
| **V. Dataclasses** | Required for data structures | N/A (no data structures, only functions) |
| **VI. Version Control** | All code in Git | ✅ Feature branch workflow |

**Quality Gates**:
- ✅ pytest tests pass (100%)
- ✅ mypy type checking passes (zero errors)
- ✅ Code coverage ≥ 100% (target)
- ✅ Linting passes (ruff/flake8)
- ✅ No security vulnerabilities (N/A for pure math functions)

**Complexity Justification**: None required - simple functional design aligns with constitution.

## Project Structure

### Documentation (this feature)

```text
specs/1-calculator-operations/
├── plan.md              # This file
├── spec.md              # Feature specification
├── data-model.md        # Data model (function signatures)
├── quickstart.md        # Usage examples and testing guide
├── contracts/           # API contracts
│   └── operations.md    # Function signatures and contracts
└── checklists/
    └── requirements.md  # Specification quality checklist
```

### Source Code (repository root)

```text
src/
└── calculator/
    ├── __init__.py      # Package initialization, exports public API
    └── operations.py    # Core arithmetic functions

tests/
└── unit/
    └── calculator/
        ├── __init__.py
        └── test_operations.py  # Unit tests for all operations

pyproject.toml           # Project configuration, dependencies
pytest.ini               # Pytest configuration
mypy.ini                 # Type checker configuration
.gitignore              # Git ignore rules
README.md               # Project documentation
```

**Structure Decision**: Single project structure (Option 1 from template). This is a simple library with no frontend, backend, or mobile components. All code lives in `src/calculator/` with tests mirroring the structure in `tests/unit/calculator/`. This follows the constitution's project structure requirements.

## Architecture Design

### Design Philosophy

**Functional Programming Approach**: This implementation uses pure functions rather than classes because:
1. Operations are stateless transformations (input → output)
2. No data to encapsulate or behavior to model
3. Functions are simpler, more testable, and align with mathematical operations
4. Follows KISS principle from constitution

### Module Organization

**`src/calculator/operations.py`** - Core arithmetic operations
- `add(a, b)` - Addition
- `subtract(a, b)` - Subtraction
- `multiply(a, b)` - Multiplication
- `divide(a, b)` - Division

**`src/calculator/__init__.py`** - Public API
- Re-exports all operation functions
- Defines `__all__` for explicit public interface

### Error Handling Strategy

**Division by Zero**:
- **Decision**: Raise `ZeroDivisionError` (standard Python exception)
- **Rationale**:
  - Most Pythonic and explicit
  - Aligns with Python's built-in `/` operator behavior
  - Forces calling code to handle edge case consciously
  - Clear error messages
- **Alternatives Considered**:
  - Return `float('inf')`: Silent failures, unexpected propagation
  - Return `None`: Complicates type hints, requires null checks
- **Implementation**: Use Python's built-in division operator (automatically raises exception)

**Invalid Input Types**:
- **Decision**: Rely on type hints; let Python raise `TypeError` naturally
- **Rationale**: Type hints + mypy catch at development time; runtime errors are Python's responsibility
- **No explicit validation needed**: Functions expect `int | float`, Python handles the rest

**Floating-Point Edge Cases**:
- **Decision**: Accept standard IEEE 754 behavior
- **Rationale**: Spec assumption line 132 states "Standard IEEE 754 floating-point arithmetic limitations are acceptable"
- **Behavior**:
  - Overflow → `inf` or `-inf`
  - Underflow → `0.0`
  - Precision errors → accepted (e.g., `0.1 + 0.2 = 0.30000000000000004`)
  - Special values (`inf`, `NaN`) → follow IEEE 754 rules

### Return Type Strategy

**Decision**: All operations return `float`

**Rationale**:
1. Consistency: All functions have same return type signature
2. Division naturally returns float (e.g., `5 / 2 = 2.5`)
3. Simplifies type hints: `-> float` instead of `-> int | float`
4. Avoids type inconsistency edge cases

**Implementation**:
- Accept parameters as `int | float` (maximum flexibility)
- Return `float` always (Python's arithmetic operators handle conversion)
- Examples:
  - `add(2, 3)` → `5.0` (not `5`)
  - `divide(6, 3)` → `2.0` (not `2`)

## Key Decisions and Tradeoffs

### Decision 1: Functional vs Object-Oriented Design

| Option | Pros | Cons | Choice |
|--------|------|------|--------|
| **Pure functions** | Simple, testable, stateless, mathematical | No encapsulation, less extensible | ✅ **CHOSEN** |
| Class-based (e.g., `Calculator` class) | Encapsulation, extensible, OOP patterns | Over-engineered for simple operations | ❌ Rejected |
| Dataclass with methods | Meets constitution dataclass requirement | No data to model, artificial complexity | ❌ Rejected |

**Justification**: Constitution principle V requires dataclasses for data structures, but this feature has no data structures—only pure transformations. Functions are the simplest correct design (KISS principle).

### Decision 2: Type Hints - Union Syntax

| Option | Pros | Cons | Choice |
|--------|------|------|--------|
| **Python 3.12+ `\|` syntax** | Modern, concise, readable | Requires Python 3.12+ | ✅ **CHOSEN** |
| `typing.Union[int, float]` | Works with older Python | Verbose, outdated | ❌ Rejected |
| Accept `float` only | Simplest type hint | Forces users to cast ints | ❌ Rejected |

**Justification**: User specified "Python 3.12+ type hints with | union syntax". Constitution requires Python 3.12+, so no compatibility concerns.

**Example**: `def add(a: int | float, b: int | float) -> float:`

### Decision 3: Return Type Consistency

| Option | Pros | Cons | Choice |
|--------|------|------|--------|
| **Always return `float`** | Consistent, matches division, simple type hints | `add(2, 3)` returns `5.0` not `5` | ✅ **CHOSEN** |
| Return `int` when exact | More "natural" results | Complex logic, `-> int \| float` type hints | ❌ Rejected |
| Match input types | Preserves types | Very complex, unexpected behavior | ❌ Rejected |

**Justification**: Consistency and simplicity outweigh "naturalness" of integer results.

### Decision 4: Division by Zero Handling

| Option | Pros | Cons | Choice |
|--------|------|------|--------|
| **Raise `ZeroDivisionError`** | Explicit, Pythonic, forces handling | Requires try/except | ✅ **CHOSEN** |
| Return `inf` | Matches IEEE 754, calculations continue | Silent failure, propagates errors | ❌ Rejected |
| Return `None` | Clear error indicator | Complicates types, requires null checks | ❌ Rejected |

**Justification**: Python's `/` operator already raises this exception. Explicit errors are better than silent failures (Zen of Python: "Errors should never pass silently").

**ADR Recommendation**: This decision may warrant an Architecture Decision Record (ADR) as it:
- Has long-term consequences (API contract)
- Involves multiple viable alternatives
- Affects error handling patterns across the codebase

User should run `/sp.adr division-by-zero-handling` after reviewing this plan.

### Decision 5: Test Organization Strategy

| Option | Pros | Cons | Choice |
|--------|------|------|--------|
| **One test file per module** | Simple, mirrors source structure | Large test file | ✅ **CHOSEN** |
| One test file per function | Fine-grained, modular | 4 test files for 4 functions (overkill) | ❌ Rejected |
| Single test file for all | Simplest | Doesn't scale, poor organization | ❌ Rejected |

**Justification**: `test_operations.py` mirrors `operations.py`. With only 4 functions and ~6 tests each (~24 tests total), one file is manageable and follows pytest conventions.

## Data Model

See [data-model.md](./data-model.md) for complete function signatures and type definitions.

**Summary**:

```python
# All functions accept two numbers and return a float
def add(a: int | float, b: int | float) -> float:
    """Add two numbers and return the sum."""

def subtract(a: int | float, b: int | float) -> float:
    """Subtract b from a and return the difference."""

def multiply(a: int | float, b: int | float) -> float:
    """Multiply two numbers and return the product."""

def divide(a: int | float, b: int | float) -> float:
    """Divide a by b and return the quotient.

    Raises:
        ZeroDivisionError: If b is zero.
    """
```

**Type Aliases** (if needed for clarity):
```python
Number = int | float  # Considered but decided against (adds complexity for minimal benefit)
```

## Interface Contracts

See [contracts/operations.md](./contracts/operations.md) for detailed API contracts.

**Public API** (exported from `src/calculator/__init__.py`):
- `add(a, b) -> float`
- `subtract(a, b) -> float`
- `multiply(a, b) -> float`
- `divide(a, b) -> float`

**Contracts**:
1. All functions are pure (no side effects, deterministic)
2. All functions accept `int | float` parameters
3. All functions return `float` type
4. Division raises `ZeroDivisionError` if divisor is zero
5. All other operations succeed for any valid numeric input
6. IEEE 754 floating-point behavior applies (overflow, underflow, precision limits)

## Testing Strategy

### Test-Driven Development Workflow

**Red-Green-Refactor Cycle** (per constitution principle I):

1. **RED**: Write failing test for acceptance scenario
2. **GREEN**: Write minimal code to pass the test
3. **REFACTOR**: Clean up while keeping tests passing
4. Repeat for each acceptance scenario

**Implementation Order** (by user story priority):
1. User Story 1 (P1): Addition - 6 tests
2. User Story 2 (P2): Subtraction - 6 tests
3. User Story 3 (P3): Multiplication - 6 tests
4. User Story 4 (P4): Division - 8 tests (7 acceptance + 1 exception test)

### Unit Tests

**File**: `tests/unit/calculator/test_operations.py`

**Test Structure** (one test class per function):
```python
class TestAdd:
    """Test suite for add() function."""

    def test_add_positive_integers(self):
        """Test adding two positive integers."""
        assert add(2, 3) == 5.0

    # ... 5 more tests per acceptance scenarios

class TestSubtract:
    """Test suite for subtract() function."""
    # 6 tests

class TestMultiply:
    """Test suite for multiply() function."""
    # 6 tests

class TestDivide:
    """Test suite for divide() function."""
    # 7 acceptance + 1 exception test

    def test_divide_by_zero_raises_exception(self):
        """Test that dividing by zero raises ZeroDivisionError."""
        with pytest.raises(ZeroDivisionError):
            divide(10, 0)
```

**Coverage Goal**: 100% line and branch coverage
- Every function exercised
- Every code path tested (including exception path for divide)
- Edge cases: zero, negative, decimals, special values

### Test Matrix (Acceptance Scenarios → Test Cases)

**Addition** (6 tests):
1. Two positive integers: `add(2, 3) == 5.0`
2. Two positive decimals: `add(1.5, 2.3) == 3.8`
3. Positive + negative: `add(5, -3) == 2.0`
4. Two negatives: `add(-2, -3) == -5.0`
5. One operand zero: `add(5, 0) == 5.0`
6. Both operands zero: `add(0, 0) == 0.0`

**Subtraction** (6 tests):
1. Two positive integers: `subtract(5, 3) == 2.0`
2. Two positive decimals: `subtract(5.5, 2.3) == 3.2`
3. Larger - smaller: `subtract(10, 3) == 7.0`
4. Smaller - larger: `subtract(3, 10) == -7.0`
5. Subtract zero: `subtract(5, 0) == 5.0`
6. Identical numbers: `subtract(5, 5) == 0.0`

**Multiplication** (6 tests):
1. Two positive integers: `multiply(4, 5) == 20.0`
2. Two positive decimals: `multiply(2.5, 4.0) == 10.0`
3. Positive * negative: `multiply(3, -4) == -12.0`
4. Two negatives: `multiply(-3, -4) == 12.0`
5. Multiply by zero: `multiply(5, 0) == 0.0`
6. Multiply by one: `multiply(5, 1) == 5.0`

**Division** (8 tests):
1. Exact division: `divide(6, 3) == 2.0`
2. Division with remainder: `divide(7, 2) == 3.5`
3. Two decimals: `divide(7.5, 2.5) == 3.0`
4. Positive / negative: `divide(10, -2) == -5.0`
5. Two negatives: `divide(-10, -2) == 5.0`
6. Divide by one: `divide(7, 1) == 7.0`
7. Zero divided by number: `divide(0, 5) == 0.0`
8. **Divide by zero exception**: `divide(10, 0)` raises `ZeroDivisionError`

**Total**: 26 unit tests (6 + 6 + 6 + 8)

### Integration Tests

**Not Required**: All functions are independent pure functions with no interactions. Unit tests provide complete coverage.

**If future operations depend on these**: Integration tests would verify composition (e.g., `add(multiply(2, 3), 4)`), but that's out of scope for this feature.

### Quality Verification

**Automated Checks** (run before commit):
```bash
# Type checking
mypy src/

# Tests with coverage
pytest --cov=src/calculator --cov-report=term-missing --cov-report=html

# Linting
ruff check src/ tests/

# Format checking
ruff format --check src/ tests/
```

**Coverage Report Must Show**:
- 100% line coverage for `src/calculator/operations.py`
- 100% branch coverage (if/else for division exception)
- No missing lines in coverage report

## Implementation Phases

### Phase 0: Project Setup
- Create directory structure (`src/calculator/`, `tests/unit/calculator/`)
- Initialize `pyproject.toml` with pytest, mypy dependencies
- Configure `pytest.ini` and `mypy.ini`
- Create empty `__init__.py` files

### Phase 1: Addition (P1) - TDD Cycle
1. Write 6 tests for addition (all failing)
2. Implement `add()` function
3. Verify all addition tests pass
4. Refactor if needed
5. Run coverage check (expect ~25% total coverage)

### Phase 2: Subtraction (P2) - TDD Cycle
1. Write 6 tests for subtraction (all failing)
2. Implement `subtract()` function
3. Verify all subtraction tests pass
4. Refactor if needed
5. Run coverage check (expect ~50% total coverage)

### Phase 3: Multiplication (P3) - TDD Cycle
1. Write 6 tests for multiplication (all failing)
2. Implement `multiply()` function
3. Verify all multiplication tests pass
4. Refactor if needed
5. Run coverage check (expect ~75% total coverage)

### Phase 4: Division (P4) - TDD Cycle
1. Write 8 tests for division (all failing, including exception test)
2. Implement `divide()` function
3. Verify all division tests pass
4. Refactor if needed
5. Run coverage check (expect 100% coverage)

### Phase 5: Finalization
1. Update `__init__.py` to export all functions
2. Run full test suite
3. Run mypy type checking
4. Run linting/formatting
5. Generate final coverage report
6. Create usage examples in `quickstart.md`

## Quickstart Guide

See [quickstart.md](./quickstart.md) for:
- Installation instructions
- Basic usage examples
- Running tests
- Type checking
- Development workflow

**Preview**:
```python
from calculator import add, subtract, multiply, divide

# Basic usage
result = add(2, 3)          # 5.0
result = subtract(10, 4)    # 6.0
result = multiply(3, 7)     # 21.0
result = divide(15, 3)      # 5.0

# Error handling
try:
    result = divide(10, 0)
except ZeroDivisionError as e:
    print(f"Cannot divide by zero: {e}")
```

## Dependencies

**Runtime**: None (Python 3.12+ stdlib only)

**Development**:
- `pytest` >= 8.0 - Testing framework
- `pytest-cov` >= 4.1 - Coverage reporting
- `mypy` >= 1.8 - Type checking
- `ruff` >= 0.2 - Linting and formatting

**Justification**: Minimal dependencies align with constitution principle of simplicity. No external runtime dependencies reduce complexity and security surface.

## Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Floating-point precision errors | Low | High | Accept IEEE 754 behavior; document in docstrings |
| Type hint compatibility issues | Medium | Low | Require Python 3.12+; mypy verification |
| Incomplete test coverage | High | Low | Automated coverage checks; 100% requirement |
| Missing edge cases | Medium | Low | Systematic test matrix from acceptance scenarios |

## Success Metrics (from spec)

- ✅ SC-001: All operations mathematically correct (verified by tests)
- ✅ SC-002: 100% test coverage (automated verification)
- ✅ SC-003: mypy passes with zero errors (gate before commit)
- ✅ SC-004: Type hints complete (verified by mypy)
- ✅ SC-005: Docstrings complete (manual + automated checks)
- ✅ SC-006: Constitution compliance (this plan validates alignment)
- ✅ SC-007: Edge cases handled (test matrix covers all scenarios)
- ✅ SC-008: Test suite passes 100% (automated verification)

## Next Steps

1. **Review this plan** for completeness and alignment with requirements
2. **Create supporting documents**:
   - `data-model.md` - Detailed function signatures
   - `contracts/operations.md` - API contracts
   - `quickstart.md` - Usage guide and examples
3. **Run `/sp.tasks`** to generate implementation task list
4. **Consider ADR**: Run `/sp.adr division-by-zero-handling` to document division by zero decision
5. **Begin TDD implementation** following Phase 1-5 workflow
