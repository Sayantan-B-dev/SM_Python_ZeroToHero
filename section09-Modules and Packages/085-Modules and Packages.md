# 085-Modules and Packages

## 1. Python Files as Modules

* Every Python file (`.py`) is treated as a **module**.
* You can **import functions, classes, or variables** from one file into another.

### Example:

**file1.py**

```python
def greet(name):
    return f"Hello, {name}!"

pi = 3.14
```

**file2.py**

```python
from file1 import greet, pi

print(greet("Alice"))  # Hello, Alice!
print(pi)              # 3.14
```

**Explanation:**

* `from file1 import greet` allows **direct access** to `greet` without `file1.greet()`
* Can also do:

```python
import file1
print(file1.greet("Bob"))
```

---

## 2. Using `__init__.py` and Packages

* A **package** is a directory with **Python files** and an `__init__.py` file.
* `__init__.py` can be **empty** or **contain initialization code**.
* Makes Python treat the directory as a **module namespace**.

**Directory Structure:**

```
my_package/
    __init__.py
    module1.py
    module2.py
```

**module1.py**

```python
def func1():
    return "Function 1"
```

**module2.py**

```python
def func2():
    return "Function 2"
```

**main.py**

```python
from my_package.module1 import func1
from my_package.module2 import func2

print(func1())  # Function 1
print(func2())  # Function 2
```

**Explanation:**

* `my_package` is treated as a **package** because of `__init__.py`
* You can **access functions across modules** using dot notation

---

## 3. Importing Everything from a Module

```python
from file1 import *

# Use all functions and variables
print(greet("Charlie"))
print(pi)
```

* Avoid this in **large projects** to prevent **name conflicts**

---

## 4. Using Relative Imports (within Packages)

* Relative imports use `.` or `..` to navigate within packages.

**Directory Structure:**

```
my_package/
    __init__.py
    module1.py
    module2.py
```

**module2.py**

```python
from .module1 import func1  # relative import
def func2():
    return "Function 2 calling " + func1()
```

**main.py**

```python
from my_package.module2 import func2
print(func2())
```

**Output:**

```
Function 2 calling Function 1
```

**Explanation:**

* `.` → current package
* `..` → parent package

---

## 5. Accessing Modules from Different Directories

**Directory Structure:**

```
project/
    main.py
    utils/
        __init__.py
        helper.py
```

**helper.py**

```python
def add(a, b):
    return a + b
```

**main.py**

```python
from utils.helper import add

print(add(5, 3))  # 8
```

**Explanation:**

* `__init__.py` makes `utils` a package
* Allows **structured and scalable imports**

---

## 6. Best Practices for Imports

1. **Organize code in packages and modules** for readability.
2. **Use explicit imports** (`from module import func`) instead of `*`.
3. **Avoid circular imports**: don’t import module A into B and B into A directly.
4. **Use relative imports** for modules inside packages.
5. **Keep `__init__.py` minimal**: only expose necessary functions/classes.

---

## ✅ Summary

* Python files are **modules**; directories with `__init__.py` are **packages**.
* Use `import` or `from ... import ...` to access features from other files.
* Relative imports (`.` or `..`) allow structured access within packages.
* Organize code in **modules and packages** for larger projects.

---