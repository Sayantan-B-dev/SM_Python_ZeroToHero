# 074-Object Oriented Programming - Introduction

## 1. Naming Conventions

Python uses **different naming styles** for readability and standardization:

| Style                         | Example          | Usage                                     |
| ----------------------------- | ---------------- | ----------------------------------------- |
| **snake\_case**               | `my_variable`    | Variables, functions, method names        |
| **CamelCase / PascalCase**    | `MyClassName`    | Class names                               |
| **UPPERCASE**                 | `CONSTANT_VALUE` | Constants                                 |
| **Leading underscore `_var`** | `_private_var`   | Internal/private variables                |
| **Double underscore `__var`** | `__mangled_var`  | Name mangling for class-private variables |

**Example:**

```python
class MyStudent:
    def __init__(self, student_name):
        self.student_name = student_name
```

---

## 2. Method vs Function

* **Function:** Defined outside a class, standalone.

```python
def greet(name):
    return f"Hello {name}"
```

* **Method:** Defined inside a class, acts on class objects.

```python
class Person:
    def greet(self):
        return f"Hello {self.name}"
```

**Key Differences:**

| Aspect        | Function   | Method                     |
| ------------- | ---------- | -------------------------- |
| Location      | Standalone | Inside class               |
| Access        | Global     | Requires instance (`self`) |
| Implicit args | None       | First arg is `self`        |

---

## 3. `__init__` Method

* Called **automatically when an object is created**.
* Used to **initialize attributes** of the object.
* Example:

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand  # connecting parameter to self
        self.model = model

c1 = Car("Toyota", "Corolla")
print(c1.brand, c1.model)
```

**Output:**

```
Toyota Corolla
```

* `__init__` **does not return anything**. It only initializes object state.

---

## 4. What is `self`?

* `self` represents the **instance of the class**.
* Used to access instance variables and methods inside the class.
* **Mandatory** as the first parameter in instance methods.

**Example:**

```python
class Person:
    def __init__(self, name):
        self.name = name  # connects parameter 'name' to instance variable

    def greet(self):
        return f"Hello, I am {self.name}"

p = Person("Alice")
print(p.greet())  # Hello, I am Alice
```

* Without `self`, Python will not know which object’s attribute to access.

---

## 5. Connecting Parameters to `self`

* **Pattern:** `self.attribute = parameter` inside `__init__`
* This **binds the input values to the object**.

**Example:**

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s = Student("Shayantani", 26)
print(s.name, s.age)
```

**Output:**

```
Shayantani 26
```

* Now `s.name` and `s.age` are tied to this specific object.

---

## 6. Method Usage with `self`

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius**2

c = Circle(5)
print(c.area())  # 78.5
```

* `area()` uses **instance variable** `self.radius`.
* Each object can have **different `radius`** but use the same method.

---

## 7. Z / **Z** Methods (Magic or Dunder Methods)

* Methods surrounded by **double underscores**: `__init__`, `__str__`, `__len__`, `__add__`.
* Used for **special behavior** in Python.

**Example:**

```python
class Person:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Person: {self.name}"

p = Person("Alice")
print(p)  # Person: Alice, automatically calls __str__()
```

* `__init__` → initialize object
* `__str__` → define string representation

---

## 8. Summary

1. **Naming Conventions:** Snake\_case for variables/methods, CamelCase for classes, UPPERCASE for constants.
2. **Function vs Method:** Function is standalone, Method belongs to a class and uses `self`.
3. **`__init__`:** Automatic constructor, connects parameters to object attributes.
4. **`self`:** Represents instance, mandatory in instance methods, required to access attributes.
5. **Parameter → `self` Binding:** `self.attr = parameter` ensures object stores its own data.
6. **Magic Methods:** Dunder methods like `__init__`, `__str__`, `__len__` provide special object behavior.

---