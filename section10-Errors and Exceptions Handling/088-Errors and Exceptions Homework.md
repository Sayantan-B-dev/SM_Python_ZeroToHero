# 088-Errors and Exceptions Homework

### **Part A: Identify the Error**

For each code snippet, identify the type of error it will produce.

1. ```python
   print("Hello World"
   ```
2. ```python
   x = 10 / 0
   ```
3. ```python
   my_list = [1, 2, 3]
   print(my_list[5])
   ```
4. ```python
   name = input("Enter your name: ")
   print("Your name is " + 5)
   ```
5. ```python
   import maths
   ```

---

### **Part B: Write Exception Handling**

Write code using `try` and `except` to handle the following cases:

1. Divide two numbers input by the user. Handle **division by zero**.
2. Convert user input to an integer. Handle **invalid input**.
3. Open a file `data.txt` and print its content. Handle **file not found**.

---

### **Part C: Using `else` and `finally`**

1. Write a program that:

   * Asks the user for a number.
   * Prints its reciprocal.
   * Prints `"Calculation successful"` only if no exception occurs.
   * Prints `"End of program"` always.

2. **Expected Output Example**:

   ```
   Enter a number: 0
   Error: division by zero
   End of program
   ```

---

### **Part D: Loop with Exception Handling**

1. Write a program that **keeps asking the user to enter a positive integer** until they do it correctly.
2. Use `while` loop and `try-except`.
3. Raise a **custom `ValueError`** if the number is not positive.
4. Use `finally` to print `"Attempt completed"` for each input.

---

### **Part E: Multiple Exceptions**

1. Ask the user to enter two numbers and divide them.
2. Handle **`ValueError`** if input is not a number.
3. Handle **`ZeroDivisionError`** if division by zero.
4. Use `else` to print the result if no exception occurs.

---

### **Part F (Optional Challenge)**

1. Write a program that takes input for **5 numbers** in a list.
2. Handle **any invalid input** using exception handling.
3. At the end, print the **sum of valid numbers only**.

---