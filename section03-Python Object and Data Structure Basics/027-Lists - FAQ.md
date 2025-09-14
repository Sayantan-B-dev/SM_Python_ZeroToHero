# 027-Lists - FAQ

---

### 1. **What is a list?**

* A **list** is an **ordered, mutable collection** of elements, enclosed in square brackets `[]`.
* Can store **any data type**, including other lists (nested lists).

```python
my_list = [1, 2, "Python", 3.14, [5, 6]]
```

---

### 2. **How do I access elements?**

* **Indexing**:

```python
lst = [10, 20, 30]
lst[0]    # 10
lst[-1]   # 30
```

* **Slicing**:

```python
lst[0:2]  # [10, 20]
lst[::-1] # [30, 20, 10]
```

---

### 3. **How do I add elements?**

* `append()` → add at end:

```python
lst.append(40)  # [10, 20, 30, 40]
```

* `insert(index, value)` → add at specific position:

```python
lst.insert(1, 15)  # [10, 15, 20, 30, 40]
```

* `extend(iterable)` → add multiple elements:

```python
lst.extend([50, 60])  # [10, 15, 20, 30, 40, 50, 60]
```

---

### 4. **How do I remove elements?**

* `pop()` → removes last element (or by index):

```python
lst.pop()    # removes 60
lst.pop(1)   # removes element at index 1 (15)
```

* `remove(value)` → removes first occurrence of value:

```python
lst.remove(20)  # removes 20
```

* `clear()` → removes all elements:

```python
lst.clear()  # []
```

---

### 5. **How do I sort or reverse a list?**

```python
lst = [3, 1, 4, 2]
lst.sort()       # [1, 2, 3, 4]
lst.sort(reverse=True)  # [4, 3, 2, 1]
lst.reverse()    # [1, 2, 3, 4] → reverse current order
```

---

### 6. **Can a list contain `None`?**

* Yes, `None` can be used as a **placeholder**:

```python
lst = [1, None, 3]
```

---

### 7. **How do I copy a list?**

* Shallow copy:

```python
lst2 = lst.copy()
```

* Avoid using `=` for copying → it **creates a reference, not a new list**:

```python
lst2 = lst  # lst2 points to the same list as lst
```

---

### 8. **Can lists store mixed data types?**

* Yes, lists can store integers, floats, strings, booleans, or even other lists:

```python
lst = [1, "Hello", 3.14, True, [5,6]]
```

---

### 9. **Are lists mutable?**

* Yes, you can **change, add, or remove elements**.
* Example:

```python
lst[0] = 100  # mutate first element
```

---

### 10. **Common mistakes**

* Trying to index out-of-range → `IndexError`.
* Forgetting lists are mutable → methods like `append()` **change the original list**.
* Using `+` creates a **new list**, `extend()` modifies in place.

---