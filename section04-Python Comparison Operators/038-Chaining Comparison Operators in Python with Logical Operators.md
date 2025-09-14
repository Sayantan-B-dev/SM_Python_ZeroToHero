# 038-Chaining Comparison Operators in Python with Logical Operators

---

## 🔹 Logical Comparison Operators in Python:

* `and` → True if **both** are True
* `or` → True if **at least one** is True
* `not` → Negates (flips) the boolean value

They are often used **with comparison operators (`==`, `<`, etc.)** or truthy/falsy values.

---

## 🔸 Truthy and Falsy Refresher

* **Falsy values**: `0`, `0.0`, `''`, `[]`, `{}`, `set()`, `None`, `False`
* **Everything else is truthy**

---

## 🔹 Examples with `and`

```python
print(5 > 2 and 10 > 5)   # True and True → True
print(5 > 2 and 10 < 5)   # True and False → False
print(0 and 100)          # 0 → Falsy → returns 0
print(100 and 200)        # Both truthy → returns 200 (last evaluated)
```

👉 Trick: `and` doesn’t always return `True`/`False`, it returns the **last evaluated operand**.

---

## 🔹 Examples with `or`

```python
print(5 > 2 or 10 < 5)    # True or False → True
print(0 or 100)           # 0 is falsy → returns 100
print(100 or 0)           # First truthy → returns 100
print([] or "Hello")      # [] is falsy → returns "Hello"
```

👉 Trick: `or` returns the **first truthy value**, or the last one if all falsy.

---

## 🔹 Examples with `not`

```python
print(not True)   # False
print(not 0)      # True (0 is falsy)
print(not 100)    # False (100 is truthy)
```

---

## 🔸 Tricky Interview Examples

### 1. Short-circuiting

```python
x = 0
print(x != 0 and 10/x)   # Safe: second part won’t run since x != 0 is False
```

👉 `and` short-circuits if the first condition is **False**, avoiding `ZeroDivisionError`.

---

### 2. `and` vs `or` return values

```python
print(3 and 5)   # 5 (last truthy)
print(0 and 5)   # 0 (first falsy)
print(3 or 5)    # 3 (first truthy)
print(0 or 5)    # 5 (first truthy after falsy)
```

---

### 3. Chained comparisons

```python
print(1 < 2 < 3)        # True (Python interprets as 1<2 and 2<3)
print(1 < 2 > 1)        # True (2 > 1 also checked)
print(1 < 2 == 2)       # True (both conditions hold)
```

👉 Python allows chaining, unlike many languages.

---

### 4. Boolean with containers

```python
print([] and "Python")   # [] → Falsy → []
print([1] and "Python")  # [1] → Truthy → "Python"
print([] or "Python")    # [] → Falsy → "Python"
```

---

### 5. `not` with tricky values

```python
print(not [])       # True (empty list is falsy)
print(not [0])      # False ([0] is non-empty list → truthy)
print(not '')       # True (empty string is falsy)
print(not ' ')      # False (space is a character → truthy)
```

---

### 6. Identity vs Equality trap

```python
print(True == 1)    # True (boolean is subclass of int)
print(False == 0)   # True
print(True is 1)    # False (different objects)
print([] == False)  # False (empty list ≠ False)
print(bool([]))     # False
```

---

### 7. Using logical ops in expressions

```python
x = 5
y = 10
max_val = x if x > y else y
print(max_val)         # 10

# Equivalent trick using or:
print((x > y and x) or y)  # y = 10
```

👉 Classic **ternary replacement** with `and`/`or`.

---

✅ **Summary for interviews**:

* `and` → last truthy or first falsy.
* `or` → first truthy or last falsy.
* `not` → always returns boolean.
* Be careful with **short-circuiting** and **truthy/falsy values**.
* `==` checks value, `is` checks identity.

---

Perfect — let’s go deep into **chaining comparison operators** in Python, since it’s both elegant and an **interview favorite**.

---

# 🔹 Chaining Comparison Operators

In most languages (like C/Java), you’d write:

```python
if (1 < x and x < 10):
    ...
```

But in **Python**, you can chain comparisons directly:

```python
if 1 < x < 10:
    ...
```

This works because Python evaluates it as:

```python
(1 < x) and (x < 10)
```

---

## ✅ Examples

```python
print(1 < 2 < 3)      # True → (1 < 2 and 2 < 3)
print(1 < 2 > 1)      # True → (1 < 2 and 2 > 1)
print(1 == 1 == 1)    # True → (1 == 1 and 1 == 1)
print(1 == 2 == 3)    # False
```


---

## 🔹 More Advanced Examples

### 1. Multiple inequalities

```python
x = 50
print(0 < x < 100)     # True → is x between 0 and 100?
```

---

### 2. Mixing different operators

```python
x = 10
print(5 < x <= 10)     # True → both hold
print(5 < x != 7)      # True → x not equal to 7
```

---

### 3. With equality

```python
y = 5
print(1 <= y <= 5)     # True
print(1 <= y < 5)      # False
```

---

### 4. Complex chaining

```python
print(1 < 2 < 3 < 4)   # True → all comparisons valid
print(1 < 2 < 2 < 3)   # False → 2 < 2 is False
```

---

### 5. Mixing `is`

```python
a = b = [1,2]
c = [1,2]

print(a is b is not c)  
# True → (a is b and b is not c)
```

---

### 6. With booleans

```python
print(True == 1 < 2)   # True → (True == 1 and 1 < 2)
```

---

## 🔸 Tricky Interview Questions

1. **Why is this True?**

```python
print(0 < 1 == True)  
```

✔ Interpreted as `(0 < 1) and (1 == True)` → True

---

2. **Why is this False?**

```python
print(0 == False < 1)  
```

✔ Interpreted as `(0 == False) and (False < 1)` → True and True → **True**
(Trick: Actually prints `True` 🤯 because `False < 1 → 0 < 1 → True`)

---

3. **String comparisons**

```python
print("a" < "b" < "z")   # True (lexicographic)
print("abc" < "abd" < "zzz")  # True
```

---

4. **Floating point edge case**

```python
print(0.1 + 0.2 == 0.3)   # False (floating-point precision)
print(0 < 0.1 + 0.2 < 0.3) # False → (0.30000000000000004 < 0.3) is False
```

---

## ⚖️ Pros of Chaining

* Cleaner, more **mathematical** syntax (`a < b < c` looks natural).
* Avoids repeating variables (`x` written once instead of twice).
* Can chain **3+ comparisons** elegantly.

## ❌ Cons / Pitfalls

* Can be **misleading** for beginners (like `0 < 1 == True`).
* Harder to debug when **mixing operators**.
* Less explicit than writing `and` in some contexts.

---

✅ **Key takeaway for interviews**:

* Python chains comparisons like math: `a < b < c → (a < b) and (b < c)`
* Works with all comparison operators (`<, <=, ==, !=, is, in`)
* Be careful with **truthy/falsy traps** (`True == 1`, `False == 0`).

---

