# 050-Basics of Python Functions

## 1. What `print` Does

* `print()` is a **built-in function** in Python used to display information to the console (standard output).

* It is mainly for **debugging, user interaction, or showing results to the screen**.

* Example:

  ```python
  def add(a, b):
      print(a + b)

  add(3, 4)  # Output: 7 (but nothing is returned)
  ```

* Important: After printing, the function **does not give back the value** to the program. It just displays text.

* If you try:

  ```python
  result = add(3, 4)
  print(result)
  ```

  You will see:

  ```
  7
  None
  ```

  Because the function didn’t return anything.

---

## 2. What `return` Does

* `return` **sends a value back** to the caller (the code that invoked the function).

* This value can then be stored, manipulated, or passed to another function.

* Example:

  ```python
  def add(a, b):
      return a + b

  result = add(3, 4)
  print(result)  # Output: 7
  ```

* Without `print()`, the program doesn’t automatically show the value—it just gives it back to the caller.

---

## 3. Key Differences Between `print` and `return`

| Feature          | `print()`                             | `return`                            |
| ---------------- | ------------------------------------- | ----------------------------------- |
| Purpose          | Outputs text to console               | Sends value back to the caller      |
| Scope            | For humans to read (debugging/output) | For the program to reuse the result |
| Value to program | Always returns `None`                 | Returns the actual computed value   |
| Reusability      | Cannot be reused in calculations      | Can be reused, stored, or processed |
| Example use case | Logging, debugging, showing progress  | Writing reusable, modular functions |

---

## 4. Issues With Using `print` Instead of `return`

1. **Loss of Reusability**

   * A printed value cannot be used for further calculations.
   * Example:

     ```python
     def square(x):
         print(x * x)

     result = square(5) + 10  # Error: can't add None to 10
     ```

     The above fails because the function prints the value but doesn’t return it.

2. **Testing and Automation Problems**

   * In unit tests, you need return values to compare expected vs actual results.
   * A function that only prints is hard to test automatically.

3. **Unnecessary Coupling to Console**

   * Functions that rely on `print()` are tied to the console.
   * In professional development, results are often needed by other parts of a program, not just displayed to the screen.

4. **Debugging Confusion**

   * Beginners often confuse printed output with returned value.
   * Example:

     ```python
     def greet(name):
         print(f"Hello {name}")

     result = greet("Shayantani")
     print("Result is:", result)
     ```

     Output:

     ```
     Hello Shayantani
     Result is: None
     ```

---

## 5. When to Use Which

* **Use `return`:**

  * When writing functions meant to perform a calculation, transformation, or produce a value.
  * Example: `math.sqrt()`, `len()`, custom utility functions.

* **Use `print`:**

  * For displaying results to the user.
  * For debugging/logging during development.

* **Best Practice:**

  * Functions should **return values**.
  * The caller (main program) decides whether to `print()` them.
  * This keeps functions flexible and reusable.

---

## 6. Combined Example

```python
def calculate_area(radius):
    """Return the area of a circle given its radius."""
    return 3.1416 * radius * radius

# Use the function
area = calculate_area(5)

# Printing is optional, outside the function
print("Area is:", area)
```

Output:

```
Area is: 78.54
```

Here:

* The function uses `return`, making it reusable.
* The caller decides when and how to `print`.

---

## Summary (50th Concept)

* `print` → shows output to console, returns `None`, mainly for display/debugging.
* `return` → gives value back to the caller, reusable in further logic, essential for modular programming.
* **Issue:** Beginners often confuse the two. Using `print` inside functions reduces flexibility, while `return` keeps functions reusable and testable.
* **Best practice:** Functions should return results, and printing should be handled by the calling code.

---