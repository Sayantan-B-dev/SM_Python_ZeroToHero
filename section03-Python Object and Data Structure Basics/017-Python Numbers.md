# 017-Python Numbers

---

### 1. **Python Number Types**

Python has three main numeric types:

1. **int** → Integer numbers (positive, negative, or zero)

   ```python
   a = 10
   b = -5
   ```
2. **float** → Floating-point numbers (decimal numbers)

   ```python
   x = 3.14
   y = -0.5
   ```
3. **complex** → Complex numbers with real and imaginary parts

   ```python
   z = 2 + 3j
   ```

---

### 2. **Basic Arithmetic Operations**

| Operation           | Symbol | Example  | Result |
| ------------------- | ------ | -------- | ------ |
| Addition            | `+`    | `5 + 3`  | 8      |
| Subtraction         | `-`    | `10 - 4` | 6      |
| Multiplication      | `*`    | `2 * 3`  | 6      |
| Division (float)    | `/`    | `7 / 2`  | 3.5    |
| Floor Division      | `//`   | `7 // 2` | 3      |
| Modulus (remainder) | `%`    | `7 % 2`  | 1      |
| Exponentiation      | `**`   | `2 ** 3` | 8      |

---

### 3. **Type Conversion (Casting)**

* Convert between types using `int()`, `float()`, `complex()`.

```python
a = 5
b = float(a)  # 5.0
c = complex(a)  # (5+0j)
```

---

### 4. **Built-in Number Functions**

* `abs(x)` → Absolute value
* `round(x, n)` → Round to `n` decimals
* `pow(x, y)` → x raised to the power y
* `divmod(a, b)` → Returns quotient and remainder `(a//b, a%b)`
* `max(a, b, ...)` → Maximum value
* `min(a, b, ...)` → Minimum value

---

### 5. **Math Module Operations**

```python
import math
math.sqrt(16)  # 4.0
math.factorial(5)  # 120
math.sin(math.pi/2)  # 1.0
math.ceil(4.2)  # 5
math.floor(4.8)  # 4
```

---

### 6. **Complex Numbers Operations**

* Real and imaginary parts:

```python
z = 2 + 3j
z.real  # 2.0
z.imag  # 3.0
```

* Conjugate:

```python
z.conjugate()  # 2-3j
```

* Arithmetic works normally: `+`, `-`, `*`, `/`

---

### 7. **Operator Precedence (Order of Operations)**

Python follows standard mathematics precedence rules (PEMDAS/BODMAS):

1. **Parentheses** → `()`
2. **Exponentiation** → `**`
3. **Multiplication, Division, Floor Division, Modulus** → `* / // %`
4. **Addition and Subtraction** → `+ -`

**Example:**

```python
result = 2 + 3 * 4 ** 2  # 2 + 3 * 16 = 50
```

---

### 8. **Augmented Assignment Operators**

Shortcut operations combining arithmetic and assignment:

| Operator | Meaning                 | Example                |
| -------- | ----------------------- | ---------------------- |
| `+=`     | Add and assign          | `a += 5` → `a = a + 5` |
| `-=`     | Subtract and assign     | `a -= 3` → `a = a - 3` |
| `*=`     | Multiply and assign     | `a *= 2`               |
| `/=`     | Divide and assign       | `a /= 2`               |
| `//=`    | Floor divide and assign | `a //= 2`              |
| `%=`     | Modulus and assign      | `a %= 3`               |
| `**=`    | Exponentiate and assign | `a **= 2`              |

---

### 9. **Special Numeric Concepts**

* **Infinity and NaN** (Not a Number)

```python
float('inf')  # Positive infinity
float('-inf')  # Negative infinity
float('nan')  # Not a number
```

* Useful in scientific computations.

---
