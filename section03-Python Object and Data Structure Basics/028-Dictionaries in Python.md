# 028-Dictionaries in Python

---

### 1. **Definition and Syntax**

* A **dictionary** is an **unordered, mutable collection** of key-value pairs.
* Keys are **unique** and immutable; values can be any type.

```python
# Syntax
my_dict = {"name": "Alice", "age": 25, "is_student": True}
```

---

### 2. **Accessing Values**

* Access value by **key**:

```python
my_dict["name"]       # 'Alice'
```

* Use `get()` to avoid KeyError:

```python
my_dict.get("grade", "Not Found")  # 'Not Found'
```

---

### 3. **Accessing Keys and Values**

* `d.keys()` → returns all keys:

```python
my_dict.keys()  # dict_keys(['name', 'age', 'is_student'])
```

* `d.values()` → returns all values:

```python
my_dict.values()  # dict_values(['Alice', 25, True])
```

* `d.items()` → returns key-value pairs as tuples:

```python
my_dict.items()  # dict_items([('name','Alice'),('age',25),('is_student',True)])
```

---

### 4. **Mutating / Updating**

* Add or update a key-value pair:

```python
my_dict["grade"] = "A"  # add new
my_dict["age"] = 26      # update existing
```

* Delete a key-value pair:

```python
del my_dict["is_student"]
my_dict.pop("grade")      # removes and returns value
```

---

### 5. **Nested Dictionaries / With Other Data Structures**

```python
nested_dict = {
    "person1": {"name": "Alice", "age": 25},
    "person2": {"name": "Bob", "age": 30}
}

complex_dict = {
    "numbers": [1,2,3],
    "info": {"city": "NY", "zip": 10001}
}
```

* Access nested values:

```python
nested_dict["person1"]["name"]  # 'Alice'
complex_dict["numbers"][1]      # 2
```

---

### 6. **Stacking Calls / Chaining**

* Combine access calls for **nested structures**:

```python
data = {"a": {"b": {"c": 10}}}
data["a"]["b"]["c"]  # 10
```

---

### 7. **Common Dictionary Methods**

| Method              | Description                               |
| ------------------- | ----------------------------------------- |
| `get(key, default)` | Returns value or default if key not found |
| `keys()`            | Returns all keys                          |
| `values()`          | Returns all values                        |
| `items()`           | Returns key-value pairs as tuples         |
| `update(dict2)`     | Merge/update dictionary                   |
| `pop(key)`          | Remove key and return value               |
| `popitem()`         | Remove last inserted item (Python 3.7+)   |
| `clear()`           | Remove all items                          |
| `copy()`            | Shallow copy of dictionary                |

---

### 8. **Pros**

* Fast **lookup by key** (O(1) average).
* Mutable and flexible.
* Can store **nested structures** and mixed types.
* Keys can be strings, numbers, or tuples (immutable types).

---

### 9. **Cons**

* Unordered (before Python 3.7) → cannot rely on order (though from 3.7+, insertion order is preserved).
* Keys must be **immutable**; cannot use lists or dictionaries as keys.
* Memory overhead higher compared to lists for small datasets.
* Nested structures can become **hard to manage** without careful design.

---
