# 030-Tuples with Python

---

### 1. **Definition**

* A **tuple** is an **ordered, immutable collection** of elements.
* Elements can be of **any type**, and duplicates are allowed.
* Immutable → **cannot change elements after creation**.
* Defined using parentheses `()` (or without parentheses in some contexts).

```python
# Examples
t1 = (1, 2, 3)
t2 = ("Python", 3.14, True)
t3 = 1, 2, 3  # parentheses optional
```

---

### 2. **Indexing and Access**

* Access elements **like lists**, using 0-based indexing:

```python
t = (10, 20, 30, 40)
t[0]    # 10
t[-1]   # 40
```

* **Slicing works** as in lists:

```python
t[1:3]   # (20, 30)
t[::-1]  # (40, 30, 20, 10) → reversed
```

---

### 3. **Tuples are Immutable**

* You **cannot add, remove, or change elements** after creation:

```python
t[0] = 100  # ❌ TypeError
t.append(50)  # ❌ AttributeError
```

---

### 4. **Tuple Methods**

* Tuples have very few methods because of immutability:
  \| Method       | Description |
  \|-------------|-------------|
  \| `count(x)`   | Returns number of occurrences of `x` |
  \| `index(x)`   | Returns index of first occurrence of `x` |

```python
t = (1, 2, 3, 2)
t.count(2)  # 2
t.index(3)  # 2
```

---

### 5. **Single Element Tuple**

* Must include a **trailing comma**:

```python
single = (5,)  # tuple
not_tuple = (5)  # integer
```

---

### 6. **Nested Tuples**

* Tuples can contain other tuples or other data types:

```python
nested = (1, 2, (3, 4))
nested[2][1]  # 4
```

---

### 7. **Pros**

* **Immutable** → safer for fixed data.
* Can be used as **dictionary keys** (lists cannot).
* Slightly **faster than lists** for iteration.
* Preserve data integrity in programs where **data should not change**.

---

### 8. **Cons**

* Cannot modify elements → less flexible than lists.
* Limited methods → no append, remove, or sort.
* Not ideal for dynamic data structures.

---

### 9. **Tuple vs List Quick Comparison**

| Feature    | Tuple                       | List                                          |
| ---------- | --------------------------- | --------------------------------------------- |
| Mutability | Immutable                   | Mutable                                       |
| Methods    | count, index                | Many methods (append, pop, sort…)             |
| Speed      | Slightly faster             | Slightly slower                               |
| Use Case   | Fixed data, dictionary keys | Dynamic collections, frequently changing data |

---