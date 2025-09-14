# 029-Dictionaries - FAQ

---

### 1. **What is a dictionary?**

* A **dictionary** is an **unordered, mutable collection** of key-value pairs.
* Keys must be **unique and immutable**; values can be any type.

```python
my_dict = {"name": "Alice", "age": 25}
```

---

### 2. **How do I access a value?**

* Use the key:

```python
my_dict["name"]  # 'Alice'
```

* Or `get()` to avoid KeyError:

```python
my_dict.get("grade", "Not Found")  # 'Not Found'
```

---

### 3. **How do I add or update items?**

```python
my_dict["grade"] = "A"  # add new key
my_dict["age"] = 26     # update existing
```

---

### 4. **How do I remove items?**

```python
del my_dict["grade"]       # delete by key
my_dict.pop("age")         # remove and return value
my_dict.popitem()          # remove last inserted item (Python 3.7+)
my_dict.clear()            # remove all items
```

---

### 5. **How do I access all keys, values, or items?**

```python
my_dict.keys()    # dict_keys(['name', 'age'])
my_dict.values()  # dict_values(['Alice', 26])
my_dict.items()   # dict_items([('name','Alice'),('age',26)])
```

---

### 6. **Can a dictionary store nested structures?**

* Yes, dictionaries can contain **other dictionaries, lists, or mixed data types**:

```python
nested = {"person": {"name": "Alice", "age": 25}, "hobbies": ["reading", "coding"]}
nested["person"]["name"]  # 'Alice'
nested["hobbies"][1]      # 'coding'
```

---

### 7. **What are immutable keys?**

* Only **immutable types** can be dictionary keys, e.g., strings, numbers, tuples.
* Lists, sets, or dictionaries cannot be keys.

---

### 8. **How do I copy a dictionary?**

* Shallow copy:

```python
copy_dict = my_dict.copy()
```

* Avoid `=` if you want a true copy (otherwise both reference same dictionary).

---

### 9. **Can I iterate through a dictionary?**

```python
for key in my_dict:
    print(key, my_dict[key])

for key, value in my_dict.items():
    print(key, value)
```

---

### 10. **What are common mistakes?**

* Accessing a non-existent key without `get()` → `KeyError`.
* Using mutable types (like list) as keys → `TypeError`.
* Confusing **keys and values** when iterating.

---