# 051-Logic with Python Functions

## 1. Logic With Python Functions

A function in Python is not just a container for code—it is where logic is **encapsulated**.
Inside a function, you can use:

* **Variables** (local or passed as arguments).
* **Conditionals** (`if`, `elif`, `else`) for decision-making.
* **Loops** (`for`, `while`) for iteration.
* **Return statements** to send results back.

This allows us to implement full **algorithms** inside a function.

Example:

```python
def is_even(n):
    if n % 2 == 0:
        return True
    else:
        return False
```

---

## 2. Using Loops Inside Functions

Loops inside functions allow repetition until a condition is met.

Example (sum of first `n` numbers):

```python
def sum_n(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total

print(sum_n(5))  # Output: 15
```

Example (factorial using while loop):

```python
def factorial(n):
    result = 1
    while n > 0:
        result *= n
        n -= 1
    return result

print(factorial(5))  # Output: 120
```

---

## 3. Conditioning in Functions

Conditionals let the function behave differently depending on input.

Example:

```python
def grade(marks):
    if marks >= 90:
        return "A"
    elif marks >= 75:
        return "B"
    elif marks >= 50:
        return "C"
    else:
        return "F"

print(grade(82))  # Output: B
```

Here, **logic branching** allows multiple outcomes.

---

## 4. Multiple Return Statements

A function can contain **multiple `return` statements**, and the one that executes first **ends the function immediately**.

### Case 1: Different indentation (inside conditionals)

```python
def classify_number(n):
    if n > 0:
        return "Positive"
    elif n < 0:
        return "Negative"
    else:
        return "Zero"

print(classify_number(5))   # Positive
print(classify_number(-3))  # Negative
print(classify_number(0))   # Zero
```

Here, only **one return** executes depending on which condition is satisfied.

---

### Case 2: Early Return vs Later Return

```python
def search(lst, target):
    for item in lst:
        if item == target:
            return "Found"
    return "Not Found"

print(search([1, 2, 3, 4], 3))  # Found
print(search([1, 2, 3, 4], 9))  # Not Found
```

* If target is found → function returns immediately (`Found`).
* If loop completes without success → final `return` executes (`Not Found`).

---

### Case 3: Indentation Defines Logic Flow

```python
def check_number(n):
    if n % 2 == 0:
        return "Even"
    return "Odd"   # runs only if `if` failed

print(check_number(10))  # Even
print(check_number(7))   # Odd
```

Here, indentation ensures that the second `return` acts as a **fallback**.

---

## 5. Putting It All Together

Let’s mix function, loop, conditionals, and multiple return paths:

```python
def analyze_list(numbers):
    if not numbers:   # Empty list case
        return "Empty List"
    
    total = 0
    for num in numbers:
        if num < 0:
            return "Contains Negative"  # exits immediately if found
        total += num
    
    if total > 100:
        return "Large Sum"
    return "Normal Sum"
```

Usage:

```python
print(analyze_list([]))            # Empty List
print(analyze_list([5, 10, -2]))   # Contains Negative
print(analyze_list([50, 60]))      # Large Sum
print(analyze_list([10, 20, 30]))  # Normal Sum
```

---

## 6. Key Points to Remember

1. You can place **multiple return statements** inside a function.
2. The function **stops immediately** when a `return` executes.
3. Indentation and logic control **which return is chosen**.
4. Combining loops and conditionals inside functions makes them capable of **handling complex algorithms**.
5. Best practice: structure functions so that **return statements are clear and predictable**.

---