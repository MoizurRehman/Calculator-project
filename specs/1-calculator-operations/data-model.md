# Data Model: Calculator Operations

**Feature**: Basic Calculator Operations
**Date**: 2026-01-03
**Status**: Design

## Overview

This feature uses a **functional design** with no data structures or classes. All operations are implemented as pure functions that transform inputs to outputs without state or side effects.

## Type Definitions

### Core Types

```python
# Input type: accepts integers or floating-point numbers
Number = int | float  # Type alias (optional, may inline in signatures)

# Return type: all operations return floating-point numbers
Result = float
```

**Rationale**:
- **Input flexibility**: Users can pass integers or floats without explicit casting
- **Output consistency**: All operations return `float` for type uniformity
- **Python 3.12+ syntax**: Uses `|` union operator instead of `typing.Union`

## Function Signatures

### Addition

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
        >>> add(1.5, 2.5)
        4.0
        >>> add(-3, 5)
        2.0
    """
```

**Properties**:
- **Commutative**: `add(a, b) == add(b, a)`
- **Associative**: `add(add(a, b), c) == add(a, add(b, c))`
- **Identity element**: `add(x, 0) == x`
- **Pure function**: No side effects, deterministic output

### Subtraction

```python
def subtract(a: int | float, b: int | float) -> float:
    """Subtract b from a and return the difference.

    Args:
        a: Number to subtract from (minuend)
        b: Number to subtract (subtrahend)

    Returns:
        The difference (a - b) as a float

    Examples:
        >>> subtract(5, 3)
        2.0
        >>> subtract(3, 5)
        -2.0
        >>> subtract(10.5, 2.3)
        8.2
    """
```

**Properties**:
- **Non-commutative**: `subtract(a, b) ≠ subtract(b, a)` (generally)
- **Parameter order**: First parameter is minuend, second is subtrahend
- **Identity element**: `subtract(x, 0) == x`
- **Inverse of addition**: `subtract(a, b) == add(a, -b)`
- **Pure function**: No side effects, deterministic output

### Multiplication

```python
def multiply(a: int | float, b: int | float) -> float:
    """Multiply two numbers and return the product.

    Args:
        a: First factor
        b: Second factor

    Returns:
        The product of a and b as a float

    Examples:
        >>> multiply(4, 5)
        20.0
        >>> multiply(2.5, 4.0)
        10.0
        >>> multiply(-3, 7)
        -21.0
        >>> multiply(5, 0)
        0.0
    """
```

**Properties**:
- **Commutative**: `multiply(a, b) == multiply(b, a)`
- **Associative**: `multiply(multiply(a, b), c) == multiply(a, multiply(b, c))`
- **Identity element**: `multiply(x, 1) == x`
- **Absorbing element**: `multiply(x, 0) == 0`
- **Distributive over addition**: `multiply(a, add(b, c)) == add(multiply(a, b), multiply(a, c))`
- **Pure function**: No side effects, deterministic output

### Division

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
        >>> divide(7, 2)
        3.5
        >>> divide(-10, 2)
        -5.0
        >>> divide(10, 0)
        Traceback (most recent call last):
            ...
        ZeroDivisionError: division by zero
    """
```

**Properties**:
- **Non-commutative**: `divide(a, b) ≠ divide(b, a)` (generally)
- **Parameter order**: First parameter is dividend, second is divisor
- **Identity element**: `divide(x, 1) == x`
- **Zero dividend**: `divide(0, x) == 0` for any non-zero x
- **Zero divisor**: `divide(x, 0)` raises `ZeroDivisionError` for any x
- **Inverse of multiplication**: `divide(a, b) == multiply(a, 1/b)` for b ≠ 0
- **Pure function**: No side effects, deterministic output (except exception)

## Type Relationships

```
Input Types:     int | float  (accepts both)
                     ↓
              [Operation]
                     ↓
Return Type:     float       (always)

Special Cases:
- Division by zero: int | float → ZeroDivisionError
- Overflow: int | float → float('inf') or float('-inf')
- Underflow: int | float → 0.0
```

## Behavioral Specifications

### Floating-Point Arithmetic

All operations use **IEEE 754 floating-point arithmetic**:

1. **Precision**: ~15-17 significant decimal digits
2. **Range**: ±2.2250738585072014e-308 to ±1.7976931348623157e+308
3. **Special Values**:
   - `float('inf')` - positive infinity
   - `float('-inf')` - negative infinity
   - `float('nan')` - not a number

### Edge Case Behavior

| Scenario | Behavior | Example |
|----------|----------|---------|
| Overflow | Returns `inf` or `-inf` | `multiply(1e308, 10.0)` → `inf` |
| Underflow | Returns `0.0` | `divide(1e-308, 1e100)` → `0.0` |
| Precision loss | Accepts IEEE 754 rounding | `add(0.1, 0.2)` → `0.30000000000000004` |
| Division by zero | Raises `ZeroDivisionError` | `divide(10, 0)` → exception |
| Negative × Negative | Positive result | `multiply(-3, -4)` → `12.0` |
| Negative ÷ Negative | Positive result | `divide(-10, -2)` → `5.0` |

### Type Conversion Rules

```python
# Integer inputs → float output
add(2, 3)           # 5.0 (not 5)

# Float inputs → float output
add(2.0, 3.0)       # 5.0

# Mixed inputs → float output
add(2, 3.0)         # 5.0

# Large integers preserved until overflow
add(10**100, 1)     # 1.0000000000000001e+100
```

## Function Invariants

### Preconditions
1. **All operations**: Parameters must be numeric (`int` or `float`)
2. **Division only**: Divisor (b) must not be zero

### Postconditions
1. **All operations**: Return value is `float` type
2. **All operations**: No modification of inputs (pure functions)
3. **All operations**: No side effects (no I/O, no state changes)
4. **Division**: If divisor is zero, raises `ZeroDivisionError` before returning

### Class Invariants
*Not applicable - no classes in this design*

## No Data Structures

This implementation does **not** use:
- ❌ Classes
- ❌ Dataclasses
- ❌ Named tuples
- ❌ Dictionaries for operation mapping
- ❌ Enums for operation types

**Rationale**: Pure functions are the simplest correct design for stateless arithmetic operations. The constitution requires dataclasses for *data structures*, but this feature models *transformations*, not data.

## Module Exports

```python
# src/calculator/__init__.py
"""Calculator operations library.

Provides basic arithmetic operations (add, subtract, multiply, divide)
as pure functions with full type hints and IEEE 754 floating-point behavior.
"""

from calculator.operations import add, divide, multiply, subtract

__all__ = ["add", "subtract", "multiply", "divide"]
__version__ = "0.1.0"
```

## Type Checking

### mypy Configuration

```ini
# mypy.ini
[mypy]
python_version = 3.12
strict = True
warn_return_any = True
warn_unused_configs = True
disallow_untyped_defs = True
```

### Expected mypy Output

```bash
$ mypy src/
Success: no issues found in 2 source files
```

### Type Hint Completeness

✅ All function parameters have type hints
✅ All function return types declared
✅ No use of `Any` type
✅ No implicit `Optional` types
✅ Union types use Python 3.12+ `|` syntax

## Documentation Standards

Each function must include:
1. **One-line summary** - What the function does
2. **Args section** - Parameter descriptions (optional for simple functions)
3. **Returns section** - Return value description
4. **Raises section** - Exceptions that may be raised (division only)
5. **Examples section** - Doctest-compatible usage examples (optional but recommended)

**Minimum acceptable**:
```python
def add(a: int | float, b: int | float) -> float:
    """Add two numbers and return the sum."""
```

**Full documentation** (recommended):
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
    """
```

## Implementation Notes

### Parameter Naming
- Use `a` and `b` for mathematical operations (standard in mathematics)
- Alternative names (`x`/`y`, `left`/`right`) are less conventional
- For division/subtraction, parameter order matters: `a` is the first operand

### Return Value Convention
- Always return `float`, even for exact integer results
- Python's arithmetic operators handle type conversion automatically
- No explicit `float()` casting needed in most cases

### Error Messages
- Division by zero: Let Python's built-in `/` operator raise the exception
- Natural error message: `"division by zero"` (from Python)
- No custom error messages needed

## Future Considerations

**Out of Scope** (may be added in future features):
- Power/exponentiation operation
- Modulo operation
- Absolute value
- Rounding functions
- Complex number support
- Arbitrary precision arithmetic (Decimal type)
- Operation chaining/composition
- Calculator class with history
- Reverse Polish notation support

**Current Design Allows**:
- Adding new operations as independent functions
- Composing operations: `add(multiply(2, 3), 4)`
- Using in functional programming contexts (map, filter, reduce)
- Easy testing and mocking
