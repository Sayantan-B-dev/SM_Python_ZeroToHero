# 080-Object Oriented Programming - Homework Solutions

## **Problem 1: Create a `Car` class**

**Task:**

* Create a class `Car` with attributes `brand`, `model`, and `year`.
* Add a method `display_info()` that prints the car details.

```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year

    def display_info(self):
        return f"{self.year} {self.brand} {self.model}"

car1 = Car("Toyota", "Corolla", 2020)
print(car1.display_info())  # 2020 Toyota Corolla
```

**Explanation:**

* `__init__` initializes object attributes.
* Method `display_info` accesses instance variables using `self`.

---

## **Problem 2: Implement a `Rectangle` class**

**Task:**

* Create a class `Rectangle` with attributes `length` and `width`.
* Methods: `area()` and `perimeter()`.

```python
class Rectangle:
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)

r = Rectangle(5, 3)
print(r.area())       # 15
print(r.perimeter())  # 16
```

**Explanation:**

* Methods use `self` to access the instance variables.

---

## **Problem 3: Circle class with class variable**

**Task:**

* Create `Circle` class with class attribute `pi = 3.14`
* Method `area()` calculates area

```python
class Circle:
    pi = 3.14

    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return Circle.pi * self.radius ** 2

c = Circle(5)
print(c.area())  # 78.5
```

**Explanation:**

* `pi` is shared by all objects (class variable).
* `self.radius` is unique per object.

---

## **Problem 4: Method overriding**

**Task:**

* Create parent class `Animal` with method `sound()`
* Child class `Dog` overrides `sound()`

```python
class Animal:
    def sound(self):
        return "Some sound"

class Dog(Animal):
    def sound(self):
        return "Bark"

a = Animal()
d = Dog()
print(a.sound())  # Some sound
print(d.sound())  # Bark
```

**Explanation:**

* Child class redefines parent method → **polymorphism**.

---

## **Problem 5: Using `__str__` method**

**Task:**

* Modify `Person` class to have a nice string representation

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}, {self.age} years old"

p = Person("Alice", 25)
print(p)  # Alice, 25 years old
```

**Explanation:**

* `__str__` is automatically called by `print()`

---

## **Problem 6: Class method and static method**

**Task:**

* Create `Employee` class
* Class variable: `company`
* Class method: `show_company()`
* Static method: `greet()`

```python
class Employee:
    company = "XYZ Corp"

    def __init__(self, name):
        self.name = name

    @classmethod
    def show_company(cls):
        return cls.company

    @staticmethod
    def greet():
        return "Welcome!"

e = Employee("John")
print(Employee.show_company())  # XYZ Corp
print(Employee.greet())         # Welcome!
```

**Explanation:**

* Class methods access class attributes via `cls`
* Static methods are independent utilities

---

## **Problem 7: Simple Bank Account Class**

**Task:**

* Attributes: `name`, `balance`
* Methods: `deposit(amount)`, `withdraw(amount)`

```python
class BankAccount:
    def __init__(self, name, balance=0):
        self.name = name
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient balance")
        else:
            self.balance -= amount

acc = BankAccount("Alice", 100)
acc.deposit(50)
acc.withdraw(30)
print(acc.balance)  # 120
```

**Explanation:**

* Demonstrates **state changes in an object** via methods

---

## **Problem 8: Inheritance Example**

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

    def start(self):
        return "Vehicle started"

class Car(Vehicle):
    def start(self):  # overriding
        return f"{self.brand} car started"

v = Vehicle("Generic")
c = Car("Toyota")
print(v.start())  # Vehicle started
print(c.start())  # Toyota car started
```

**Explanation:**

* Shows **inheritance + method overriding**

---

## ✅ Key Takeaways from OOP Basics

1. **Use `__init__`** to initialize object attributes.
2. **Instance variables** are accessed via `self`.
3. **Class variables** are shared across all objects.
4. **Methods can modify object state**.
5. **Inheritance allows code reuse**.
6. **Polymorphism** is achieved via overriding methods or functions accepting different object types.
7. **Magic methods** like `__str__` improve object usability.

---