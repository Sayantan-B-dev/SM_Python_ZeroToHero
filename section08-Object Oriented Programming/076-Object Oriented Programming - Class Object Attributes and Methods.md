# 076-Object Oriented Programming - Class Object Attributes and Methods

## 1. Class Attributes vs Object (Instance) Attributes

| Attribute Type       | Where Defined                       | Shared or Unique        | Example           |
| -------------------- | ----------------------------------- | ----------------------- | ----------------- |
| **Class attribute**  | Inside class but outside any method | Shared by all instances | `pi = 3.14`       |
| **Object attribute** | Inside methods with `self`          | Unique per object       | `self.radius = 5` |

**Example:**

```python
class Circle:
    pi = 3.14159  # Class attribute, same for all circles

    def __init__(self, radius):
        self.radius = radius  # Object attribute, unique per circle

c1 = Circle(5)
c2 = Circle(10)

print(c1.radius, Circle.pi)  # 5 3.14159
print(c2.radius, Circle.pi)  # 10 3.14159
```

---

## 2. Methods in a Class

* **Instance methods:** operate on object attributes, first argument is `self`
* **Class methods:** operate on class attributes, first argument is `cls`
* **Static methods:** utility, no automatic `self` or `cls`

**When to use `self`:**

* **Use** when accessing or modifying **instance attributes**
* **Don’t use** for **class methods or static methods**

---

## 3. Circle Class – Comprehensive Example

```python
class Circle:
    pi = 3.14159  # Class attribute

    def __init__(self, radius):
        self.radius = radius  # Object attribute
        self.diameter = radius * 2  # Another object attribute

    # Instance method
    def area(self):
        return Circle.pi * self.radius ** 2

    # Instance method
    def circumference(self):
        return 2 * Circle.pi * self.radius

    # Update radius and automatically update diameter
    def set_radius(self, r):
        self.radius = r
        self.diameter = r * 2

    # Class method
    @classmethod
    def circle_info(cls):
        return f"A circle has class attribute pi = {cls.pi}"

    # Static method
    @staticmethod
    def greet():
        return "I am a circle class utility method"
```

---

## 4. Using the Circle Class

```python
c1 = Circle(5)
c2 = Circle(10)

# Accessing object attributes
print(c1.radius, c1.diameter)  # 5 10
print(c2.radius, c2.diameter)  # 10 20

# Calling instance methods
print(c1.area())  # 78.53975
print(c2.circumference())  # 62.8318

# Updating radius using method
c1.set_radius(7)
print(c1.radius, c1.diameter)  # 7 14

# Calling class method
print(Circle.circle_info())  # A circle has class attribute pi = 3.14159

# Calling static method
print(Circle.greet())  # I am a circle class utility method
```

---

## 5. Accessing Methods via Object vs Class

* **Instance methods:** usually called with object, but can be called with class **if you pass self explicitly**

```python
print(Circle.area(c1))  # 153.93807  -> Same as c1.area()
```

* **Class methods and static methods:** can be called with class or object

```python
print(c1.circle_info())  # Works
print(c2.greet())        # Works
```

---

## 6. Key Points About `self`

1. `self` is **mandatory for instance methods**: it lets method access object’s attributes.
2. Don’t use `self` in **class methods** (`cls` is used) or **static methods** (no automatic object or class passed).
3. Using `self` allows **each object to maintain its own state**.

---

## 7. Summary – Circle Class Case Study

| Feature             | Circle Example                        | Notes                                  |
| ------------------- | ------------------------------------- | -------------------------------------- |
| Class Attribute     | `pi`                                  | Shared across all instances            |
| Object Attribute    | `radius`, `diameter`                  | Unique for each circle                 |
| Instance Method     | `area`, `circumference`, `set_radius` | Operates on object’s data using `self` |
| Class Method        | `circle_info`                         | Operates on class data using `cls`     |
| Static Method       | `greet`                               | Utility, doesn’t need `self` or `cls`  |
| Calling Methods     | `obj.method()` or `Class.method(obj)` | Works for instance methods             |
| Updating Attributes | `self.attr = value`                   | Always use `self` for object state     |

---

This example shows **everything an interview may ask** about classes, attributes, methods, `self`, and object management.

---