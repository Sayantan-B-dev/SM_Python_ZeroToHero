# 153-Advanced Sets

# 📝 Python Advanced Set Methods Cheat Sheet

A **set** in Python is an **unordered, mutable collection** of unique elements.

```python
s = {1, 2, 3}
```

---

## 🔹 1. Adding & Removing Elements

| Method             | Example           | Effect                                             |
| ------------------ | ----------------- | -------------------------------------------------- |
| `add(x)`           | `s.add(4)`        | Adds element `4` (if not present)                  |
| `update(iterable)` | `s.update([4,5])` | Adds multiple elements from iterable               |
| `discard(x)`       | `s.discard(2)`    | Removes element `2` if exists (no error if absent) |
| `remove(x)`        | `s.remove(2)`     | Removes element `2`, raises **KeyError** if absent |
| `pop()`            | `s.pop()`         | Removes and returns a random element               |
| `clear()`          | `s.clear()`       | Removes all elements                               |

---

## 🔹 2. Copying

| Method   | Example              | Effect                                |
| -------- | -------------------- | ------------------------------------- |
| `copy()` | `new_set = s.copy()` | Creates a **shallow copy** of the set |

---

## 🔹 3. Set Operations

Python supports **mathematical set operations**.

### ➡ Difference

| Method                     | Example                       | Result                           |
| -------------------------- | ----------------------------- | -------------------------------- |
| `difference(other)`        | `{1,2,3}.difference({2,3,4})` | `{1}`                            |
| `difference_update(other)` | `s.difference_update({2})`    | Removes common elements from `s` |

---

### ➡ Intersection

| Method                       | Example                         | Result                    |
| ---------------------------- | ------------------------------- | ------------------------- |
| `intersection(other)`        | `{1,2,3}.intersection({2,3,4})` | `{2,3}`                   |
| `intersection_update(other)` | `s.intersection_update({2,3})`  | Keeps only `{2,3}` in `s` |

---

### ➡ Union

| Method          | Example              | Result              |
| --------------- | -------------------- | ------------------- |
| `union(other)`  | `{1,2}.union({2,3})` | `{1,2,3}`           |
| `update(other)` | `s.update({3,4})`    | Adds `{3,4}` to `s` |

---

### ➡ Symmetric Difference (XOR of sets)

| Method                               | Example                                | Result                   |
| ------------------------------------ | -------------------------------------- | ------------------------ |
| `symmetric_difference(other)`        | `{1,2,3}.symmetric_difference({3,4})`  | `{1,2,4}`                |
| `symmetric_difference_update(other)` | `s.symmetric_difference_update({2,3})` | Updates `s` with `{1,4}` |

---

## 🔹 4. Set Relations

| Method              | Example                   | Result |
| ------------------- | ------------------------- | ------ |
| `isdisjoint(other)` | `{1,2}.isdisjoint({3,4})` | `True` |
| `issubset(other)`   | `{1,2}.issubset({1,2,3})` | `True` |
| `issuperset(other)` | `{1,2,3}.issuperset({2})` | `True` |

---

## 🔹 5. Operators Equivalent

Python provides **symbols** for common set operations:

| Operation            | Method Equivalent           | Example         | Result  |           |
| -------------------- | --------------------------- | --------------- | ------- | --------- |
| Union                | `s.union(t)`                | \`{1,2}         | {2,3}\` | `{1,2,3}` |
| Intersection         | `s.intersection(t)`         | `{1,2} & {2,3}` | `{2}`   |           |
| Difference           | `s.difference(t)`           | `{1,2} - {2,3}` | `{1}`   |           |
| Symmetric Difference | `s.symmetric_difference(t)` | `{1,2} ^ {2,3}` | `{1,3}` |           |

---

## 🔹 6. Examples in Action

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a.union(b))                # {1,2,3,4,5,6}
print(a.intersection(b))         # {3,4}
print(a.difference(b))           # {1,2}
print(a.symmetric_difference(b)) # {1,2,5,6}

a.update(b)                      
print(a) # {1,2,3,4,5,6}
```

---

# ✅ Takeaways

* Use `add()` for single, `update()` for multiple.
* `remove()` vs `discard()`: remove errors if element missing, discard doesn’t.
* Mathematical operators (`|`, `&`, `-`, `^`) are **shortcuts**.
* `issubset()`, `issuperset()`, `isdisjoint()` are useful in interview set relation problems.

---