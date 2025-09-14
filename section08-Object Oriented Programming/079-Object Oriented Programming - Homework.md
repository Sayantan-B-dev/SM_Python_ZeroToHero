# 079-Object Oriented Programming - Homework

## 1. What is OOP?

* **OOP (Object-Oriented Programming)** is a programming paradigm based on **objects** that have **attributes** (data) and **methods** (functions).
* Four main principles: **Encapsulation, Abstraction, Inheritance, Polymorphism**

---

## 2. Classes and Objects

* **Class:** Blueprint for creating objects
* **Object:** Instance of a class, holds data (attributes) and behavior (methods)

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 25)
```

* **Naming convention:** Class names → `CamelCase`, attributes/methods → `snake_case`

---

## 3. Attributes

1. **Instance Attributes** – Belong to object, unique per object

   ```python
   self.name = name
   ```
2. **Class Attributes** – Belong to class, shared across objects

   ```python
   species = "Homo sapiens"
   ```
3. **Private / Mangled Attributes** – Use `_var` (protected) or `__var` (name mangling)

---

## 4. Methods

* **Instance Method:** Works on instance attributes (`self`)
* **Class Method:** Works on class attributes (`cls`), decorated with `@classmethod`
* **Static Method:** Utility function, no automatic `self` or `cls`, decorated with `@staticmethod`

```python
class Circle:
    pi = 3.14  # class attribute

    def __init__(self, r):
        self.radius = r  # instance attribute

    def area(self):  # instance method
        return Circle.pi * self.radius**2

    @classmethod
    def show_pi(cls):
        return cls.pi

    @staticmethod
    def greet():
        return "Hello!"
```

---

## 5. `self`

* Refers to **current object instance**
* Needed to access **instance attributes and methods**
* Not needed for **class or static methods**

---

## 6. Inheritance

* **Allows a class to reuse code from another class**
* Types:

  1. Single Inheritance
  2. Multiple Inheritance
  3. Multilevel Inheritance
  4. Hierarchical Inheritance

```python
class Animal:
    def speak(self):
        print("Animal sound")

class Dog(Animal):
    def speak(self):
        print("Bark")
```

* **`super()`** – Calls parent class method or constructor

---

## 7. Polymorphism

* Same method behaves differently depending on **object type**
* Achieved via:

  1. **Method Overriding**
  2. **Duck Typing / Function Polymorphism**

```python
class Cat:
    def speak(self): print("Meow")

class Dog:
    def speak(self): print("Bark")

for animal in [Cat(), Dog()]:
    animal.speak()
```

---

## 8. Encapsulation

* **Hiding internal details** and restricting access
* Use **private attributes** with `_var` or `__var`
* Access via **getter/setter methods** if needed

```python
class Person:
    def __init__(self, name):
        self.__name = name  # private

    def get_name(self):
        return self.__name
```

---

## 9. Abstraction

* Hides complex logic, exposes **only essential behavior**
* Use **abstract classes and abstract methods**

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, r):
        self.r = r
    def area(self):
        return 3.14*self.r**2
```

* Cannot instantiate abstract class directly

---

## 10. Special / Magic Methods

* `__init__` → Constructor
* `__str__` → String representation
* `__repr__` → Official representation
* `__len__` → `len(obj)`
* `__del__` → Destructor
* Arithmetic: `__add__`, `__sub__`, `__mul__`
* Comparison: `__eq__`, `__lt__`, `__gt__`
* Callable / Iterable: `__call__`, `__iter__`, `__next__`

```python
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __add__(self, other): return Point(self.x+other.x, self.y+other.y)
    def __str__(self): return f"({self.x}, {self.y})"

p1 = Point(1,2)
p2 = Point(3,4)
print(p1 + p2)  # (4, 6)
```

---

## 11. `__main__`

* Code under: `if __name__ == "__main__":`
* Runs **only when script is executed directly**, not on import

```python
if __name__ == "__main__":
    p = Person("Alice", 25)
    print(p.get_name())
```

---

## 12. Key Points / Tips

1. **Class vs Object:** Class = blueprint; Object = instance
2. **`self`** is mandatory for instance methods
3. **`super()`** helps call parent constructor/method
4. **Instance variables** are per object; **class variables** are shared
5. **Private variables** use `_var` or `__var`
6. **Polymorphism** can be shown via overriding, duck typing, or loops
7. **Abstract classes** enforce implementation in child classes
8. **Magic methods** allow Python operators and functions to work with custom objects

---

This is a **complete notebook-style OOP cheat sheet** for Python. Covers **everything from basics to advanced topics** relevant for interviews or exams.

---