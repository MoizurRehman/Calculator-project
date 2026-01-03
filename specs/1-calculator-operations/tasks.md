# Tasks: Basic Calculator Operations

**Input**: Design documents from `/specs/1-calculator-operations/`
**Prerequisites**: plan.md (✅ complete), spec.md (✅ complete), data-model.md (✅ complete), contracts/operations.md (✅ complete)

**TDD Methodology**: RED → GREEN → REFACTOR cycle for each operation
**Organization**: Tasks grouped by user story (P1-P4) for independent implementation

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1=Addition, US2=Subtraction, US3=Multiplication, US4=Division)
- **Time Estimate**: Each task ≤ 2 hours
- Include exact file paths in descriptions

---

## Phase 0: Project Setup (Foundational Infrastructure)

**Purpose**: Initialize project structure, dependencies, and configuration
**Duration**: ~1-2 hours total
**Checkpoint**: Project ready for TDD implementation

- [ ] **T001** [P] Create directory structure: `src/calculator/`, `tests/unit/calculator/`
  - **Files**: Create directories
  - **Validation**: Verify directories exist
  - **Rollback**: `rm -rf src/ tests/`
  - **Time**: 5 minutes

- [ ] **T002** [P] Create empty `__init__.py` files for Python packages
  - **Files**: `src/calculator/__init__.py`, `tests/__init__.py`, `tests/unit/__init__.py`, `tests/unit/calculator/__init__.py`
  - **Validation**: Run `python -c "import calculator"` (should not error on missing module)
  - **Rollback**: Delete created files
  - **Time**: 5 minutes

- [ ] **T003** [P] Create `pyproject.toml` with project metadata and dependencies
  - **File**: `pyproject.toml`
  - **Content**: Project name, version 0.1.0, Python >=3.12, dev dependencies (pytest, pytest-cov, mypy, ruff)
  - **Validation**: `uv pip install -e ".[dev]"` succeeds
  - **Rollback**: `git checkout pyproject.toml`
  - **Time**: 15 minutes

- [ ] **T004** [P] Create `pytest.ini` configuration
  - **File**: `pytest.ini`
  - **Content**: testpaths, python_files/classes/functions patterns, addopts for coverage
  - **Validation**: `pytest --collect-only` succeeds (no tests yet, but config loads)
  - **Rollback**: `rm pytest.ini`
  - **Time**: 10 minutes

- [ ] **T005** [P] Create `mypy.ini` configuration
  - **File**: `mypy.ini`
  - **Content**: strict=True, python_version=3.12, disallow_untyped_defs=True
  - **Validation**: `mypy --version` succeeds
  - **Rollback**: `rm mypy.ini`
  - **Time**: 10 minutes

- [ ] **T006** [P] Create `.gitignore` for Python projects
  - **File**: `.gitignore`
  - **Content**: `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.coverage`, `htmlcov/`, `.mypy_cache/`, `.venv/`
  - **Validation**: Manual review
  - **Rollback**: `git checkout .gitignore`
  - **Time**: 5 minutes

- [ ] **T007** Install development dependencies
  - **Command**: `uv pip install pytest pytest-cov mypy ruff`
  - **Validation**: `pytest --version`, `mypy --version`, `ruff --version` all succeed
  - **Rollback**: `uv pip uninstall pytest pytest-cov mypy ruff`
  - **Dependencies**: Requires T003
  - **Time**: 10 minutes

- [ ] **T008** Verify setup with smoke test
  - **Command**: `pytest --collect-only && mypy src/ && ruff check src/`
  - **Validation**: All commands succeed (no tests/code yet, but tools work)
  - **Rollback**: N/A (read-only verification)
  - **Dependencies**: Requires T001-T007
  - **Time**: 5 minutes

**Checkpoint Phase 0**: Project infrastructure ready ✅
**Validation**: Run `pytest --version && mypy --version && ruff --version` - all succeed
**Next**: Begin User Story 1 (Addition) TDD cycle

---

## Phase 1: User Story 1 - Addition Operations (Priority: P1) 🎯 MVP

**Goal**: Implement add() function with 100% test coverage
**TDD Cycle**: RED (T010-T015) → GREEN (T016) → REFACTOR (T017)
**Duration**: ~1.5-2 hours
**Independent Test**: `pytest tests/unit/calculator/test_operations.py::TestAdd` passes

### RED Phase: Write Failing Tests First

> **CRITICAL**: ALL these tests MUST FAIL before implementing add() function

- [ ] **T010** [P] [US1-RED] Write test for adding two positive integers in `tests/unit/calculator/test_operations.py`
  - **Test**: `test_add_positive_integers` - `assert add(2, 3) == 5.0`
  - **File**: `tests/unit/calculator/test_operations.py` (create file, add TestAdd class)
  - **Validation**: `pytest tests/unit/calculator/test_operations.py::TestAdd::test_add_positive_integers` FAILS (add not defined)
  - **Rollback**: `git checkout tests/unit/calculator/test_operations.py`
  - **Time**: 15 minutes

- [ ] **T011** [P] [US1-RED] Write test for adding two positive decimals
  - **Test**: `test_add_positive_decimals` - `assert add(1.5, 2.3) == pytest.approx(3.8)`
  - **File**: `tests/unit/calculator/test_operations.py` (add to TestAdd class)
  - **Validation**: Test FAILS (add not defined)
  - **Rollback**: Remove test function
  - **Time**: 10 minutes

- [ ] **T012** [P] [US1-RED] Write test for adding positive and negative numbers
  - **Test**: `test_add_positive_and_negative` - `assert add(5, -3) == 2.0`
  - **File**: `tests/unit/calculator/test_operations.py`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T013** [P] [US1-RED] Write test for adding two negative numbers
  - **Test**: `test_add_two_negatives` - `assert add(-2, -3) == -5.0`
  - **File**: `tests/unit/calculator/test_operations.py`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T014** [P] [US1-RED] Write test for adding number with zero
  - **Test**: `test_add_with_zero` - `assert add(5, 0) == 5.0`
  - **File**: `tests/unit/calculator/test_operations.py`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T015** [P] [US1-RED] Write test for adding zero and zero
  - **Test**: `test_add_zero_and_zero` - `assert add(0, 0) == 0.0`
  - **File**: `tests/unit/calculator/test_operations.py`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

**Checkpoint RED Phase**: Run `pytest tests/unit/calculator/test_operations.py::TestAdd -v`
**Expected**: 6 tests, 6 FAILED ❌ (all tests fail because add() doesn't exist yet)

### GREEN Phase: Implement Minimal Code to Pass Tests

- [ ] **T016** [US1-GREEN] Implement `add()` function in `src/calculator/operations.py`
  - **File**: `src/calculator/operations.py` (create file)
  - **Code**:
    ```python
    def add(a: int | float, b: int | float) -> float:
        """Add two numbers and return the sum.

        Args:
            a: First number
            b: Second number

        Returns:
            The sum of a and b as a float

        Examples:
            >>> add(2, 3)
            5.0
        """
        return float(a + b)
    ```
  - **Validation**: `pytest tests/unit/calculator/test_operations.py::TestAdd -v` - ALL 6 tests PASS ✅
  - **Type check**: `mypy src/calculator/operations.py` - PASS ✅
  - **Rollback**: `git checkout src/calculator/operations.py`
  - **Dependencies**: Requires T010-T015 (tests must exist first)
  - **Time**: 20 minutes

**Checkpoint GREEN Phase**: Run `pytest tests/unit/calculator/test_operations.py::TestAdd`
**Expected**: 6 tests, 6 PASSED ✅

### REFACTOR Phase: Clean Up Code

- [ ] **T017** [US1-REFACTOR] Refactor add() and tests if needed, verify type hints and docstring
  - **Actions**:
    - Review code for PEP 8 compliance (line length, naming)
    - Ensure docstring is complete and clear
    - Verify type hints are correct
    - Run linter: `ruff check src/calculator/operations.py tests/unit/calculator/test_operations.py`
    - Run formatter: `ruff format src/calculator/ tests/unit/calculator/`
  - **Validation**: Tests still pass, mypy passes, ruff passes
  - **Rollback**: `git diff` then `git checkout` if issues
  - **Dependencies**: Requires T016
  - **Time**: 15 minutes

- [ ] **T018** [US1] Run coverage check for addition
  - **Command**: `pytest --cov=src/calculator --cov-report=term-missing tests/unit/calculator/test_operations.py::TestAdd`
  - **Validation**: Coverage for operations.py shows ~25% (1 of 4 functions)
  - **Expected**: `add` function at 100% coverage
  - **Rollback**: N/A (read-only check)
  - **Dependencies**: Requires T017
  - **Time**: 5 minutes

**Checkpoint User Story 1 Complete**: Addition fully implemented and tested ✅
**Validation**: `pytest tests/unit/calculator/test_operations.py::TestAdd --cov=src/calculator` → 6/6 tests pass, add() at 100% coverage
**Deliverable**: Working add() function
**Commit Point**: `git add . && git commit -m "feat(calculator): implement add() with full test coverage"`

---

## Phase 2: User Story 2 - Subtraction Operations (Priority: P2)

**Goal**: Implement subtract() function with 100% test coverage
**TDD Cycle**: RED (T020-T025) → GREEN (T026) → REFACTOR (T027)
**Duration**: ~1.5 hours
**Independent Test**: `pytest tests/unit/calculator/test_operations.py::TestSubtract` passes

### RED Phase: Write Failing Tests First

- [ ] **T020** [P] [US2-RED] Write test for subtracting two positive integers
  - **Test**: `test_subtract_positive_integers` - `assert subtract(5, 3) == 2.0`
  - **File**: `tests/unit/calculator/test_operations.py` (add TestSubtract class)
  - **Validation**: Test FAILS (subtract not defined)
  - **Time**: 10 minutes

- [ ] **T021** [P] [US2-RED] Write test for subtracting two positive decimals
  - **Test**: `test_subtract_positive_decimals` - `assert subtract(5.5, 2.3) == pytest.approx(3.2)`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T022** [P] [US2-RED] Write test for subtracting smaller from larger
  - **Test**: `test_subtract_larger_minus_smaller` - `assert subtract(10, 3) == 7.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T023** [P] [US2-RED] Write test for subtracting larger from smaller (negative result)
  - **Test**: `test_subtract_smaller_minus_larger` - `assert subtract(3, 10) == -7.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T024** [P] [US2-RED] Write test for subtracting zero
  - **Test**: `test_subtract_zero` - `assert subtract(5, 0) == 5.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T025** [P] [US2-RED] Write test for subtracting identical numbers
  - **Test**: `test_subtract_identical_numbers` - `assert subtract(5, 5) == 0.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

**Checkpoint RED Phase**: Run `pytest tests/unit/calculator/test_operations.py::TestSubtract -v`
**Expected**: 6 tests, 6 FAILED ❌

### GREEN Phase: Implement Minimal Code to Pass Tests

- [ ] **T026** [US2-GREEN] Implement `subtract()` function in `src/calculator/operations.py`
  - **File**: `src/calculator/operations.py`
  - **Code**:
    ```python
    def subtract(a: int | float, b: int | float) -> float:
        """Subtract b from a and return the difference.

        Args:
            a: Number to subtract from (minuend)
            b: Number to subtract (subtrahend)

        Returns:
            The difference (a - b) as a float
        """
        return float(a - b)
    ```
  - **Validation**: `pytest tests/unit/calculator/test_operations.py::TestSubtract` - ALL 6 tests PASS ✅
  - **Type check**: `mypy src/calculator/operations.py` - PASS ✅
  - **Time**: 15 minutes

**Checkpoint GREEN Phase**: All subtraction tests pass ✅

### REFACTOR Phase: Clean Up Code

- [ ] **T027** [US2-REFACTOR] Refactor subtract() and tests, run quality checks
  - **Actions**: Review, format, lint (same process as T017)
  - **Validation**: Tests pass, mypy passes, ruff passes
  - **Time**: 10 minutes

- [ ] **T028** [US2] Run coverage check for subtraction
  - **Command**: `pytest --cov=src/calculator --cov-report=term-missing`
  - **Validation**: Coverage for operations.py shows ~50% (2 of 4 functions), both at 100%
  - **Time**: 5 minutes

**Checkpoint User Story 2 Complete**: Subtraction fully implemented ✅
**Validation**: 12 tests pass (6 add + 6 subtract), ~50% total coverage
**Commit Point**: `git add . && git commit -m "feat(calculator): implement subtract() with full test coverage"`

---

## Phase 3: User Story 3 - Multiplication Operations (Priority: P3)

**Goal**: Implement multiply() function with 100% test coverage
**TDD Cycle**: RED (T030-T035) → GREEN (T036) → REFACTOR (T037)
**Duration**: ~1.5 hours

### RED Phase: Write Failing Tests First

- [ ] **T030** [P] [US3-RED] Write test for multiplying two positive integers
  - **Test**: `test_multiply_positive_integers` - `assert multiply(4, 5) == 20.0`
  - **File**: `tests/unit/calculator/test_operations.py` (add TestMultiply class)
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T031** [P] [US3-RED] Write test for multiplying two positive decimals
  - **Test**: `test_multiply_positive_decimals` - `assert multiply(2.5, 4.0) == 10.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T032** [P] [US3-RED] Write test for multiplying positive and negative
  - **Test**: `test_multiply_positive_and_negative` - `assert multiply(3, -4) == -12.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T033** [P] [US3-RED] Write test for multiplying two negatives
  - **Test**: `test_multiply_two_negatives` - `assert multiply(-3, -4) == 12.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T034** [P] [US3-RED] Write test for multiplying by zero
  - **Test**: `test_multiply_by_zero` - `assert multiply(5, 0) == 0.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T035** [P] [US3-RED] Write test for multiplying by one
  - **Test**: `test_multiply_by_one` - `assert multiply(5, 1) == 5.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

**Checkpoint RED Phase**: 6 multiplication tests FAIL ❌

### GREEN Phase: Implement Minimal Code to Pass Tests

- [ ] **T036** [US3-GREEN] Implement `multiply()` function in `src/calculator/operations.py`
  - **File**: `src/calculator/operations.py`
  - **Code**:
    ```python
    def multiply(a: int | float, b: int | float) -> float:
        """Multiply two numbers and return the product.

        Args:
            a: First factor
            b: Second factor

        Returns:
            The product of a and b as a float
        """
        return float(a * b)
    ```
  - **Validation**: All 6 multiplication tests PASS ✅
  - **Time**: 15 minutes

### REFACTOR Phase: Clean Up Code

- [ ] **T037** [US3-REFACTOR] Refactor multiply() and tests, run quality checks
  - **Actions**: Same refactor process
  - **Validation**: Tests pass, mypy passes, ruff passes
  - **Time**: 10 minutes

- [ ] **T038** [US3] Run coverage check for multiplication
  - **Validation**: Coverage ~75% (3 of 4 functions), all at 100%
  - **Time**: 5 minutes

**Checkpoint User Story 3 Complete**: Multiplication fully implemented ✅
**Validation**: 18 tests pass (6+6+6), ~75% coverage
**Commit Point**: `git add . && git commit -m "feat(calculator): implement multiply() with full test coverage"`

---

## Phase 4: User Story 4 - Division Operations (Priority: P4)

**Goal**: Implement divide() function with exception handling and 100% coverage
**TDD Cycle**: RED (T040-T047) → GREEN (T048) → REFACTOR (T049)
**Duration**: ~2 hours
**Special**: Includes exception test for division by zero

### RED Phase: Write Failing Tests First (8 tests total)

- [ ] **T040** [P] [US4-RED] Write test for exact division
  - **Test**: `test_divide_exact_division` - `assert divide(6, 3) == 2.0`
  - **File**: `tests/unit/calculator/test_operations.py` (add TestDivide class)
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T041** [P] [US4-RED] Write test for division with remainder
  - **Test**: `test_divide_with_remainder` - `assert divide(7, 2) == 3.5`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T042** [P] [US4-RED] Write test for dividing two decimals
  - **Test**: `test_divide_two_decimals` - `assert divide(7.5, 2.5) == 3.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T043** [P] [US4-RED] Write test for dividing positive by negative
  - **Test**: `test_divide_positive_by_negative` - `assert divide(10, -2) == -5.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T044** [P] [US4-RED] Write test for dividing two negatives
  - **Test**: `test_divide_two_negatives` - `assert divide(-10, -2) == 5.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T045** [P] [US4-RED] Write test for dividing by one
  - **Test**: `test_divide_by_one` - `assert divide(7, 1) == 7.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T046** [P] [US4-RED] Write test for dividing zero by number
  - **Test**: `test_divide_zero_by_number` - `assert divide(0, 5) == 0.0`
  - **Validation**: Test FAILS
  - **Time**: 10 minutes

- [ ] **T047** [P] [US4-RED] Write test for dividing by zero (exception test)
  - **Test**: `test_divide_by_zero_raises_exception`
  - **Code**:
    ```python
    def test_divide_by_zero_raises_exception(self):
        """Test that dividing by zero raises ZeroDivisionError."""
        with pytest.raises(ZeroDivisionError):
            divide(10, 0)
    ```
  - **Validation**: Test FAILS (divide not defined)
  - **Time**: 15 minutes

**Checkpoint RED Phase**: 8 division tests FAIL ❌

### GREEN Phase: Implement Minimal Code to Pass Tests

- [ ] **T048** [US4-GREEN] Implement `divide()` function in `src/calculator/operations.py`
  - **File**: `src/calculator/operations.py`
  - **Code**:
    ```python
    def divide(a: int | float, b: int | float) -> float:
        """Divide a by b and return the quotient.

        Args:
            a: Dividend (number to be divided)
            b: Divisor (number to divide by)

        Returns:
            The quotient (a / b) as a float

        Raises:
            ZeroDivisionError: If b is zero

        Examples:
            >>> divide(10, 2)
            5.0
            >>> divide(10, 0)
            Traceback (most recent call last):
                ...
            ZeroDivisionError: division by zero
        """
        return float(a / b)  # Python's / operator raises ZeroDivisionError automatically
    ```
  - **Validation**: All 8 division tests PASS ✅ (including exception test)
  - **Type check**: `mypy src/calculator/operations.py` - PASS ✅
  - **Time**: 20 minutes

**Checkpoint GREEN Phase**: All division tests pass ✅

### REFACTOR Phase: Clean Up Code

- [ ] **T049** [US4-REFACTOR] Refactor divide() and tests, run quality checks
  - **Actions**: Same refactor process
  - **Validation**: All tests pass, mypy passes, ruff passes
  - **Time**: 10 minutes

- [ ] **T050** [US4] Run coverage check for division
  - **Validation**: Coverage 100% (4 of 4 functions), all at 100% coverage
  - **Command**: `pytest --cov=src/calculator --cov-report=term-missing --cov-report=html`
  - **Expected**: 26/26 tests pass, 100% line coverage, 100% branch coverage
  - **Time**: 5 minutes

**Checkpoint User Story 4 Complete**: Division fully implemented ✅
**Validation**: 26 tests pass total (6+6+6+8), 100% coverage achieved! 🎉
**Commit Point**: `git add . && git commit -m "feat(calculator): implement divide() with exception handling and full coverage"`

---

## Phase 5: Public API and Finalization

**Purpose**: Export public API, final quality checks, documentation
**Duration**: ~1 hour

- [ ] **T051** Update `src/calculator/__init__.py` to export all functions
  - **File**: `src/calculator/__init__.py`
  - **Code**:
    ```python
    """Calculator operations library.

    Provides basic arithmetic operations (add, subtract, multiply, divide)
    as pure functions with full type hints and IEEE 754 floating-point behavior.
    """

    from calculator.operations import add, divide, multiply, subtract

    __all__ = ["add", "subtract", "multiply", "divide"]
    __version__ = "0.1.0"
    ```
  - **Validation**: `python -c "from calculator import add, subtract, multiply, divide; print(add(2,3))"` → `5.0`
  - **Dependencies**: Requires T016, T026, T036, T048
  - **Time**: 10 minutes

- [ ] **T052** Run complete test suite
  - **Command**: `pytest -v`
  - **Validation**: 26/26 tests PASS ✅
  - **Time**: 5 minutes

- [ ] **T053** Run type checking on all code
  - **Command**: `mypy src/ tests/`
  - **Validation**: Success: no issues found
  - **Time**: 5 minutes

- [ ] **T054** Run linting on all code
  - **Command**: `ruff check src/ tests/`
  - **Validation**: No violations
  - **Time**: 5 minutes

- [ ] **T055** Run formatting check
  - **Command**: `ruff format --check src/ tests/`
  - **Validation**: All files formatted correctly
  - **If fails**: `ruff format src/ tests/` to auto-format
  - **Time**: 5 minutes

- [ ] **T056** Generate final coverage report
  - **Command**: `pytest --cov=src/calculator --cov-report=term-missing --cov-report=html`
  - **Validation**: 100% coverage, generate HTML report in `htmlcov/`
  - **Review**: Open `htmlcov/index.html` to verify no missing lines
  - **Time**: 5 minutes

- [ ] **T057** Create README.md with usage examples
  - **File**: `README.md`
  - **Content**: Project description, installation, basic usage, testing, type checking
  - **Validation**: Manual review
  - **Time**: 15 minutes

- [ ] **T058** Final smoke test - all quality gates
  - **Command**:
    ```bash
    pytest --cov=src/calculator --cov-report=term-missing && \
    mypy src/ tests/ && \
    ruff check src/ tests/ && \
    ruff format --check src/ tests/
    ```
  - **Validation**: ALL gates pass ✅
  - **Time**: 5 minutes

**Checkpoint Phase 5 Complete**: Project fully implemented and validated ✅
**Final Commit**: `git add . && git commit -m "docs: add README and finalize public API"`

---

## Dependencies & Execution Order

### Phase Dependencies

```
Phase 0 (Setup)
    ↓
Phase 1 (Addition - US1)
    ↓ (can start after Phase 0)
Phase 2 (Subtraction - US2)
    ↓ (can start after Phase 0)
Phase 3 (Multiplication - US3)
    ↓ (can start after Phase 0)
Phase 4 (Division - US4)
    ↓ (can start after Phase 0)
Phase 5 (Finalization)
    ↑ (requires ALL user stories complete)
```

### TDD Cycle Dependencies (Within Each User Story)

```
RED Phase (Write Tests)
    ↓ (all tests MUST fail)
GREEN Phase (Implement)
    ↓ (all tests MUST pass)
REFACTOR Phase (Clean Up)
    ↓ (tests still pass)
Commit
```

### Parallel Opportunities

**Within RED Phase** (for each user story):
- All test-writing tasks marked [P] can be written in parallel
- Example: T010-T015 (all addition tests) can be written concurrently

**Across User Stories** (after Phase 0):
- Phase 1, 2, 3, 4 are independent and can run in parallel
- Different developers can implement different operations simultaneously
- Each operation has its own test class (TestAdd, TestSubtract, etc.)

**Sequential Requirements**:
- Within a user story: RED → GREEN → REFACTOR (strict order)
- Setup (Phase 0) must complete before any user story
- Finalization (Phase 5) must wait for all user stories

---

## Rollback Strategy

### File-Level Rollback
```bash
# Rollback specific file
git checkout <file-path>

# Rollback all changes
git checkout .
```

### Task-Level Rollback
Each task specifies rollback command:
- **Create file**: `rm <file>`
- **Modify file**: `git checkout <file>`
- **Install dependency**: `uv pip uninstall <package>`

### Phase-Level Rollback
```bash
# Rollback to last commit (before current phase)
git reset --hard HEAD

# Rollback to specific commit
git reset --hard <commit-hash>
```

### Test-Driven Rollback
If tests fail after implementation:
1. Review test failure output
2. Fix implementation OR fix test (if test was wrong)
3. Re-run tests
4. If stuck, rollback implementation: `git checkout src/calculator/operations.py`
5. Start GREEN phase again

---

## Quality Gates Checklist

**Before Committing Each User Story**:
- [ ] All tests for this story PASS
- [ ] Coverage for new function is 100%
- [ ] `mypy src/` passes with zero errors
- [ ] `ruff check src/ tests/` passes with zero violations
- [ ] `ruff format --check src/ tests/` passes
- [ ] Code follows constitution (type hints, docstrings, naming, line length)

**Before Final Commit (Phase 5)**:
- [ ] 26/26 tests PASS
- [ ] 100% total coverage
- [ ] mypy passes for all code
- [ ] ruff passes for all code
- [ ] README.md complete
- [ ] Public API exported correctly

---

## Task Summary

| Phase | Tasks | Duration | Tests | Coverage |
|-------|-------|----------|-------|----------|
| **Phase 0: Setup** | T001-T008 (8 tasks) | ~1 hour | 0 | 0% |
| **Phase 1: Addition** | T010-T018 (9 tasks) | ~2 hours | 6 | ~25% |
| **Phase 2: Subtraction** | T020-T028 (9 tasks) | ~1.5 hours | 12 | ~50% |
| **Phase 3: Multiplication** | T030-T038 (9 tasks) | ~1.5 hours | 18 | ~75% |
| **Phase 4: Division** | T040-T050 (11 tasks) | ~2 hours | 26 | 100% |
| **Phase 5: Finalization** | T051-T058 (8 tasks) | ~1 hour | 26 | 100% |
| **TOTAL** | **54 tasks** | **~9 hours** | **26 tests** | **100%** |

---

## Implementation Notes

### TDD Best Practices

1. **RED Phase**: Write tests that express requirements
   - Test MUST fail initially (proves test is meaningful)
   - Run test to see expected failure message
   - Do NOT implement yet

2. **GREEN Phase**: Write simplest code to pass
   - Minimal implementation (no over-engineering)
   - Run tests frequently
   - Stop when all tests pass

3. **REFACTOR Phase**: Clean up without changing behavior
   - Tests must still pass after refactoring
   - Improve code quality, readability
   - Add/improve docstrings
   - Format and lint

### Git Workflow

```bash
# After each user story (Phase 1-4)
git add .
git commit -m "feat(calculator): implement <operation>() with full test coverage"

# After finalization (Phase 5)
git add .
git commit -m "docs: add README and finalize public API"
```

### Testing Strategy

**Run tests frequently**:
```bash
# Run all tests
pytest -v

# Run specific test class
pytest tests/unit/calculator/test_operations.py::TestAdd -v

# Run with coverage
pytest --cov=src/calculator --cov-report=term-missing
```

### Continuous Validation

After each task group (e.g., after GREEN phase):
```bash
pytest -v && mypy src/ && ruff check src/
```

---

## Context7 MCP Server Integration

**Documentation Lookups** (use Context7 for):
- Python 3.12+ type hints syntax: `|` union operator
- pytest best practices: fixtures, parametrize, approx
- mypy configuration: strict mode, type checking rules
- ruff configuration: linting rules, formatting options

**CLI Commands to Reference**:
- `pytest --help` - Test runner options
- `mypy --help` - Type checker options
- `ruff --help` - Linter/formatter options
- `uv pip --help` - Package management

---

## Notes

- Each task is atomic (≤ 2 hours, single focus)
- Each task is testable (clear validation criteria)
- Each task is reversible (rollback command provided)
- TDD cycle enforced: RED → GREEN → REFACTOR
- Human review points: After each phase (6 checkpoints total)
- Commit points: After each user story completion (4 commits) + final (1 commit)
- Total implementation time: ~9 hours spread across 5 phases
- Deliverable: Calculator library with 4 operations, 100% test coverage, full type safety

**🎯 Ready to implement? Start with Phase 0 (Project Setup)!**
