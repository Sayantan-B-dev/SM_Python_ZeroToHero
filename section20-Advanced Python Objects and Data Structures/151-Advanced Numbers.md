# 151-Advanced Numbers

# 🔢 Python Advanced Numbers Cheat Sheet

---

## 1. Number Representations

Python supports **decimal, binary, octal, and hexadecimal** directly.

| Representation            | Example               | Usage              |
| ------------------------- | --------------------- | ------------------ |
| **Decimal (base-10)**     | `a = 42`              | Standard integers. |
| **Binary (base-2)**       | `b = 0b101010` → `42` | Prefix `0b`.       |
| **Octal (base-8)**        | `o = 0o52` → `42`     | Prefix `0o`.       |
| **Hexadecimal (base-16)** | `h = 0x2A` → `42`     | Prefix `0x`.       |

### Conversions between bases

```python
bin(42)   # '0b101010'
oct(42)   # '0o52'
hex(42)   # '0x2a'

int("101010", 2)   # 42 from binary string
int("2A", 16)      # 42 from hex string
```

---

## 2. Power Operations

Python gives you **3 main ways** to calculate powers:

| Method                  | Example                         | Notes                                                             |
| ----------------------- | ------------------------------- | ----------------------------------------------------------------- |
| Exponentiation operator | `2 ** 5` → `32`                 | Most common.                                                      |
| `pow(base, exp)`        | `pow(2, 5)` → `32`              | Same as `**`.                                                     |
| `pow(base, exp, mod)`   | `pow(2, 5, 3)` → `(32 % 3) = 2` | **Efficient modular exponentiation** (important in cryptography). |

👉 Why use 3-argument `pow()`?
Because `pow(base, exp, mod)` computes the result efficiently without calculating the huge intermediate number. Example:

```python
# Bad (large intermediate)
(123456789 ** 987654321) % 97  

# Good (fast, memory safe)
pow(123456789, 987654321, 97)
```

---

## 3. Absolute Values

```python
abs(-42)   # 42
abs(3.14)  # 3.14
abs(complex(-3, 4))  # 5.0 (magnitude of complex number)
```

---

## 4. Rounding Numbers

| Function          | Example                                | Notes                                        |
| ----------------- | -------------------------------------- | -------------------------------------------- |
| `round(x)`        | `round(3.6)` → `4`                     | Nearest integer.                             |
| `round(x, n)`     | `round(3.14159, 2)` → `3.14`           | Round to `n` decimal places.                 |
| Bankers’ rounding | `round(2.5)` → `2`, `round(3.5)` → `4` | Rounds to nearest **even number** when `.5`. |

---

## 5. Built-in Number Functions

| Function       | Example                    | Purpose               |
| -------------- | -------------------------- | --------------------- |
| `max()`        | `max(3, 7, 2)` → `7`       | Largest.              |
| `min()`        | `min(3, 7, 2)` → `2`       | Smallest.             |
| `sum()`        | `sum([1,2,3])` → `6`       | Sum of iterable.      |
| `divmod(a, b)` | `divmod(17, 5)` → `(3, 2)` | Quotient & remainder. |
| `round()`      | `round(5.678, 2)` → `5.68` | Round.                |
| `abs()`        | `abs(-10)` → `10`          | Absolute value.       |
| `pow()`        | `pow(3, 4)` → `81`         | Power.                |
| `complex()`    | `complex(3, 4)` → `(3+4j)` | Complex numbers.      |

---

## 6. `math` Module (More Functions)

```python
import math

math.floor(3.9)   # 3
math.ceil(3.1)    # 4
math.sqrt(16)     # 4.0
math.factorial(5) # 120
math.gcd(48, 18)  # 6
math.log(100, 10) # 2.0
math.pi           # 3.141592653589793
math.e            # 2.718281828459045
```

---

## 7. `random` Module (Useful with Numbers)

```python
import random

random.randint(1, 10)    # random int between 1 and 10
random.random()          # float between 0 and 1
random.choice([1,2,3])   # random element from list
```

---

## 8. Complex & Advanced Numbers

```python
z = complex(3, 4)   # 3+4j
z.real              # 3.0
z.imag              # 4.0
abs(z)              # 5.0 (magnitude)
```

For higher precision:

```python
from decimal import Decimal
x = Decimal("0.1") + Decimal("0.2")
print(x)  # 0.3 (exact, unlike float 0.30000000000000004)
```

---

# ✅ Takeaways

* `bin()`, `oct()`, `hex()` let you **see different bases**.
* Use `pow(base, exp, mod)` for **fast modular exponentiation**.
* `abs()`, `round()` work for int, float, and even `complex`.
* Built-in functions (`sum`, `divmod`, `max`, `min`) handle many numeric needs.
* For advanced math → use `math` (real numbers) or `decimal` (high precision).

---
