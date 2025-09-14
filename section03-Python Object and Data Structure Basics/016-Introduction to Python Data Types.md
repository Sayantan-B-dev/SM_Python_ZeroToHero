# 016-Introduction to Python Data Types



Python provides several **built-in data types** to store and manipulate data. Here's a detailed overview:

---

### 1. **Numbers**

* **int** → Integer values

  ```python
  a = 10
  ```
* **float** → Decimal numbers

  ```python
  b = 3.14
  ```
* **complex** → Complex numbers with real and imaginary parts

  ```python
  c = 2 + 3j
  ```

---

### 2. **String (`str`)**

* Sequence of characters.
* Can be enclosed in single `'...'`, double `"..."`, or triple quotes `'''...'''`.

```python
name = "Python"
```

* **Common operations:**

  * Concatenation: `"Hello " + "World"`
  * Repetition: `"Hi" * 3` → `'HiHiHi'`
  * Slicing: `"Python"[0:4]` → `'Pyth'`

---

### 3. **List (`list`)**

* Ordered, mutable (changeable), allows duplicates.
* Defined using square brackets `[]`.

```python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "orange"  # Lists are mutable
```

* **Common methods:** `append()`, `insert()`, `remove()`, `pop()`, `sort()`, `reverse()`.

---

### 4. **Tuple (`tuple`)**

* Ordered, **immutable** (cannot be changed), allows duplicates.
* Defined using parentheses `()`.

```python
colors = ("red", "green", "blue")
```

* **Access elements:** `colors[0]` → `'red'`
* Can be converted to a list if modification is needed:

```python
list(colors)
```

---

### 5. **Dictionary (`dict`)**

* Unordered, mutable collection of **key-value pairs**.
* Keys must be unique; values can be duplicated.
* Defined using curly braces `{}`.

```python
person = {"name": "John", "age": 25, "city": "Kolkata"}
print(person["name"])  # Access value by key
```

* **Common methods:** `keys()`, `values()`, `items()`, `get()`, `pop()`.

---

### 6. **Set (`set`)**

* Unordered, **mutable**, no duplicate elements.
* Defined using curly braces `{}` or `set()`.

```python
numbers = {1, 2, 3, 3, 4}  # Duplicate 3 is removed → {1, 2, 3, 4}
```

* **Operations:** union (`|`), intersection (`&`), difference (`-`).
* Useful for **unique collections** and **mathematical set operations**.

---

### 7. **Boolean (`bool`)**

* Represents **True** or **False**.

```python
is_active = True
```

* Often results from comparison operations:

```python
5 > 3  # True
```

---

### 8. **NoneType (`None`)**

* Represents **no value** or **null**.

```python
result = None
```

---

### 9. **Object / Custom Classes**

* Everything in Python is an object.
* You can create **custom data types** using classes:

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

my_car = Car("Tesla", "Model S")
print(my_car.brand)  # Tesla
```

---

### **Summary Table**

| Data Type           | Mutable | Ordered | Duplicates Allowed    |
| ------------------- | ------- | ------- | --------------------- |
| int, float, complex | No      | Yes     | N/A                   |
| str                 | No      | Yes     | Yes                   |
| list                | Yes     | Yes     | Yes                   |
| tuple               | No      | Yes     | Yes                   |
| dict                | Yes     | No\*    | Keys: No, Values: Yes |
| set                 | Yes     | No      | No                    |
| bool                | No      | N/A     | N/A                   |
| None                | No      | N/A     | N/A                   |
| object              | Yes     | Yes     | Depends               |

---


