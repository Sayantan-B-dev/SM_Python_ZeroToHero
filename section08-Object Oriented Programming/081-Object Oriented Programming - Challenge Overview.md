# 081-Object Oriented Programming - Challenge Overview

## **Problem 1: Employee Hierarchy with Inheritance**

**Task:**

* Create base class `Employee` with attributes: `name`, `salary`
* Derived class `Manager` adds `team_size`
* Method `display()` shows all info

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        return f"{self.name} earns {self.salary}"

class Manager(Employee):
    def __init__(self, name, salary, team_size):
        super().__init__(name, salary)  # call parent constructor
        self.team_size = team_size

    def display(self):
        return f"{self.name} earns {self.salary} and manages {self.team_size} people"

e = Employee("Alice", 50000)
m = Manager("Bob", 80000, 5)

print(e.display())  # Alice earns 50000
print(m.display())  # Bob earns 80000 and manages 5 people
```

**Explanation:**

* Shows **inheritance, `super()`, method overriding**

---

## **Problem 2: Shape Polymorphism**

**Task:**

* Base class `Shape` with abstract method `area()`
* Derived classes `Circle` and `Rectangle` implement `area()`
* Function accepts any `Shape` object and prints area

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

class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width
    def area(self):
        return self.length * self.width

def print_area(shape):
    print(f"Area is: {shape.area()}")

c = Circle(5)
r = Rectangle(4,6)

print_area(c)  # Area is: 78.5
print_area(r)  # Area is: 24
```

**Explanation:**

* Demonstrates **polymorphism via function** and **abstract base class**

---

## **Problem 3: Bank Account with Class & Static Methods**

**Task:**

* Class `BankAccount`
* Class variable `bank_name`
* Instance methods: `deposit()`, `withdraw()`
* Class method: `change_bank_name()`
* Static method: `greet()`

```python
class BankAccount:
    bank_name = "XYZ Bank"

    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient balance")
        else:
            self.balance -= amount

    @classmethod
    def change_bank_name(cls, name):
        cls.bank_name = name

    @staticmethod
    def greet():
        return "Welcome to the bank!"

acc1 = BankAccount("Alice", 1000)
acc2 = BankAccount("Bob", 2000)

BankAccount.change_bank_name("ABC Bank")
print(BankAccount.bank_name)  # ABC Bank
print(acc1.greet())           # Welcome to the bank!
```

**Explanation:**

* Combines **instance, class, and static methods**

---

## **Problem 4: Magic Methods – Vector Class**

**Task:**

* Implement `Vector` class with `x` and `y`
* Support `+` and `-` using `__add__` and `__sub__`
* `__str__` for string representation

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)

    def __str__(self):
        return f"({self.x}, {self.y})"

v1 = Vector(2,3)
v2 = Vector(5,1)

print(v1 + v2)  # (7, 4)
print(v1 - v2)  # (-3, 2)
```

**Explanation:**

* Shows **operator overloading and magic methods**

---

## **Problem 5: Employee List – Polymorphism via Loop**

**Task:**

* Base class `Employee` with `calculate_bonus()`
* Derived classes `Manager` and `Developer` implement differently
* Loop through list and call `calculate_bonus()`

```python
class Employee:
    def __init__(self, name):
        self.name = name
    def calculate_bonus(self):
        pass

class Manager(Employee):
    def calculate_bonus(self):
        return 1000

class Developer(Employee):
    def calculate_bonus(self):
        return 500

employees = [Manager("Bob"), Developer("Alice"), Developer("Eve")]

for emp in employees:
    print(f"{emp.name} bonus: {emp.calculate_bonus()}")
```

**Output:**

```
Bob bonus: 1000
Alice bonus: 500
Eve bonus: 500
```

**Explanation:**

* Polymorphism via **method overriding and loop**

---

## **Problem 6: Abstract Class + Raise Exception**

**Task:**

* Abstract class `Vehicle` with `drive()`
* Derived class `Car` implements `drive()`
* Raise exception for invalid speed

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def drive(self, speed):
        pass

class Car(Vehicle):
    def drive(self, speed):
        if speed < 0:
            raise ValueError("Speed cannot be negative")
        print(f"Driving at {speed} km/h")

c = Car()
c.drive(50)  # Driving at 50 km/h
# c.drive(-10)  # Raises ValueError
```

**Explanation:**

* Combines **abstract classes + raise keyword**

---

## ✅ Key Points from Intermediate Problems

1. **Inheritance + `super()`** allows reusing parent class code
2. **Polymorphism**: same interface, different behavior
3. **Abstract classes** enforce mandatory method implementation
4. **Magic methods** allow custom operators and built-in functions
5. **Class/static methods** provide object-independent or class-level behavior
6. **Exception handling (`raise`)** ensures robustness

---