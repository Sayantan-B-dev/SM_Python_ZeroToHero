# 048-Introduction to Functions

## What a Function Can Do in Python

1. **Encapsulate Logic**

   * A function can group together several lines of code that accomplish a specific task.
   * This makes the code more structured and less repetitive.

2. **Accept Inputs (Parameters/Arguments)**

   * A function can receive values (parameters) when it is called.
   * Example:

     ```python
     def square(x):
         return x * x
     print(square(4))  # Output: 16
     ```

3. **Return Outputs (Return Values)**

   * A function can send back a result using the `return` statement.
   * Example:

     ```python
     def add(a, b):
         return a + b
     result = add(5, 7)  # result = 12
     ```

4. **Provide Reusability**

   * Once defined, a function can be used multiple times in the same program or even imported into other programs.

5. **Support Modularity**

   * Functions let you break a large, complex program into smaller, manageable modules.
   * Each function handles one responsibility, which makes the overall design cleaner.

6. **Improve Readability and Maintainability**

   * Functions help in writing cleaner code.
   * When reading code, it is easier to understand `calculate_area(radius)` than reading 5 lines of repeated math operations scattered around.

7. **Allow Abstraction**

   * You can use a function without knowing its internal details, only its input and output.
   * Example: you use Python’s built-in `len()` without caring how it counts elements internally.

---

## Why Functions Are Used in Python

1. **Avoid Code Duplication**

   * Instead of rewriting the same code, you put it inside a function and call it whenever needed.
   * This follows the DRY principle (*Don’t Repeat Yourself*).

2. **Simplify Debugging and Testing**

   * If there’s a bug, you only need to check the function instead of searching through the whole program.

3. **Enhance Code Reusability**

   * A well-written function can be used across multiple programs.
   * For example, a function to validate email addresses can be reused in different projects.

4. **Support Collaboration**

   * In team projects, different members can work on different functions without interfering with each other.
   * Later, these functions can be integrated together.

5. **Enable Functional Programming Techniques**

   * Python allows passing functions as arguments, returning them from other functions, and using anonymous functions (`lambda`).
   * This opens the door for higher-order programming.

6. **Scalability**

   * As projects grow, managing them without functions becomes nearly impossible.
   * Functions make scaling easier by allowing logical separation of tasks.

---

## Example: Without vs With Function

**Without Function:**

```python
# Calculate square of three numbers separately
num1 = 4
print(num1 * num1)

num2 = 7
print(num2 * num2)

num3 = 10
print(num3 * num3)
```

**With Function:**

```python
def square(x):
    return x * x

print(square(4))
print(square(7))
print(square(10))
```

The second approach is cleaner, shorter, and more maintainable.

---