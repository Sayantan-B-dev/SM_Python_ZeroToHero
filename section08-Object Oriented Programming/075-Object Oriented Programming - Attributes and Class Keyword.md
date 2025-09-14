# 075-Object Oriented Programming - Attributes and Class Keyword

## 1. What is a Class?

* A **class** is a blueprint for creating objects.
* It defines **attributes** (variables) and **methods** (functions) that the object can use.
* Think of a class as a **template**, and objects as instances of that template.

**Example:**

```python
class Person:
    pass  # Empty class
```

---

## 2. What is an Object?

* An **object** is an **instance of a class**.
* Each object can have **its own data** but shares the class structure.

```python
p1 = Person()
p2 = Person()
print(p1, p2)  # Different memory addresses
```

---

## 3. Custom Class with Attributes and Methods

```python
class Person:
    def __init__(self, name, age):  # Constructor
        self.name = name
        self.age = age

    def greet(self):  # Instance method
        return f"Hello, my name is {self.name} and I am {self.age} years old."
```

**Creating Objects:**

```python
p1 = Person("Shayantani", 26)
p2 = Person("Raj", 27)

print(p1.greet())
print(p2.greet())
```

**Output:**

```
Hello, my name is Shayantani and I am 26 years old.
Hello, my name is Raj and I am 27 years old.
```

* Each object stores **its own data** (`self.name`, `self.age`)
* Methods act on **the object itself**, accessed via `self`.

---

## 4. Types of a Class and Object

```python
print(type(Person))  # <class 'type'> (Person itself is a type)
print(type(p1))      # <class '__main__.Person'> (p1 is an instance)
```

* Classes are objects of type `type`
* Objects are instances of the class

---

## 5. Constructors (`__init__`)

* Special method **automatically called** when creating an object
* Used to **initialize attributes**
* Example already shown above

**Other Constructor Example:**

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

c1 = Car("Toyota", "Corolla")
```

---

## 6. Instance Variables vs Class Variables

* **Instance variables:** belong to the **object**, different for each instance
* **Class variables:** belong to the **class**, shared by all instances

```python
class Person:
    species = "Homo sapiens"  # Class variable

    def __init__(self, name):
        self.name = name  # Instance variable

p1 = Person("Alice")
p2 = Person("Bob")

print(p1.name, p1.species)  # Alice Homo sapiens
print(p2.name, p2.species)  # Bob Homo sapiens

Person.species = "Human"
print(p1.species, p2.species)  # Human Human
```

---

## 7. Methods in a Class

* **Instance method:** needs `self`, works on instance variables
* **Class method:** needs `@classmethod` and `cls`, works on class variables
* **Static method:** `@staticmethod`, no automatic parameter, utility function

```python
class Person:
    species = "Homo sapiens"

    def __init__(self, name):
        self.name = name

    def greet(self):  # Instance method
        return f"Hi, I am {self.name}"

    @classmethod
    def show_species(cls):  # Class method
        return f"Species: {cls.species}"

    @staticmethod
    def info():  # Static method
        return "Humans are mammals."
```

---

## 8. The `__main__` Block

* Ensures code runs **only when the script is executed directly**, not imported.

```python
if __name__ == "__main__":
    p = Person("Shayantani")
    print(p.greet())
    print(Person.show_species())
    print(Person.info())
```

* Commonly used to **test or run scripts** safely when importing.

---

## 9. Summary of Basics

| Concept           | What it does                             |
| ----------------- | ---------------------------------------- |
| Class             | Blueprint for objects                    |
| Object            | Instance of a class                      |
| `__init__`        | Constructor, initializes attributes      |
| `self`            | Represents the object calling the method |
| Instance variable | Specific to object                       |
| Class variable    | Shared across all objects                |
| Instance method   | Works on object data                     |
| Class method      | Works on class data, uses `cls`          |
| Static method     | Independent utility function             |
| `__main__`        | Entry point for script execution         |

---