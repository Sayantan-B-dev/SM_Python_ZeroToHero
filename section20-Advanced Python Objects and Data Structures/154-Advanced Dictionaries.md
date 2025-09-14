# 154-Advanced Dictionaries

# 📝 Advanced Dictionaries in Python

Dictionaries are **unordered, mutable key-value stores**. Keys must be immutable (like strings, numbers, tuples).

---

## 🔹 1. Dictionary Comprehensions

Like list comprehensions, but for key-value pairs.

```python
# Basic comprehension
squares = {x: x**2 for x in range(5)}
print(squares)  # {0:0, 1:1, 2:4, 3:9, 4:16}

# With zip()
d = {k: v**2 for k, v in zip(['a','b'], range(2))}
print(d)  # {'a':0, 'b':1}

# Conditional comprehension
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}
print(even_squares)  # {0:0, 2:4, 4:16, 6:36, 8:64}
```

---

## 🔹 2. Dictionary Iteration Methods (Python 2 vs Python 3)

Older Python versions had methods like:

* `iteritems()`, `iterkeys()`, `itervalues()` → Returned **iterators** in Python 2.
* `viewitems()`, `viewkeys()`, `viewvalues()` → Returned **views** (dynamic, reflected changes).

### ✅ In Python 3, we use:

| Modern Method | Equivalent to                   | Returns                                           |
| ------------- | ------------------------------- | ------------------------------------------------- |
| `d.items()`   | `iteritems()` / `viewitems()`   | A dynamic **view object** of `(key, value)` pairs |
| `d.keys()`    | `iterkeys()` / `viewkeys()`     | A dynamic view of keys                            |
| `d.values()`  | `itervalues()` / `viewvalues()` | A dynamic view of values                          |

Example:

```python
d = {"a": 1, "b": 2, "c": 3}

# Iterating keys
for k in d.keys():
    print(k)  # a, b, c

# Iterating values
for v in d.values():
    print(v)  # 1, 2, 3

# Iterating key-value pairs
for k, v in d.items():
    print(k, v)  # (a,1), (b,2), (c,3)
```

---

## 🔹 3. Useful Built-in Methods

| Method                   | Example                       | Explanation                                            |
| ------------------------ | ----------------------------- | ------------------------------------------------------ |
| `get(k, default)`        | `d.get("x", 0)`               | Safe key lookup                                        |
| `pop(k, default)`        | `d.pop("b", None)`            | Remove and return value                                |
| `popitem()`              | `d.popitem()`                 | Removes and returns an arbitrary `(k,v)`               |
| `setdefault(k, default)` | `d.setdefault("z", 99)`       | Returns value if exists, else sets and returns default |
| `update(other)`          | `d.update({"d":4})`           | Merge dicts                                            |
| `fromkeys(keys, value)`  | `dict.fromkeys(["x","y"], 0)` | Creates dict with same value                           |

---

## 🔹 4. Dictionary Views are Dynamic

```python
d = {"x": 10, "y": 20}
keys = d.keys()
print(keys)  # dict_keys(['x','y'])

d["z"] = 30
print(keys)  # dict_keys(['x','y','z']) → Updated live!
```

---

## 🔹 5. Advanced Tricks

### Swapping keys and values

```python
d = {"a":1, "b":2, "c":3}
swapped = {v: k for k, v in d.items()}
print(swapped)  # {1:'a', 2:'b', 3:'c'}
```

### Counting frequency with comprehension

```python
text = "banana"
freq = {ch: text.count(ch) for ch in set(text)}
print(freq)  # {'b':1, 'a':3, 'n':2}
```

### Nested dictionary comprehension

```python
nested = {i: {j: i*j for j in range(3)} for i in range(3)}
print(nested)
# {0:{0:0,1:0,2:0}, 1:{0:0,1:1,2:2}, 2:{0:0,1:2,2:4}}
```

---

# ✅ Takeaways

* **Comprehensions**: Powerful for one-liner dict creation.
* **`items()`, `keys()`, `values()`** replaced `iter*` and `view*` methods in Python 3.
* Dict views are **dynamic** (auto-update when dict changes).
* Use `get()`, `setdefault()`, and `update()` for safer operations.
* Dict comprehensions + zip = elegant dict building.

---