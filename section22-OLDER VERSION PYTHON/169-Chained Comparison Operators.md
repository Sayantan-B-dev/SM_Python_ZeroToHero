# 169-Chained Comparison Operators

# 🔗 Chained Comparators in Python

### ✅ 1. What Are Chained Comparisons?

Both **Python 2 and Python 3** allow chaining of comparison operators:

```python
x = 5
print(1 < x < 10)   # True
print(10 < x < 20)  # False
```

This works the same in both versions — Python checks **step by step** (`1 < x and x < 10`).

---

### ⚠️ 2. The Difference

The key difference isn’t chaining itself (that exists in both), but **how Python 2 handled invalid comparisons**:

* **Python 2** allowed comparisons between **different, unrelated types**:

```python
print(1 < "hello" < [3,4])   # No error in Python 2, but result is arbitrary
```

* **Python 3** does **not** allow this:

```python
print(1 < "hello" < [3,4])   # ❌ TypeError
```

So in **Python 2**, you could create weird chained comparisons mixing ints, strings, lists, etc.
In **Python 3**, those raise an error.

---

### ✅ 3. Example of Difference

```python
# Python 2
print(0 < "a" < [1, 2])   # Allowed, though meaningless

# Python 3
print(0 < "a" < [1, 2])   # TypeError: '<' not supported
```

---

### 🔑 Summary

* **Chained comparators (`1 < x < 10`) exist in both Python 2 and 3.**
* The **only difference** → Python 2 allowed **cross-type chained comparisons** (nonsense but legal), Python 3 makes them **illegal** with `TypeError`.

---