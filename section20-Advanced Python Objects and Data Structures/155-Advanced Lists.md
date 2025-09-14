# 155-Advanced Lists

# 📝 Advanced Lists in Python

A **list** is an **ordered, mutable collection** of elements.

```python
lst = [10, 20, 30, 40]
```

---

## 🔹 1. Adding Elements

| Method               | Example               | Effect                                      |
| -------------------- | --------------------- | ------------------------------------------- |
| `append(x)`          | `lst.append(50)`      | Adds `50` to the **end** of the list        |
| `extend(iterable)`   | `lst.extend([60,70])` | Adds all elements from iterable to the list |
| `insert(index, obj)` | `lst.insert(1, 15)`   | Inserts `15` at **index 1**, shifts others  |

**Example:**

```python
lst = [10,20]
lst.append(30)       # [10,20,30]
lst.extend([40,50])  # [10,20,30,40,50]
lst.insert(2,25)     # [10,20,25,30,40,50]
```

---

## 🔹 2. Removing Elements

| Method          | Example          | Effect                               |
| --------------- | ---------------- | ------------------------------------ |
| `pop()`         | `lst.pop()`      | Removes **last element**, returns it |
| `pop(index)`    | `lst.pop(1)`     | Removes element at **index 1**       |
| `remove(value)` | `lst.remove(25)` | Removes **first occurrence** of 25   |
| `clear()`       | `lst.clear()`    | Removes all elements                 |

**Example:**

```python
lst = [10,20,25,30]
lst.pop()       # returns 30, lst=[10,20,25]
lst.pop(1)      # returns 20, lst=[10,25]
lst.remove(25)  # lst=[10]
lst.clear()     # lst=[]
```

---

## 🔹 3. Searching & Counting

| Method         | Example         | Effect                                                     |
| -------------- | --------------- | ---------------------------------------------------------- |
| `index(value)` | `lst.index(20)` | Returns **first index** of value (ValueError if not found) |
| `count(value)` | `lst.count(20)` | Counts occurrences of value                                |
| `in` keyword   | `20 in lst`     | Returns True/False if element exists                       |

---

## 🔹 4. Sorting & Reversing

| Method               | Example                                         | Effect                         |
| -------------------- | ----------------------------------------------- | ------------------------------ |
| `sort()`             | `lst.sort()`                                    | Sorts list in-place ascending  |
| `sort(reverse=True)` | `lst.sort(reverse=True)`                        | Descending sort                |
| `sorted(lst)`        | Returns **new sorted list**, original unchanged |                                |
| `reverse()`          | `lst.reverse()`                                 | Reverses the list **in-place** |

**Example:**

```python
lst = [3,1,4,2]
lst.sort()         # [1,2,3,4]
lst.sort(reverse=True)  # [4,3,2,1]
lst.reverse()      # [1,2,3,4] (reverse of current list)
sorted(lst)        # returns [1,2,3,4] but lst unchanged
```

---

## 🔹 5. Other Useful Methods

| Method                  | Example                                           | Effect                             |
| ----------------------- | ------------------------------------------------- | ---------------------------------- |
| `copy()`                | `lst2 = lst.copy()`                               | Creates a shallow copy of the list |
| `len(lst)`              | `len(lst)`                                        | Number of elements                 |
| `max(lst)` / `min(lst)` | Returns largest / smallest element                |                                    |
| `sum(lst)`              | Returns sum of elements (works for numeric lists) |                                    |

---

## 🔹 6. Advanced Tricks

### List comprehension

```python
lst = [x**2 for x in range(5)]  # [0,1,4,9,16]
```

### Filter + map

```python
lst = [10, 15, 20, 25]
even = list(filter(lambda x: x%2==0, lst))       # [10,20]
squared = list(map(lambda x: x**2, lst))        # [100,225,400,625]
```

### Using `enumerate()` with lists

```python
lst = ["a","b","c"]
for i, val in enumerate(lst):
    print(i,val)
# 0 a
# 1 b
# 2 c
```

---

# ✅ Takeaways

* **Adding**: `append`, `extend`, `insert`
* **Removing**: `pop`, `remove`, `clear`
* **Searching**: `index`, `count`, `in`
* **Sorting**: `sort`, `reverse`, `sorted`
* **Copying**: `copy()`
* **Functional tricks**: list comprehension, `map`, `filter`, `enumerate`

---