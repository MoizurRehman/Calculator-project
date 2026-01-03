# API Contracts: Calculator Operations

**Feature**: Basic Calculator Operations
**Date**: 2026-01-03
**Version**: 0.1.0

## Public API

### Module: `calculator.operations`

Exports four pure arithmetic functions with consistent signatures and behavior.

---

## Contract: `add(a, b) -> float`

### Signature

```python
def add(a: int | float, b: int | float) -> float
```

### Description

Adds two numbers and returns their sum.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `a` | `int \| float` | Yes | First number to add |
| `b` | `int \| float` | Yes | Second number to add |

### Returns

| Type | Description |
|------|-------------|
| `float` | The sum of a and b |

### Raises

*None* - This operation never raises exceptions for valid numeric inputs.

### Behavioral Contract

**Preconditions**:
- `a` must be a numeric type (`int` or `float`)
- `b` must be a numeric type (`int` or `float`)

**Postconditions**:
- Returns `a + b` as a `float`
- No side effects (pure function)
- Deterministic (same inputs always produce same output)

**Mathematical Properties**:
- **Commutative**: `add(a, b) == add(b, a)`
- **Identity**: `add(x, 0) == x`
- **Associative**: `add(add(a, b), c) == add(a, add(b, c))`

### Examples

```python
>>> add(2, 3)
5.0

>>> add(1.5, 2.5)
4.0

>>> add(-3, 5)
2.0

>>> add(0, 0)
0.0

>>> add(1e308, 1e308)  # Overflow
inf
```

### Edge Cases

| Input | Output | Notes |
|-------|--------|-------|
| `add(0, 0)` | `0.0` | Zero identity |
| `add(x, 0)` | `x` (as float) | Additive identity |
| `add(1e308, 1e308)` | `inf` | Overflow to infinity |
| `add(0.1, 0.2)` | `0.30000000000000004` | IEEE 754 precision |

---

## Contract: `subtract(a, b) -> float`

### Signature

```python
def subtract(a: int | float, b: int | float) -> float
```

### Description

Subtracts b from a and returns the difference.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `a` | `int \| float` | Yes | Number to subtract from (minuend) |
| `b` | `int \| float` | Yes | Number to subtract (subtrahend) |

### Returns

| Type | Description |
|------|-------------|
| `float` | The difference (a - b) |

### Raises

*None* - This operation never raises exceptions for valid numeric inputs.

### Behavioral Contract

**Preconditions**:
- `a` must be a numeric type (`int` or `float`)
- `b` must be a numeric type (`int` or `float`)

**Postconditions**:
- Returns `a - b` as a `float`
- No side effects (pure function)
- Deterministic (same inputs always produce same output)

**Mathematical Properties**:
- **Non-commutative**: `subtract(a, b) != subtract(b, a)` (generally)
- **Identity**: `subtract(x, 0) == x`
- **Inverse**: `subtract(x, x) == 0`

### Examples

```python
>>> subtract(5, 3)
2.0

>>> subtract(3, 5)
-2.0

>>> subtract(10.5, 2.3)
8.2

>>> subtract(5, 5)
0.0
```

### Edge Cases

| Input | Output | Notes |
|-------|--------|-------|
| `subtract(x, 0)` | `x` (as float) | Subtractive identity |
| `subtract(x, x)` | `0.0` | Self-subtraction |
| `subtract(5, 10)` | `-5.0` | Negative result allowed |

---

## Contract: `multiply(a, b) -> float`

### Signature

```python
def multiply(a: int | float, b: int | float) -> float
```

### Description

Multiplies two numbers and returns their product.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `a` | `int \| float` | Yes | First factor |
| `b` | `int \| float` | Yes | Second factor |

### Returns

| Type | Description |
|------|-------------|
| `float` | The product of a and b |

### Raises

*None* - This operation never raises exceptions for valid numeric inputs.

### Behavioral Contract

**Preconditions**:
- `a` must be a numeric type (`int` or `float`)
- `b` must be a numeric type (`int` or `float`)

**Postconditions**:
- Returns `a * b` as a `float`
- No side effects (pure function)
- Deterministic (same inputs always produce same output)

**Mathematical Properties**:
- **Commutative**: `multiply(a, b) == multiply(b, a)`
- **Identity**: `multiply(x, 1) == x`
- **Absorbing element**: `multiply(x, 0) == 0`
- **Associative**: `multiply(multiply(a, b), c) == multiply(a, multiply(b, c))`

### Examples

```python
>>> multiply(4, 5)
20.0

>>> multiply(2.5, 4.0)
10.0

>>> multiply(-3, 7)
-21.0

>>> multiply(5, 0)
0.0

>>> multiply(-3, -4)
12.0
```

### Edge Cases

| Input | Output | Notes |
|-------|--------|-------|
| `multiply(x, 0)` | `0.0` | Zero absorbs |
| `multiply(x, 1)` | `x` (as float) | Multiplicative identity |
| `multiply(-x, -y)` | `positive` | Negative × negative = positive |
| `multiply(1e200, 1e200)` | `inf` | Overflow to infinity |

---

## Contract: `divide(a, b) -> float`

### Signature

```python
def divide(a: int | float, b: int | float) -> float
```

### Description

Divides a by b and returns the quotient. Raises an exception if b is zero.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `a` | `int \| float` | Yes | Dividend (number to be divided) |
| `b` | `int \| float` | Yes | Divisor (number to divide by, must not be zero) |

### Returns

| Type | Description |
|------|-------------|
| `float` | The quotient (a / b) |

### Raises

| Exception | Condition | Message |
|-----------|-----------|---------|
| `ZeroDivisionError` | When `b == 0` | `"division by zero"` |

### Behavioral Contract

**Preconditions**:
- `a` must be a numeric type (`int` or `float`)
- `b` must be a numeric type (`int` or `float`)
- `b` must not be zero (enforced at runtime)

**Postconditions**:
- If `b != 0`: Returns `a / b` as a `float`
- If `b == 0`: Raises `ZeroDivisionError` before returning
- No side effects (pure function, except exception)
- Deterministic (same inputs always produce same output or exception)

**Mathematical Properties**:
- **Non-commutative**: `divide(a, b) != divide(b, a)` (generally)
- **Identity**: `divide(x, 1) == x`
- **Zero dividend**: `divide(0, x) == 0` for any non-zero x
- **Inverse**: `divide(x, y) == multiply(x, divide(1, y))` for y != 0

### Examples

```python
>>> divide(10, 2)
5.0

>>> divide(7, 2)
3.5

>>> divide(-10, 2)
-5.0

>>> divide(0, 5)
0.0

>>> divide(-10, -2)
5.0

>>> divide(10, 0)
Traceback (most recent call last):
    ...
ZeroDivisionError: division by zero
```

### Edge Cases

| Input | Output | Notes |
|-------|--------|-------|
| `divide(x, 1)` | `x` (as float) | Division identity |
| `divide(0, x)` | `0.0` | Zero dividend (x != 0) |
| `divide(x, 0)` | `ZeroDivisionError` | **EXCEPTION** |
| `divide(-x, -y)` | `positive` | Negative ÷ negative = positive |
| `divide(1, 1e-308)` | `inf` | Overflow to infinity |

### Error Handling

Callers **must** handle `ZeroDivisionError` when divisor may be zero:

```python
try:
    result = divide(numerator, denominator)
except ZeroDivisionError:
    # Handle division by zero case
    result = handle_zero_divisor()
```

---

## Cross-Function Contracts

### Consistent Type Behavior

All operations follow these consistent rules:

1. **Accept flexible input types**: `int | float`
2. **Return consistent output type**: Always `float`
3. **Pure functions**: No side effects, no state modification
4. **Deterministic**: Same inputs → same outputs (or same exception)
5. **IEEE 754 compliance**: Standard floating-point behavior

### Type Conversion Examples

```python
# Integer inputs → float output
add(2, 3)           # 5.0 (not 5)
subtract(10, 3)     # 7.0
multiply(4, 5)      # 20.0
divide(6, 3)        # 2.0

# Mixed types → float output
add(2, 3.0)         # 5.0
subtract(10.5, 3)   # 7.5

# All return float type
type(add(2, 3))     # <class 'float'>
```

### IEEE 754 Edge Cases (All Operations)

| Scenario | Behavior | Example |
|----------|----------|---------|
| **Overflow** | Returns `inf` or `-inf` | `multiply(1e308, 10)` → `inf` |
| **Underflow** | Returns `0.0` | `divide(1e-308, 1e100)` → `0.0` |
| **Precision loss** | Accepted | `add(0.1, 0.2)` → `0.30000000000000004` |
| **Special values** | IEEE 754 rules | `add(inf, 1)` → `inf` |

---

## Package-Level API

### Module: `calculator`

Public interface exported from package root.

```python
from calculator import add, subtract, multiply, divide

__all__ = ["add", "subtract", "multiply", "divide"]
```

### Import Patterns

**Recommended**:
```python
from calculator import add, subtract, multiply, divide

result = add(2, 3)
```

**Alternative**:
```python
import calculator

result = calculator.add(2, 3)
```

**Direct module import** (internal use):
```python
from calculator.operations import add

result = add(2, 3)
```

---

## Versioning and Stability

### Current Version: 0.1.0

**Stability**: Pre-release (development)

**API Guarantees**:
- Function signatures will not change
- Behavioral contracts will not change
- Additional functions may be added without breaking changes
- Type hints may be refined (but not removed)

### Breaking Changes Policy

Changes that require major version bump:
- Removing or renaming functions
- Changing parameter types (narrowing or incompatible changes)
- Changing return types
- Changing exception behavior (except adding new exceptions for new error cases)

### Non-Breaking Changes

Safe to add in minor/patch versions:
- New functions
- Enhanced docstrings
- Performance improvements
- Bug fixes (that don't change observable behavior)
- Additional type hints (using generics, etc.)

---

## Testing Contract

### Function Test Requirements

Each function must have tests covering:

1. **Basic operation**: Standard inputs with expected outputs
2. **Edge cases**: Zero, negative, decimal inputs
3. **Type flexibility**: Integer and float inputs
4. **Mathematical properties**: Identity elements, special values
5. **Return type**: Verify all results are `float` type

### Division-Specific Tests

Additionally required for `divide()`:

6. **Exception case**: `divide(x, 0)` raises `ZeroDivisionError`
7. **Exception message**: Verify error message is `"division by zero"`

### Example Test Structure

```python
class TestAdd:
    def test_add_positive_integers(self):
        assert add(2, 3) == 5.0

    def test_add_returns_float(self):
        assert isinstance(add(2, 3), float)

class TestDivide:
    def test_divide_by_zero_raises_exception(self):
        with pytest.raises(ZeroDivisionError):
            divide(10, 0)
```

---

## Performance Contract

### Expected Performance

All operations should complete in:
- **Average case**: < 1 microsecond
- **Worst case**: < 10 microseconds

(Based on Python's built-in arithmetic operators)

### No Performance Guarantees

This is a simple arithmetic library. No specific performance SLAs are provided, but operations should be fast enough for interactive use.

---

## Compatibility

### Python Version

**Minimum**: Python 3.12+
**Tested**: Python 3.12

**Reason for 3.12+**: Uses `|` union syntax in type hints

### Platform Compatibility

- ✅ Windows
- ✅ macOS
- ✅ Linux
- ✅ Any platform supporting Python 3.12+

### Dependencies

**Runtime**: None (Python stdlib only)
**Development**: pytest, mypy, ruff

---

## License and Usage

*To be determined - add license information here*

**Intended Use**:
- Educational purposes
- Simple calculator applications
- Mathematical computations
- Testing and demonstration of TDD practices

**Not Intended For**:
- High-precision scientific computing (use `decimal` module or NumPy)
- Financial calculations requiring exact decimal arithmetic (use `decimal.Decimal`)
- Complex number mathematics (use `complex` type or NumPy)
- Performance-critical numerical computing (use NumPy, SciPy)
