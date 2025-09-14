# 167-Objects and Data Structures Assessment - Solutions

1. **Quick recap of Python 2’s impact on data structures**
2. **Common problems people faced when using Python 2 with data structures**

---

# 🐍 Data Structure Problems in Python 2

### 1. **Integer Division Issue**

* In Python 2, `/` does **floor division** for integers.
* This caused bugs in algorithms using lists, arrays, or tree/graph traversal (like averaging, indexing).

```python
# Python 2
print 5/2   # 2 (wrong if you expected 2.5)

# Python 3
print(5/2)  # 2.5
```

---

### 2. **Unicode vs ASCII Strings**

* Strings default to **ASCII**.
* Caused problems in storing/retrieving text in **dicts, sets, lists**.

```python
# Python 2
s = "café"   # error unless marked u"café"
```

---

### 3. **`range()` vs `xrange()`**

* `range()` returned a **list**, which wasted memory on large loops.
* `xrange()` was memory-efficient (like Python 3’s `range`).
* Algorithms with large iterations (sorting, searching, BFS/DFS) could run out of memory.

---

### 4. **Dictionary Iteration**

* `dict.keys()`, `dict.values()`, `dict.items()` returned **lists** in Python 2.
* On huge datasets, this consumed a lot of memory.
* Python 3 returns iterators by default (lazy evaluation, more efficient).

---

### 5. **Error Handling Syntax**

* Handling exceptions with data structure operations (like missing keys in dicts, empty stacks/queues) was more confusing:

```python
# Python 2
try:
    x = mydict['key']
except KeyError, e:
    print e
```

vs Python 3:

```python
except KeyError as e:
    print(e)
```

---

### 6. **Input Handling**

* `input()` evaluated the input, which often broke when testing data structures interactively.
* `raw_input()` was needed for safe string input.

```python
# Python 2
x = input()      # if you type "1+2", it runs as 3 (dangerous!)
s = raw_input()  # safe string
```

---

✅ **Summary:**
Data structure problems in Python 2 mostly came from:

* Wrong integer division
* Memory-heavy `range()` and dict/list handling
* ASCII string limitations
* Different input/exception handling

---