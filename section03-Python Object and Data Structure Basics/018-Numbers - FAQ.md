# 018-Numbers - FAQ

---

### 1. **What's the difference between a floating point and an integer?**

* **Integer (`int`)** → Whole numbers, no decimals.

  ```python
  a = 5
  ```
* **Floating Point (`float`)** → Numbers with decimals.

  ```python
  b = 3.14
  ```
* **Summary:** Integers are exact whole numbers; floats can have fractional parts and are approximations in memory.

---

### 2. **Why doesn’t `0.1 + 0.2 - 0.3` equal `0.0`?**

* This is due to **floating-point precision**.
* Computers store decimal numbers in binary, which can’t represent some fractions exactly.
* Example:

```python
0.1 + 0.2 - 0.3  # 5.551115123125783e-17 (very close to 0 but not exactly)
```

* For a detailed explanation: [Python Floating Point Arithmetic](https://docs.python.org/3/tutorial/floatingpoint.html)

---

### 3. **Other Common Questions**

**Q: How do I convert between numbers?**

```python
int(3.7)   # 3
float(5)   # 5.0
complex(2, 3)  # (2+3j)
```

**Q: How to check the type of a number?**

```python
type(5)       # <class 'int'>
type(3.14)    # <class 'float'>
type(2+3j)    # <class 'complex'>
```

**Q: Can I perform arithmetic between ints and floats?**

* Yes, Python automatically **upcasts** to the more general type (float):

```python
5 + 2.5  # 7.5
```

**Q: How to round numbers?**

```python
round(3.14159, 2)  # 3.14
```

**Q: How to get remainder or quotient?**

```python
10 % 3   # 1 (remainder)
10 // 3  # 3 (floor division)
```

**Q: Are numbers immutable?**

* Yes, numbers cannot be changed after creation; operations create a **new number object**.
