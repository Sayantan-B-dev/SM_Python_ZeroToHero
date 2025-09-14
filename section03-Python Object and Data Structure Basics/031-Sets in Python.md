# 031-Sets in Python

---

### 1. **Definition**

* A **set** is an **unordered collection** of **unique elements**.
* Defined using curly braces `{}` or the `set()` constructor.
* **Duplicates are automatically removed**.

```python
# Examples
s1 = {1, 2, 3, 4}
s2 = set([1, 2, 2, 3])  # converts list to set → {1, 2, 3}
s3 = set("hello")        # {'h', 'e', 'l', 'o'} → duplicates removed
```

---

### 2. **Properties**

* **Unordered** → no indexing or slicing.
* **Mutable** → elements can be added or removed.
* **Elements must be immutable** → cannot store lists or dictionaries as elements.

---

### 3. **Adding Elements**

```python
s = {1, 2, 3}
s.add(4)          # {1, 2, 3, 4}
s.update([5, 6])  # {1, 2, 3, 4, 5, 6} → can add multiple elements
```

---

### 4. **Removing Elements**

```python
s.remove(3)  # removes 3, KeyError if not found
s.discard(10) # removes 10 if exists, does nothing if not
s.pop()       # removes a random element
s.clear()     # removes all elements
```

---

### 5. **Set Operations**

* **Union** → combine sets:

```python
a = {1, 2, 3}
b = {3, 4, 5}
a | b       # {1, 2, 3, 4, 5}
a.union(b)  # same
```

* **Intersection** → common elements:

```python
a & b          # {3}
a.intersection(b)  # same
```

* **Difference** → elements in a but not in b:

```python
a - b          # {1, 2}
a.difference(b)  # same
```

* **Symmetric Difference** → elements in either but not both:

```python
a ^ b           # {1, 2, 4, 5}
a.symmetric_difference(b)  # same
```

---

### 6. **Converting a List to a Set**

```python
lst = [1, 2, 2, 3, 4, 4]
unique_set = set(lst)  # {1, 2, 3, 4}
```

---

### 7. **Pros**

* Automatically **removes duplicates**.
* Supports **fast membership testing** (`in`).
* Useful for **set operations** (union, intersection, difference).

---

### 8. **Cons**

* **Unordered** → no indexing, slicing, or ordering.
* Only immutable elements allowed.
* Random order → not suitable if **order matters**.

---