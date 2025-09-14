# 105-Decorators with Python Overview

## **1. What is a Decorator?**

* A **decorator** is a function that **adds extra functionality** to an existing function **without modifying its code**.
* It allows you to **turn on or off additional behavior** dynamically.
* Decorators are widely used in frameworks like **Django** or **Flask** for logging, authentication, caching, etc.

---

## **2. Key Concepts**

1. **Functions are first-class objects in Python**

   * You can **assign functions to variables**, **pass them as arguments**, and **return functions from other functions**.

```python
def greet():
    print("Hello!")

# Assign function to a variable
say_hello = greet
say_hello()  # Calls greet()
```

2. **Passing functions as arguments**

```python
def greet():
    return "Hello"

def call_func(func):
    print("Calling function:")
    print(func())

call_func(greet)
```

3. **Returning functions from other functions**

```python
def outer():
    def inner():
        print("Inner function")
    return inner

my_func = outer()
my_func()  # Calls inner()
```

---

## **3. Basic Decorator Structure**

A **nude decorator** (simplest form) looks like this:

```python
def my_decorator(original_func):
    def wrapper(*args, **kwargs):
        print("Before calling function")
        result = original_func(*args, **kwargs)
        print("After calling function")
        return result
    return wrapper
```

* `original_func` → function being decorated
* `wrapper` → adds extra functionality **before and after** calling `original_func`
* `*args, **kwargs` → allows decorator to handle **any number of arguments**

---

## **4. Applying a Decorator**

1. **Manually**

```python
def greet(name):
    print(f"Hello {name}!")

decorated_greet = my_decorator(greet)
decorated_greet("Alice")
```

2. **Using `@` syntax**

```python
@my_decorator
def greet(name):
    print(f"Hello {name}!")

greet("Alice")
```

* The `@my_decorator` syntax is equivalent to:

```python
greet = my_decorator(greet)
```

---

## **5. Example with Arguments**

```python
def decorator(func):
    def wrapper(*args, **kwargs):
        print("Before function")
        result = func(*args, **kwargs)
        print("After function")
        return result
    return wrapper

@decorator
def add(a, b):
    print("Inside add function")
    return a + b

print(add(5, 3))
```

**Output:**

```
Before function
Inside add function
After function
8
```

---

## **6. Real-World Use in Django/Flask**

1. **Flask route decorator**

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to Home Page"
```

* `@app.route('/')` **decorates `home` function** to handle HTTP requests at `'/'`.

2. **Django view decorator**

```python
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    return render(request, 'profile.html')
```

* `@login_required` ensures only **logged-in users** can access `profile`.

---

## **7. Summary**

* Decorators allow **dynamic addition of functionality** to functions.
* Can **turn on/off extra features** like logging, validation, authentication.
* Built on **Python’s first-class functions**: passing, returning, assigning.
* Syntax: **`@decorator`** or manual assignment.
* Widely used in **web frameworks**, e.g., **Flask and Django**.

---