# 078-Object Oriented Programming - Special (MagicDunder) Methods

## 1. What are Special / Dunder Methods?

* **Special methods** start and end with double underscores: `__method__`.
* Also called **magic methods**.
* They allow **custom behavior of objects** with built-in Python operations.
* Common uses: object creation, representation, arithmetic, comparison, container behavior, iteration, deletion, etc.

---

## 2. `__init__` – Constructor

* Called automatically when **creating an object**.
* Initializes attributes.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 25)
print(p.name, p.age)  # Alice 25
```

---

## 3. `__str__` – String Representation

* Defines **user-friendly string representation** of the object.
* Used by `print()` and `str()`.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Person: {self.name}"

p = Person("Bob")
print(p)  # Person: Bob
```

Without `__str__`, printing the object shows `<__main__.Person object at 0x...>`.

---

## 4. `__repr__` – Official Representation

* Meant for **developer-friendly representation**.
* Used by `repr()`.
* Often `__repr__` and `__str__` are defined differently.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def __repr__(self):
        return f"Person('{self.name}')"

p = Person("Bob")
print(repr(p))  # Person('Bob')
```

---

## 5. `__len__` – Length of Object

* Defines behavior of `len(obj)`

```python
class MyList:
    def __init__(self, items):
        self.items = items

    def __len__(self):
        return len(self.items)

lst = MyList([1,2,3,4])
print(len(lst))  # 4
```

---

## 6. `__del__` – Destructor

* Called when an object is about to be **destroyed**.
* Rarely used, mostly for cleanup.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def __del__(self):
        print(f"{self.name} is deleted")

p = Person("Charlie")
del p  # Charlie is deleted
```

---

## 7. Arithmetic Special Methods

* `__add__`, `__sub__`, `__mul__`, etc.
* Allow custom **behavior for operators**.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"({self.x}, {self.y})"

p1 = Point(1,2)
p2 = Point(3,4)
p3 = p1 + p2
print(p3)  # (4, 6)
```

---

## 8. Comparison Special Methods

* `__eq__` → `==`
* `__lt__` → `<`
* `__le__` → `<=`
* `__gt__` → `>`
* `__ge__` → `>=`
* `__ne__` → `!=`

```python
class Person:
    def __init__(self, age):
        self.age = age

    def __lt__(self, other):
        return self.age < other.age

p1 = Person(25)
p2 = Person(30)
print(p1 < p2)  # True
```

---

## 9. Container / Iterable Methods

* `__getitem__` → access element by index
* `__setitem__` → assign element
* `__iter__` → return iterator
* `__next__` → return next element

```python
class MyList:
    def __init__(self, items):
        self.items = items

    def __getitem__(self, index):
        return self.items[index]

lst = MyList([10,20,30])
print(lst[1])  # 20
```

---

## 10. Miscellaneous Useful Special Methods

| Method                  | Purpose                              |
| ----------------------- | ------------------------------------ |
| `__call__`              | Make object callable like a function |
| `__contains__`          | Used in `in` operator                |
| `__bool__`              | Defines truthiness of object         |
| `__enter__`, `__exit__` | Context manager (`with` statement)   |

**Example: `__call__`**

```python
class Adder:
    def __init__(self, x):
        self.x = x
    def __call__(self, y):
        return self.x + y

a = Adder(5)
print(a(10))  # 15
```

---

## 11. Summary

1. **Dunder methods** allow **custom behavior** of Python objects.
2. Commonly used for:

   * Object initialization: `__init__`
   * String representation: `__str__`, `__repr__`
   * Length: `__len__`
   * Deletion: `__del__`
   * Operators: `__add__`, `__lt__`, etc.
   * Iteration: `__iter__`, `__next__`
   * Callable objects: `__call__`
3. Essential for **OOP interview questions** and writing Pythonic classes.

---