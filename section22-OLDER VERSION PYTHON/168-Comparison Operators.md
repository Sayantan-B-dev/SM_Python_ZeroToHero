# 168-Comparison Operators

# ⚖️ Comparator Operators in Python 2 vs Python 3

### 1. **Classic cmp() Function**

* **Python 2** had a built-in function `cmp(a, b)` → returned:

  * `-1` if `a < b`
  * `0` if `a == b`
  * `1` if `a > b`

```python
# Python 2
print cmp(3, 5)   # -1
print cmp(5, 5)   # 0
print cmp(7, 5)   # 1
```

🚫 **Python 3:** `cmp()` was **removed**.
👉 Instead, you use **rich comparison operators** (`<`, `<=`, `==`, `!=`, `>=`, `>`) or `functools.cmp_to_key` for sorting.

---

### 2. **Backtick Operator (\`obj\`)**

* In **Python 2**, using backticks `` `obj` `` was the same as `repr(obj)` (a way to print the string representation of objects).
* Sometimes used in debugging or comparing stringified objects.

```python
# Python 2
print `123`       # '123'
print `{"a": 1}`  # "{'a': 1}"
```

🚫 **Python 3:** Backticks are **not allowed** (syntax error). Must use `repr(obj)` instead.

---

### 3. **Comparison Between Different Types**

* **Python 2** allowed comparison between **different data types** (though results were arbitrary and weird).

```python
# Python 2
print 5 < "hello"    # True or False depending on type ordering rules
print [] < {}        # True
```

* It worked because Python 2 gave types a **default ordering** when incomparable.

🚫 **Python 3:** Raises `TypeError` → you can’t compare unrelated types (`int` vs `str`, `list` vs `dict`).

---

✅ **Summary:**
The main comparator differences are:

| Feature                | Python 2                     | Python 3           |
| ---------------------- | ---------------------------- | ------------------ |
| `cmp()`                | Exists                       | Removed            |
| Backticks `` `obj` ``  | Allowed, same as `repr(obj)` | Removed            |
| Cross-type comparisons | Allowed (arbitrary)          | Raises `TypeError` |
