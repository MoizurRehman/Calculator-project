# Quickstart Guide: Calculator Operations

**Feature**: Basic Calculator Operations
**Date**: 2026-01-03
**Audience**: Developers implementing or using this library

## Overview

This library provides four basic arithmetic operations as pure Python functions with full type hints and 100% test coverage. All operations follow Test-Driven Development (TDD) methodology.

## Prerequisites

- Python 3.12 or higher
- pip or uv package manager
- Git (for development)

## Installation

### For Development

```bash
# Clone the repository
git clone https://github.com/your-org/calculator-project.git
cd calculator-project

# Create virtual environment with uv (recommended)
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install development dependencies
uv pip install pytest pytest-cov mypy ruff

# Verify installation
python --version  # Should show Python 3.12+
pytest --version
mypy --version
```

### For Use (Future)

```bash
# Once published to PyPI
pip install calculator-operations
```

## Quick Start

### Basic Usage

```python
from calculator import add, subtract, multiply, divide

# Addition
result = add(2, 3)
print(result)  # 5.0

# Subtraction
result = subtract(10, 4)
print(result)  # 6.0

# Multiplication
result = multiply(3, 7)
print(result)  # 21.0

# Division
result = divide(15, 3)
print(result)  # 5.0
```

### Handling Division by Zero

```python
from calculator import divide

try:
    result = divide(10, 0)
except ZeroDivisionError as e:
    print(f"Error: {e}")  # Error: division by zero
    result = None
```

### Working with Different Number Types

```python
from calculator import add, multiply

# Integer inputs
add(5, 3)           # 8.0

# Float inputs
add(2.5, 1.5)       # 4.0

# Mixed types
add(5, 2.5)         # 7.5

# Negative numbers
multiply(-3, 4)     # -12.0

# All operations return float
type(add(2, 3))     # <class 'float'>
```

## Development Workflow

### Project Structure

```
calculator-project/
├── src/
│   └── calculator/
│       ├── __init__.py          # Public API exports
│       └── operations.py         # Core arithmetic functions
├── tests/
│   └── unit/
│       └── calculator/
│           ├── __init__.py
│           └── test_operations.py  # Unit tests
├── specs/
│   └── 1-calculator-operations/  # Design documents
├── pyproject.toml                # Project configuration
├── pytest.ini                    # Pytest settings
└── mypy.ini                      # Type checker settings
```

### Test-Driven Development (TDD)

Follow the Red-Green-Refactor cycle:

**Step 1: RED - Write failing test**
```python
# tests/unit/calculator/test_operations.py
def test_add_positive_integers():
    """Test adding two positive integers."""
    assert add(2, 3) == 5.0  # Test fails (function doesn't exist yet)
```

**Step 2: GREEN - Write minimal code to pass**
```python
# src/calculator/operations.py
def add(a: int | float, b: int | float) -> float:
    """Add two numbers and return the sum."""
    return a + b  # Simplest implementation
```

**Step 3: REFACTOR - Improve while keeping tests passing**
```python
# Add docstring, verify type hints, ensure code quality
def add(a: int | float, b: int | float) -> float:
    """Add two numbers and return the sum.

    Args:
        a: First number
        b: Second number

    Returns:
        The sum of a and b as a float
    """
    return float(a + b)  # Explicit float conversion (if needed)
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage report
pytest --cov=src/calculator --cov-report=term-missing

# Run specific test file
pytest tests/unit/calculator/test_operations.py

# Run specific test function
pytest tests/unit/calculator/test_operations.py::test_add_positive_integers

# Run in verbose mode
pytest -v

# Run with print statements visible
pytest -s
```

### Type Checking

```bash
# Check all source files
mypy src/

# Check specific file
mypy src/calculator/operations.py

# Expected output (success):
# Success: no issues found in X source files
```

### Code Quality Checks

```bash
# Lint code
ruff check src/ tests/

# Format code
ruff format src/ tests/

# Check formatting without modifying
ruff format --check src/ tests/
```

### Complete Quality Gate

Run all checks before committing:

```bash
# Run everything
pytest --cov=src/calculator --cov-report=term-missing && \
mypy src/ && \
ruff check src/ tests/ && \
ruff format --check src/ tests/

# If all pass, you're ready to commit
```

## Implementation Order

Follow this sequence for TDD implementation:

### Phase 1: Addition (P1)
```bash
# 1. Write 6 tests for addition (see spec.md for scenarios)
# 2. Run pytest (all tests fail)
# 3. Implement add() function
# 4. Run pytest (all tests pass)
# 5. Verify coverage: pytest --cov=src/calculator
```

### Phase 2: Subtraction (P2)
```bash
# 1. Write 6 tests for subtraction
# 2. Run pytest (new tests fail, old pass)
# 3. Implement subtract() function
# 4. Run pytest (all tests pass)
# 5. Verify coverage increases
```

### Phase 3: Multiplication (P3)
```bash
# 1. Write 6 tests for multiplication
# 2. Run pytest (new tests fail)
# 3. Implement multiply() function
# 4. Run pytest (all tests pass)
```

### Phase 4: Division (P4)
```bash
# 1. Write 8 tests for division (including exception test)
# 2. Run pytest (new tests fail)
# 3. Implement divide() function
# 4. Run pytest (all tests pass)
# 5. Verify 100% coverage
```

## Example Test Suite

### Complete Test Example

```python
# tests/unit/calculator/test_operations.py
import pytest
from calculator.operations import add, subtract, multiply, divide


class TestAdd:
    """Test suite for add() function."""

    def test_add_positive_integers(self):
        """Test adding two positive integers."""
        assert add(2, 3) == 5.0

    def test_add_positive_decimals(self):
        """Test adding two positive decimal numbers."""
        assert add(1.5, 2.3) == pytest.approx(3.8)

    def test_add_positive_and_negative(self):
        """Test adding one positive and one negative number."""
        assert add(5, -3) == 2.0

    def test_add_two_negatives(self):
        """Test adding two negative numbers."""
        assert add(-2, -3) == -5.0

    def test_add_with_zero(self):
        """Test adding zero to a number."""
        assert add(5, 0) == 5.0

    def test_add_zero_and_zero(self):
        """Test adding zero to zero."""
        assert add(0, 0) == 0.0


class TestDivide:
    """Test suite for divide() function."""

    def test_divide_exact_division(self):
        """Test division with exact result."""
        assert divide(6, 3) == 2.0

    def test_divide_with_remainder(self):
        """Test division with remainder."""
        assert divide(7, 2) == 3.5

    def test_divide_by_zero_raises_exception(self):
        """Test that dividing by zero raises ZeroDivisionError."""
        with pytest.raises(ZeroDivisionError):
            divide(10, 0)

    # ... more tests
```

## Usage Examples

### Example 1: Simple Calculator

```python
from calculator import add, subtract, multiply, divide


def calculate(operation: str, a: float, b: float) -> float:
    """Perform arithmetic operation."""
    operations = {
        "+": add,
        "-": subtract,
        "*": multiply,
        "/": divide,
    }

    if operation not in operations:
        raise ValueError(f"Unknown operation: {operation}")

    return operations[operation](a, b)


# Usage
result = calculate("+", 5, 3)  # 8.0
result = calculate("*", 4, 7)  # 28.0
```

### Example 2: Safe Division

```python
from calculator import divide


def safe_divide(a: float, b: float, default: float = 0.0) -> float:
    """Divide with fallback for division by zero."""
    try:
        return divide(a, b)
    except ZeroDivisionError:
        return default


result = safe_divide(10, 2)    # 5.0
result = safe_divide(10, 0)    # 0.0 (default)
result = safe_divide(10, 0, default=float('inf'))  # inf
```

### Example 3: Chain Operations

```python
from calculator import add, multiply, divide


def calculate_average(numbers: list[int | float]) -> float:
    """Calculate the average of a list of numbers."""
    if not numbers:
        raise ValueError("Cannot calculate average of empty list")

    total = numbers[0]
    for num in numbers[1:]:
        total = add(total, num)

    return divide(total, len(numbers))


result = calculate_average([10, 20, 30])  # 20.0
```

## Configuration Files

### pytest.ini

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    -v
    --strict-markers
    --cov=src/calculator
    --cov-report=term-missing
    --cov-report=html
```

### mypy.ini

```ini
[mypy]
python_version = 3.12
strict = True
warn_return_any = True
warn_unused_configs = True
disallow_untyped_defs = True
disallow_any_unimported = True
no_implicit_optional = True
warn_redundant_casts = True
warn_unused_ignores = True
warn_no_return = True
check_untyped_defs = True
```

### pyproject.toml (excerpt)

```toml
[project]
name = "calculator-operations"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-cov>=4.1",
    "mypy>=1.8",
    "ruff>=0.2",
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "ANN", "S", "B", "A", "C4", "PIE", "T20", "SIM"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

## Troubleshooting

### Type Checking Errors

**Problem**: `error: Incompatible return value type (got "int", expected "float")`

**Solution**: Ensure all functions explicitly return `float`:
```python
# Wrong
def add(a: int | float, b: int | float) -> float:
    return a + b  # May return int

# Correct
def add(a: int | float, b: int | float) -> float:
    return float(a + b)  # Always returns float
```

### Test Failures Due to Floating-Point Precision

**Problem**: `AssertionError: assert 0.30000000000000004 == 0.3`

**Solution**: Use `pytest.approx()` for floating-point comparisons:
```python
# Wrong
assert add(0.1, 0.2) == 0.3  # May fail

# Correct
assert add(0.1, 0.2) == pytest.approx(0.3)  # Handles precision
```

### Import Errors

**Problem**: `ModuleNotFoundError: No module named 'calculator'`

**Solution**: Ensure you're running from project root and virtual environment is activated:
```bash
# Activate virtual environment
source .venv/bin/activate

# Run tests from project root
cd /path/to/calculator-project
pytest
```

## Next Steps

1. ✅ Read the [specification](./spec.md) for requirements
2. ✅ Review the [implementation plan](./plan.md) for architecture
3. ✅ Check the [data model](./data-model.md) for function signatures
4. ✅ Read the [API contracts](./contracts/operations.md) for detailed behavior
5. 🚀 Start implementing using TDD (Red-Green-Refactor)
6. 📝 Run `/sp.tasks` to generate the task list
7. 🧪 Follow the task list for step-by-step implementation
8. ✅ Run quality gates before each commit
9. 🎉 Celebrate 100% test coverage!

## Resources

- [Python Type Hints Documentation](https://docs.python.org/3.12/library/typing.html)
- [pytest Documentation](https://docs.pytest.org/)
- [mypy Documentation](https://mypy.readthedocs.io/)
- [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- [IEEE 754 Floating Point Standard](https://en.wikipedia.org/wiki/IEEE_754)

## Support

For questions or issues:
1. Check the [specification](./spec.md) and [plan](./plan.md)
2. Review the [constitution](../../.specify/memory/constitution.md) for code standards
3. Refer to test examples in this guide
4. Consult Python documentation for type hints and pytest

---

**Happy Coding! Remember: Red → Green → Refactor!** 🚀
