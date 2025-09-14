# 026-Lists in Python

---

### 1. **Definition**

* A **list** is an **ordered, mutable collection** of elements enclosed in square brackets `[]`.
* Elements can be of **any type** and mixed types are allowed.

```python
my_list = [1, 2, 3, "Python", 3.14]
```

---

### 2. **Indexing and Access**

* Lists are **indexed starting at 0**; negative indices count from the end.

```python
lst = [10, 20, 30, 40]
lst[0]    # 10
lst[-1]   # 40
```

* **Slicing works** similar to strings:

```python
lst[1:3]  # [20, 30]
lst[::-1] # [40, 30, 20, 10] → reversed
```

---

### 3. **Concatenation**

* Combine lists using `+` or `extend()`:

```python
a = [1, 2]
b = [3, 4]
c = a + b  # [1, 2, 3, 4]
a.extend(b)  # a = [1, 2, 3, 4]
```

---

### 4. **Mutating Lists**

* Lists are **mutable**, meaning elements can be changed:

```python
lst = [1, 2, 3]
lst[0] = 10  # [10, 2, 3]
```

---

### 5. **Common List Methods**

| Method         | Description                         |
| -------------- | ----------------------------------- |
| `append(x)`    | Adds element `x` at the end         |
| `insert(i, x)` | Inserts `x` at index `i`            |
| `pop()`        | Removes last element and returns it |
| `pop(i)`       | Removes element at index `i`        |
| `remove(x)`    | Removes first occurrence of `x`     |
| `sort()`       | Sorts list in ascending order       |
| `reverse()`    | Reverses the list in place          |
| `count(x)`     | Counts occurrences of `x`           |
| `index(x)`     | Returns first index of `x`          |
| `copy()`       | Returns a shallow copy              |
| `clear()`      | Removes all elements                |

---

### 6. **`None` as Placeholder**

* `None` can be used as a **placeholder** in lists:

```python
lst = [1, None, 3]
```

---

### 7. **Pros of Lists**

* Ordered → elements have a definite position.
* Mutable → can change, add, remove elements.
* Can store **mixed types**.
* Supports **powerful built-in methods**.

---

### 8. **Cons of Lists**

* Slower for **large-scale numeric computations** (use NumPy arrays).
* **Dynamic typing** → potential runtime errors if elements are of mixed types in some operations.
* Insertion/removal in the middle can be **slower** (O(n) time).

---

### 9. **Examples**

```python
lst = [3, 1, 4]
lst.append(2)       # [3, 1, 4, 2]
lst.pop()           # removes 2 → [3, 1, 4]
lst.sort()          # [1, 3, 4]
lst.reverse()       # [4, 3, 1]
```

---