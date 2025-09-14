# 082-Object Oriented Programming - Challenge Solution

## **Problem 1: Multiple Inheritance and Diamond Problem**

**Task:**

* Create classes `A`, `B`, `C` where both `B` and `C` inherit from `A`
* Class `D` inherits from both `B` and `C`
* Demonstrate **method resolution order (MRO)**

```python
class A:
    def greet(self):
        print("Hello from A")

class B(A):
    def greet(self):
        print("Hello from B")

class C(A):
    def greet(self):
        print("Hello from C")

class D(B, C):
    pass

d = D()
d.greet()  # Which greet will be called?
print(D.__mro__)
```

**Output:**

```
Hello from B
(<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>)
```

**Explanation:**

* Python uses **C3 linearization** (MRO) to resolve methods
* `B.greet` is called first because `B` appears before `C` in inheritance list

---

## **Problem 2: Mixins for Code Reuse**

**Task:**

* Implement a `JsonMixin` to add `to_json()` to any class

```python
import json

class JsonMixin:
    def to_json(self):
        return json.dumps(self.__dict__)

class Person(JsonMixin):
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 30)
print(p.to_json())  # {"name": "Alice", "age": 30}
```

**Explanation:**

* **Mixins** add reusable functionality without affecting primary inheritance

---

## **Problem 3: Polymorphism with Duck Typing**

**Task:**

* Function accepts any object with `speak()` method

```python
class Dog:
    def speak(self):
        print("Bark")

class Cat:
    def speak(self):
        print("Meow")

def animal_sound(obj):
    obj.speak()  # Works for any object with speak()

animals = [Dog(), Cat()]
for a in animals:
    animal_sound(a)
```

**Output:**

```
Bark
Meow
```

**Explanation:**

* Demonstrates **duck typing polymorphism** – no explicit inheritance needed

---

## **Problem 4: Advanced Magic Methods**

**Task:**

* Implement `Matrix` class supporting addition and string representation

```python
class Matrix:
    def __init__(self, data):
        self.data = data  # data is a list of lists

    def __add__(self, other):
        if len(self.data) != len(other.data) or len(self.data[0]) != len(other.data[0]):
            raise ValueError("Matrices must have same dimensions")
        result = [
            [self.data[i][j] + other.data[i][j] for j in range(len(self.data[0]))]
            for i in range(len(self.data))
        ]
        return Matrix(result)

    def __str__(self):
        return "\n".join(str(row) for row in self.data)

m1 = Matrix([[1,2],[3,4]])
m2 = Matrix([[5,6],[7,8]])
print(m1 + m2)
```

**Output:**

```
[6, 8]
[10, 12]
```

**Explanation:**

* Shows **operator overloading with `__add__`** and custom string output

---

## **Problem 5: Abstract Class with Multiple Derived Classes**

**Task:**

* Base class `Shape` with abstract methods `area()` and `perimeter()`
* Derived classes `Circle` and `Rectangle` implement methods

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

    @abstractmethod
    def perimeter(self):
        pass

class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return 3.14 * self.r**2

    def perimeter(self):
        return 2 * 3.14 * self.r

class Rectangle(Shape):
    def __init__(self, l, w):
        self.l = l
        self.w = w

    def area(self):
        return self.l * self.w

    def perimeter(self):
        return 2 * (self.l + self.w)

shapes = [Circle(5), Rectangle(4,6)]
for s in shapes:
    print(f"Area: {s.area()}, Perimeter: {s.perimeter()}")
```

**Explanation:**

* Demonstrates **abstract base class enforcing method implementation**
* Supports **polymorphism via loop**

---

## **Problem 6: Using `raise` in Object-Oriented Design**

**Task:**

* Implement `BankAccount` that raises exceptions for invalid operations

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("Insufficient funds")
        self.balance -= amount

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.balance += amount

acc = BankAccount("Alice", 100)
acc.deposit(50)
acc.withdraw(30)
# acc.withdraw(200)  # Raises ValueError
```

**Explanation:**

* Shows **robust OOP design** with exception handling

---

## ✅ Key Takeaways – Advanced OOP

1. **Multiple inheritance** requires understanding **MRO**
2. **Mixins** are for reusable functionalities
3. **Polymorphism** can be achieved via method overriding, abstract classes, or duck typing
4. **Magic methods** allow operator overloading and natural object behavior
5. **Abstract classes** enforce consistent interface
6. **Raise exceptions** for invalid operations in OOP design
7. **Big tech interviews** often focus on **design + OOP principles + robustness**

---