# 077-Object Oriented Programming - Inheritance and Polymorphism

## 1. Inheritance

* **Inheritance** allows a class (child/derived) to acquire properties and methods of another class (parent/base).
* Avoids code repetition.

**Syntax:**

```python
class Parent:
    pass

class Child(Parent):
    pass
```

---

### Example: Single Inheritance

```python
class Animal:
    def speak(self):
        print("Animal makes sound")

class Dog(Animal):  # Dog inherits Animal
    def speak(self):  # Overriding
        print("Dog barks")

a = Animal()
d = Dog()

a.speak()  # Animal makes sound
d.speak()  # Dog barks
```

* Child class **overrides** parent method if needed.

---

## 2. Overriding

* **Overriding** occurs when a derived class redefines a method of the parent class.
* Allows customization of behavior.

**Parent call from child using `super()`:**

```python
class Dog(Animal):
    def speak(self):
        super().speak()  # Call parent method
        print("Dog barks")
```

---

## 3. Polymorphism

* **Polymorphism**: same operation behaves differently depending on the object type.
* Can be **via methods** (method overriding) or **via functions/loops**.

### Example: Function Polymorphism

```python
class Cat:
    def speak(self):
        print("Meow")

class Dog:
    def speak(self):
        print("Bark")

def animal_sound(animal):
    animal.speak()  # same method name, different behavior

c = Cat()
d = Dog()

animal_sound(c)  # Meow
animal_sound(d)  # Bark
```

### Example: Loop Polymorphism

```python
animals = [Cat(), Dog()]
for a in animals:
    a.speak()
```

* Prints:

```
Meow
Bark
```

---

## 4. Abstract Classes and Inheritance

* **Abstract class:** cannot create objects, meant to be subclassed.
* Use `abc` module with `@abstractmethod` to enforce derived classes implement methods.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2

c = Circle(5)
print(c.area())  # 78.5
```

* **Cannot do:** `s = Shape()` → TypeError

---

## 5. `raise` Keyword

* Used to **raise exceptions manually**.
* Common in methods when invalid inputs are detected.

```python
class Circle:
    def __init__(self, radius):
        if radius < 0:
            raise ValueError("Radius cannot be negative")
        self.radius = radius

c = Circle(-5)  # Raises ValueError
```

---

## 6. `__init__` in Child Class

* **Child class without `__init__`:** inherits parent constructor automatically
* **Child class with its own `__init__`:** parent `__init__` not called automatically → use `super()` if needed

```python
class Parent:
    def __init__(self, name):
        self.name = name

class Child1(Parent):
    pass  # inherits __init__ automatically

class Child2(Parent):
    def __init__(self, name, age):
        super().__init__(name)  # explicitly call parent constructor
        self.age = age

c1 = Child1("Alice")
print(c1.name)  # Alice

c2 = Child2("Bob", 20)
print(c2.name, c2.age)  # Bob 20
```

---

## 7. Summary – Key Points

| Concept          | Notes                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Inheritance      | Child class acquires parent properties and methods                                                |
| Overriding       | Child class can redefine parent method                                                            |
| Polymorphism     | Same method works differently for different objects; demonstrated via loops or functions          |
| Abstract Class   | Cannot instantiate; child must implement abstract methods                                         |
| `raise`          | Explicitly throws exceptions for invalid inputs or errors                                         |
| Child `__init__` | Use `super()` to call parent constructor if overriding; otherwise parent constructor is inherited |

---