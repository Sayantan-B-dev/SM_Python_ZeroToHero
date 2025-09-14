# 106-Decorators Homework

## **1. Python Decorator Interview Examples**

### **A. Basic Example**

```python
def decorator(func):
    def wrapper():
        print("Before function call")
        func()
        print("After function call")
    return wrapper

@decorator
def greet():
    print("Hello!")

greet()
```

**Output:**

```
Before function call
Hello!
After function call
```

**Explanation:**

* `@decorator` wraps the `greet` function.
* Extra functionality added **before and after** `greet()` is executed.

---

### **B. Decorator with Arguments**

```python
def decorator(func):
    def wrapper(*args, **kwargs):
        print(f"Arguments passed: {args}, {kwargs}")
        return func(*args, **kwargs)
    return wrapper

@decorator
def add(a, b):
    return a + b

print(add(5, 3))
```

**Output:**

```
Arguments passed: (5, 3), {}
8
```

**Explanation:**

* `*args` and `**kwargs` allow decorating functions with any arguments.

---

### **C. Decorator for Logging (Real-World Use)**

```python
def log_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"Function {func.__name__} called")
        return func(*args, **kwargs)
    return wrapper

@log_decorator
def multiply(a, b):
    return a * b

print(multiply(4, 5))
```

**Output:**

```
Function multiply called
20
```

**Explanation:** Useful for **debugging or monitoring function calls**.

---

### **D. Nested Decorators / Multiple Decorators**

```python
def decorator1(func):
    def wrapper():
        print("Decorator 1")
        func()
    return wrapper

def decorator2(func):
    def wrapper():
        print("Decorator 2")
        func()
    return wrapper

@decorator1
@decorator2
def greet():
    print("Hello!")

greet()
```

**Output:**

```
Decorator 1
Decorator 2
Hello!
```

**Explanation:**

* **Order matters:** nearest decorator (`@decorator2`) applies first.

---

## **2. Basics of Flask**

* Flask is a **lightweight web framework** for Python.
* It is **micro** → minimal, but highly extensible.
* **Key Concepts:**

  * `Flask(__name__)` → create an app instance
  * `@app.route('/')` → route decorator to map URLs to functions
  * Request and Response objects for handling HTTP

**Example:**

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to Flask!"

if __name__ == '__main__':
    app.run(debug=True)
```

**Explanation:**

* `@app.route('/')` → decorator binds URL `/` to `home()` function.
* `debug=True` → auto reload and better error messages.

---

## **3. Basics of Django**

* Django is a **full-stack Python web framework**.
* Provides **built-in ORM, authentication, templates, admin panel, and routing**.
* **Key Concepts:**

  * **Project** → entire website
  * **App** → modular component (like blog, shop, etc.)
  * **Views** → Python functions or classes that handle HTTP requests
  * **URLs** → route paths to views using `urls.py`
  * **Templates** → HTML with dynamic content

**Example:**

```python
# views.py
from django.shortcuts import render
from django.contrib.auth.decorators import login_required

@login_required
def profile(request):
    return render(request, 'profile.html')
```

**Explanation:**

* `@login_required` → decorator ensures only authenticated users can access the view.
* Django heavily uses **decorators for security, caching, and route handling**.

---

## **4. Interview Tips**

1. **Explain what decorators are** → functions that wrap another function.
2. **Mention `@` syntax** and manual usage (`func = decorator(func)`).
3. **Give examples** → logging, authentication, timing function execution.
4. **Framework relevance** → Flask route decorators, Django login/caching decorators.
5. **Advanced topics** → decorators with arguments, nested decorators, class decorators.

---