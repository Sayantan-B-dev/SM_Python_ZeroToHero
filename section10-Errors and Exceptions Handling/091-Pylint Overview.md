# 091-Pylint Overview

## **1. What is Pylint?**

Pylint is a **Python code linter** and **static code analysis tool** that checks your code for:

* **Syntax errors**
* **Code style issues** (PEP 8 compliance)
* **Code smells**
* **Potential bugs**
* **Documentation completeness**

It gives a **score from 0–10** based on code quality.

---

## **2. Installing Pylint**

### Using pip (recommended):

```bash
pip install pylint
```

### Using conda:

```bash
conda install pylint
```

### Verify installation:

```bash
pylint --version
```

You should see something like:

```
pylint 2.13.9
```

---

## **3. How to Run Pylint**

1. **Lint a single file:**

```bash
pylint my_script.py
```

2. **Lint an entire project:**

```bash
pylint path/to/project/
```

3. **Specify output format:**

```bash
pylint my_script.py --output-format=colorized
```

4. **Generate a report without score:**

```bash
pylint my_script.py --reports=n
```

5. **Only check specific messages:**

```bash
pylint my_script.py --disable=all --enable=E,F
```

* `E` → errors
* `F` → fatal errors

---

## **4. Conditions to Run Pylint**

Pylint can run on any **valid Python file or package**, but for **best results**:

1. Your code should be **syntactically correct** (no syntax errors).
2. Prefer **Python 3.6+** (most recent Pylint versions support 3.6–3.12).
3. Dependencies should be installed if you import them. Otherwise, Pylint may give **`import-error`**.
4. If using **virtual environments**, activate it before running Pylint:

```bash
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

---

## **5. Best Practices for 10/10 Pylint Score**

To get a perfect **10/10 code score**, follow these guidelines:

### **A. Code Style (PEP 8)**

* **Indentation:** 4 spaces per level
* **Line length:** ≤ 79 characters
* **Function names:** `snake_case`
* **Class names:** `CamelCase`
* **Constants:** `UPPER_CASE`
* Use **blank lines** to separate functions and classes.

### **B. Code Structure**

* Avoid **too many nested blocks** (loops/if statements)
* Keep **functions short** (max 20–30 lines)
* Use **meaningful variable and function names**

### **C. Documentation**

* Add **docstrings** for:

  * Modules
  * Classes
  * Functions

```python
def add(a, b):
    """
    Adds two numbers.

    Parameters:
        a (int or float): First number
        b (int or float): Second number

    Returns:
        int or float: Sum of a and b
    """
    return a + b
```

### **D. Exception Handling**

* Always handle possible exceptions with **try-except**
* Avoid catching generic `Exception` if possible

### **E. Avoid Common Issues**

* Unused imports or variables → remove them
* Duplicate code → refactor into functions
* Use **list/dict comprehensions** when suitable
* Avoid bare `except:` blocks

### **F. Testing**

* Include **unit tests** to ensure correctness. Pylint can check test modules too.

---

## **6. Example: High-Quality Python Code**

```python
"""
Example module for Pylint demonstration
"""

def multiply(a: int, b: int) -> int:
    """
    Multiplies two numbers.

    Args:
        a (int): First number
        b (int): Second number

    Returns:
        int: Product of a and b
    """
    return a * b

if __name__ == "__main__":
    try:
        x = int(input("Enter first number: "))
        y = int(input("Enter second number: "))
    except ValueError:
        print("Invalid input. Please enter integers only.")
    else:
        print("Result:", multiply(x, y))
```

* This code is **PEP8-compliant**, uses **docstrings**, **type hints**, **exception handling**, and will likely score near **10/10** in Pylint.

---