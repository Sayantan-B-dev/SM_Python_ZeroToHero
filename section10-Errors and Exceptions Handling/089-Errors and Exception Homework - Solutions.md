# 089-Errors and Exception Homework - Solutions

## **Part A: Identify the Error**

| Code Snippet                                                          | Error Type                                    |
| --------------------------------------------------------------------- | --------------------------------------------- |
| `print("Hello World"`                                                 | **SyntaxError** (missing closing parenthesis) |
| `x = 10 / 0`                                                          | **ZeroDivisionError**                         |
| `my_list = [1, 2, 3]` <br> `print(my_list[5])`                        | **IndexError**                                |
| `name = input("Enter your name: ")` <br> `print("Your name is " + 5)` | **TypeError**                                 |
| `import maths`                                                        | **ModuleNotFoundError** (should be `math`)    |

---

## **Part B: Write Exception Handling**

### 1. Divide two numbers (handle division by zero)

```python
try:
    a = int(input("Enter numerator: "))
    b = int(input("Enter denominator: "))
    result = a / b
except ZeroDivisionError:
    print("Cannot divide by zero!")
except ValueError:
    print("Invalid input! Please enter numbers only.")
else:
    print("Result:", result)
```

### 2. Convert user input to integer (handle invalid input)

```python
try:
    num = int(input("Enter a number: "))
except ValueError:
    print("Invalid input! Please enter an integer.")
else:
    print("You entered:", num)
```

### 3. Open a file (handle file not found)

```python
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found!")
else:
    print(content)
finally:
    print("File operation attempted.")
```

---

## **Part C: Using `else` and `finally`**

```python
try:
    num = int(input("Enter a number: "))
    reciprocal = 1 / num
except ZeroDivisionError:
    print("Error: division by zero")
except ValueError:
    print("Invalid input!")
else:
    print("Calculation successful. Reciprocal is:", reciprocal)
finally:
    print("End of program")
```

---

## **Part D: Loop with Exception Handling**

```python
while True:
    try:
        num = int(input("Enter a positive integer: "))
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

---

## **Part E: Multiple Exceptions**

```python
try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))
    result = a / b
except ValueError:
    print("Invalid input! Please enter numbers only.")
except ZeroDivisionError:
    print("Cannot divide by zero!")
else:
    print("Division result:", result)
```

---

## **Part F (Optional Challenge)**

```python
numbers = []
for i in range(5):
    try:
        num = int(input(f"Enter number {i+1}: "))
        numbers.append(num)
    except ValueError:
        print("Invalid input! Skipping this entry.")

print("Sum of valid numbers:", sum(numbers))
```

---

✅ **Key Notes**

1. Always use **specific exceptions** instead of a generic `except`.
2. `else` runs **only if no exception occurs**.
3. `finally` runs **always**, even if there’s an exception.
4. Using **loops with exception handling** makes programs **robust** against invalid input.

---