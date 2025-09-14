# 049-def Keyword

## 1. `def` Function

* In Python, functions are defined using the `def` keyword.
* Syntax:

  ```python
  def function_name(parameters):
      """Optional docstring"""
      # function body
      return value
  ```
* Example:

  ```python
  def greet():
      return "Hello, World!"
  print(greet())  # Output: Hello, World!
  ```
* The keyword `def` tells Python that a new function is being created.

---

## 2. Snake Casing

* **Snake case** is a naming convention where words are written in lowercase and separated by underscores (`_`).
* Python follows **PEP 8** style guidelines, which recommend snake case for function and variable names.
* Example:

  * Good: `calculate_area`, `get_user_data`
  * Bad: `calculateArea`, `GetUserData` (these are camel case, common in Java/C++ but not Pythonic).

---

## 3. Docstring

* A **docstring** is a string literal (usually triple quotes `""" """`) placed inside a function (or class/module).
* It documents what the function does, its parameters, and return values.
* Example:

  ```python
  def add(a, b):
      """
      Adds two numbers and returns the result.
      
      Parameters:
          a (int/float): The first number.
          b (int/float): The second number.
      
      Returns:
          int/float: The sum of a and b.
      """
      return a + b

  print(add.__doc__)
  ```
* Using `function_name.__doc__` retrieves the docstring.

---

## 4. Calling a Function

* To **call a function**, you write its name followed by parentheses.
* If it requires arguments, you pass them inside the parentheses.
* Example:

  ```python
  def greet(name):
      return f"Hello, {name}!"

  print(greet("Shayantani"))  # Output: Hello, Shayantani!
  ```

---

## 5. Using Arguments

* Functions can take **arguments** (inputs).
* Types of arguments in Python:

  1. **Positional arguments** (order matters).

     ```python
     def power(base, exp):
         return base ** exp
     print(power(2, 3))  # 8
     ```
  2. **Keyword arguments** (explicit name-value).

     ```python
     print(power(exp=3, base=2))  # 8
     ```
  3. **Default arguments** (predefined values).

     ```python
     def greet(name="Guest"):
         return f"Hello, {name}"
     print(greet())  # Hello, Guest
     ```
  4. **Variable-length arguments** (`*args` for tuples, `**kwargs` for dictionaries).

     ```python
     def total(*numbers):
         return sum(numbers)
     print(total(1, 2, 3, 4))  # 10
     ```

---

## 6. Returning from a Function

* A function can **return** a value using the `return` statement.

* If no `return` is given, the function returns `None`.

* Example:

  ```python
  def multiply(a, b):
      return a * b

  result = multiply(5, 6)
  print(result)  # Output: 30
  ```

* You can also return multiple values as a tuple:

  ```python
  def stats(numbers):
      return min(numbers), max(numbers), sum(numbers)/len(numbers)

  low, high, avg = stats([10, 20, 30, 40])
  print(low, high, avg)  # Output: 10 40 25.0
  ```

---

## Summary (49th Concept)

* **`def` function**: Defines a function.
* **Snake casing**: Recommended naming style (`calculate_area`).
* **Docstring**: Explains the function’s purpose and usage.
* **Calling a function**: Using its name with parentheses.
* **Arguments**: Inputs to functions (positional, keyword, default, `*args`, `**kwargs`).
* **Returning**: Functions send results back using `return`.

---