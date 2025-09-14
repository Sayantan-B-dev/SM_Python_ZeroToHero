# 087-Errors and Exception Handling


## **1. Errors in Python**

Python errors are broadly classified into **two types**:

### **A. Syntax Errors**

* Occur when Python **cannot understand the code** because it violates the language syntax.
* Example:

```python
# SyntaxError example
if True
    print("Hello")  # Missing colon in if statement
```

### **B. Exceptions (Runtime Errors)**

* Occur when Python **understands the code** but encounters an error during execution.
* Examples:

```python
# NameError
print(x)  # x is not defined

# ZeroDivisionError
a = 5 / 0

# TypeError
a = "5" + 5
```

---

## **2. Exception Handling**

Python provides **exception handling** to gracefully handle errors using `try`, `except`, `else`, and `finally`.

### **A. `try` and `except`**

* **`try` block:** Code that may raise an exception.
* **`except` block:** Code that runs if an exception occurs.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("Invalid input! Please enter a number.")
except ZeroDivisionError:
    print("Cannot divide by zero!")
```

---

### **B. `else` with `try-except`**

* **`else` block** runs only if **no exception occurs** in the `try` block.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except (ValueError, ZeroDivisionError) as e:
    print("Error occurred:", e)
else:
    print("Result is:", result)
```

---

### **C. `finally`**

* **`finally` block** always executes **regardless of whether an exception occurred or not**.
* Useful for cleanup actions like closing files, releasing resources, etc.

```python
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found!")
finally:
    print("This will always execute.")
    file.close()
```

---

## **3. Common Python Exceptions**

| Exception Type      | When It Occurs                  |
| ------------------- | ------------------------------- |
| `ZeroDivisionError` | Division by zero                |
| `FileNotFoundError` | File not found                  |
| `ValueError`        | Wrong value type                |
| `TypeError`         | Invalid operation between types |
| `IndexError`        | Index out of range              |
| `KeyError`          | Key not found in dictionary     |
| `NameError`         | Variable not defined            |
| `AttributeError`    | Invalid attribute reference     |
| `ImportError`       | Module cannot be imported       |

---

## **4. While Loop with Exception Handling for Input**

You can use exception handling in a loop to **keep asking for valid input**:

```python
while True:
    try:
        num = int(input("Enter a positive number: "))
        if num <= 0:
            raise ValueError("Number must be positive!")
    except ValueError as e:
        print("Error:", e)
    else:
        print("You entered:", num)
        break
    finally:
        print("Attempt completed.\n")
```

* Keeps asking until the user enters a valid positive number.
* Handles wrong input gracefully without crashing.

---

✅ **Key Points**

1. Use `try` for risky code.
2. Catch specific exceptions with `except`.
3. `else` runs if no exception occurs.
4. `finally` runs always for cleanup.
5. Using loops with exceptions ensures **robust input handling**.

---