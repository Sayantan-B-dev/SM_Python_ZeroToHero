# 032-Booleans in Python

---

### 1. **Definition**

* A **Boolean** is a **data type** that can hold one of **two values**: `True` or `False`.
* Used to **control logic** in programs (conditions, loops, comparisons).

```python
a = True
b = False
```

---

### 2. **Boolean Values from Comparisons**

* Comparison operators return Boolean values:

```python
x = 5
y = 10

x == y   # False
x != y   # True
x > y    # False
x < y    # True
x >= 5   # True
y <= 5   # False
```

---

### 3. **Boolean from Logical Operators**

* `and`, `or`, `not`

```python
True and False   # False
True or False    # True
not True         # False
not False        # True

(x < y) and (y > 5)  # True
(x > y) or (y > 5)   # True
```

---

### 4. **Boolean from Built-in Functions**

* `bool()` converts values to Boolean:

```python
bool(0)        # False
bool(1)        # True
bool("")       # False
bool("Hello")  # True
bool([])       # False
bool([1,2,3])  # True
bool(None)     # False
```

---

### 5. **Boolean from Membership Operators**

* `in`, `not in`

```python
lst = [1, 2, 3]
2 in lst        # True
5 not in lst    # True

s = "Python"
"P" in s        # True
"p" in s        # False
```

---

### 6. **Boolean from Identity Operators**

* `is`, `is not`

```python
x = [1, 2, 3]
y = x
z = [1, 2, 3]

x is y      # True (same object)
x is z      # False (different object with same content)
x is not z  # True
```

---

### 7. **Examples of Expressions Returning Booleans**

```python
5 == 5       # True
10 < 20      # True
"abc" == "ABC" # False
len([1,2]) > 0 # True
bool(0)      # False
"Python" in "I love Python" # True
not False    # True
(3 > 2) and (2 < 1)  # False
```

---