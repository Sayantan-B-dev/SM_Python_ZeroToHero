# 086-__name__ and __main__

## 1. What is `__name__`?

* In Python, **every module has a special attribute `__name__`**.
* When a module is **run directly**, `__name__` is set to `'__main__'`.
* When a module is **imported**, `__name__` is set to the **module’s filename** (without `.py`).

---

## 2. Why Use `if __name__ == "__main__":`?

* To **distinguish between running a file directly and importing it**.
* Useful to **prevent certain code from executing when imported**.
* Often used for **test code or script execution** inside a module.

---

## 3. Basic Example

**file1.py**

```python
def greet(name):
    print(f"Hello, {name}!")

print("This runs always")

if __name__ == "__main__":
    print("This runs only when file1.py is executed directly")
    greet("Alice")
```

### Running directly:

```bash
python file1.py
```

**Output:**

```
This runs always
This runs only when file1.py is executed directly
Hello, Alice!
```

### Importing from another file:

**file2.py**

```python
import file1

file1.greet("Bob")
```

**Running `file2.py`:**

```
This runs always
Hello, Bob!
```

**Explanation:**

* `This runs always` is **executed during import**.
* Code inside `if __name__ == "__main__":` **does not run** when imported.

---

## 4. Example with Functions and Classes

**math\_utils.py**

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

if __name__ == "__main__":
    print("Testing math_utils functions")
    print(add(5, 3))
    print(subtract(10, 7))
```

**Running directly:**

```bash
python math_utils.py
```

Output:

```
Testing math_utils functions
8
3
```

**Using from another file:**

**main.py**

```python
from math_utils import add, subtract

print(add(20, 30))      # 50
print(subtract(15, 5))  # 10
```

**Output:**

```
50
10
```

**Explanation:**

* Test code in `math_utils.py` **does not execute when imported**, only functions are available.

---

## 5. Example with Packages and `__main__`

**Directory Structure:**

```
my_package/
    __init__.py
    operations.py
main.py
```

**operations.py**

```python
def multiply(a, b):
    return a * b

if __name__ == "__main__":
    print("Testing multiply function")
    print(multiply(5,6))
```

**main.py**

```python
from my_package.operations import multiply

print(multiply(3, 7))  # 21
```

**Explanation:**

* Code inside `if __name__ == "__main__":` in `operations.py` **will not run** when imported.
* Helps organize **modules for reuse and testing**.

---

## 6. Key Points / Tips

1. **Always put test code inside `if __name__ == "__main__":`**
2. **Keep import-safe code outside this block**
3. **Useful for scripts and modules in large projects**
4. Makes code **reusable and safe for imports**

---

## 7. Advanced Use Case: Script + Module Combined

**file: calculator.py**

```python
def add(a, b): return a + b
def sub(a, b): return a - b

def main():
    print("Calculator running in script mode")
    print(add(10, 5))
    print(sub(10, 5))

if __name__ == "__main__":
    main()
```

* Running directly:

```bash
python calculator.py
```

Output:

```
Calculator running in script mode
15
5
```

* Importing in another file:

```python
from calculator import add
print(add(20, 30))  # 50
```

* **`main()` does not run**, only `add` is available.

---

This **comprehensive approach** shows how `__name__` and `__main__` control **execution flow, testing, and module reusability**.

---