# 037-Comparison Operators in Python

---

### 🔹 Equality, Inequality & Comparison Operators in Python (with tricky examples)

---

#### ✅ **Basic Equality & Inequality**

* `==` → checks value equality
* `!=` → checks inequality
* `is` → checks **object identity** (same memory reference)

```python
print(2 == 2.0)   # True → numeric types are coerced, values match
print(2 is 2.0)   # False → different objects (int vs float)
print('2' == 2)   # False → string vs int, no implicit conversion
```

---

#### ✅ **Other Comparison Operators**

* `>`, `<`, `>=`, `<=` work as expected for numbers.
* But **type mismatch raises error** in Python 3 (unlike Python 2).

```python
print(5 > 2)      # True
print(5 >= 5.0)   # True (numeric coercion works)
# print('a' > 1)  # TypeError in Python 3
```

---

#### 🔹 **Tricky Examples**

1. **Booleans are ints in disguise**

```python
print(True == 1)   # True
print(False == 0)  # True
print(True + True == 2)  # True
print(bool("False"))     # True → non-empty string
```

---

2. **Identity vs Equality**

```python
a = [1,2,3]
b = [1,2,3]
print(a == b)   # True (values same)
print(a is b)   # False (different objects)

c = a
print(a is c)   # True (same reference)
```

---

3. **Float quirks**

```python
print(0.1 + 0.2 == 0.3)   # False (precision issue)
print(round(0.1+0.2, 1) == 0.3)  # True
```

---

4. **String comparison uses lexicographic order**

```python
print("apple" < "banana")   # True
print("Zebra" < "apple")    # True (capital letters come first in ASCII)
print("2" < "10")           # False (string order, not numeric)
```

---

5. **Chained comparisons (Python feature)**

```python
x = 5
print(1 < x < 10)     # True (equivalent to 1 < x and x < 10)
print(1 < x > 10)     # False
```

---

6. **NaN comparison (interview favorite)**

```python
import math
nan = float('nan')
print(nan == nan)    # False (NaN is never equal to itself)
print(math.isnan(nan))  # True
```

---

7. **Complex numbers**

```python
a = 2 + 3j
b = 2 + 3j
print(a == b)    # True
print(a != b)    # False
# print(a > b)   # TypeError: no ordering for complex numbers
```

---

8. **Tuple and List comparisons**

```python
print((1,2,3) < (1,2,4))   # True (element-wise comparison)
print([1,2] < [1,2,0])     # False (comparison stops at first unequal)
```

---

9. **Dictionary comparison** (Python 3.9+)

```python
d1 = {"a":1, "b":2}
d2 = {"b":2, "a":1}
print(d1 == d2)   # True (order doesn’t matter for equality)

# but ordering comparisons are not supported anymore
# print(d1 < d2) → TypeError
```

---

🔹 **Summary Cheat Sheet**

* `==` → value equality
* `is` → identity (same object in memory)
* Numbers compare across types (`2 == 2.0`)
* Strings compare lexicographically (`"2" < "10"`)
* `NaN` never equals itself
* `True == 1`, `False == 0`
* Complex numbers: equality only, no `<` or `>`

---