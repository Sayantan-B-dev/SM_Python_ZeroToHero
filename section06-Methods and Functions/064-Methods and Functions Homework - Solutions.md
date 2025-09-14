# 064-Methods and Functions Homework - Solutions

## 1. Mutable Default Argument Nightmare

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item(1))  
print(add_item(2))  
print(add_item(3))  
```

**Output:**

```
[1]
[1, 2]
[1, 2, 3]
```

**Why headache?**
The list persists across calls because default arguments are **evaluated once**. Many developers expect a new list each call.

**Fix:**

```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

---

## 2. Local vs Global Confusion

```python
x = 10

def change():
    print(x)  # Looks safe...
    x = 5
    return x

print(change())
```

**Error:**

```
UnboundLocalError: local variable 'x' referenced before assignment
```

**Why headache?**
Python decides `x` is local because of the assignment, so the earlier `print(x)` fails.

---

## 3. Lambda in a Loop Trap

```python
funcs = [lambda: i for i in range(5)]
print([f() for f in funcs])
```

**Output:**

```
[4, 4, 4, 4, 4]
```

**Why headache?**
The `lambda` captures variable `i` by reference. At the end, `i=4`.

**Fix:**

```python
funcs = [lambda i=i: i for i in range(5)]
```

---

## 4. Print vs Return Confusion

```python
def square(n):
    print(n*n)

result = square(5)
print("Result:", result)
```

**Output:**

```
25
Result: None
```

**Why headache?**
Function prints instead of returning. A classic beginner trap.

---

## 5. Recursion Oversight

```python
def factorial(n):
    return n * factorial(n-1)

print(factorial(5))
```

**Error:**

```
RecursionError: maximum recursion depth exceeded
```

**Why headache?**
Forgot the **base case**. Needs `if n==0: return 1`.

---

## 6. Shadowing Built-in Functions

```python
list = [1, 2, 3]
print(list([4, 5, 6]))
```

**Error:**

```
TypeError: 'list' object is not callable
```

**Why headache?**
Variable name shadows built-in `list` function.

---

## 7. Function Aliasing and Side Effects

```python
def greet(name):
    return f"Hello {name}"

hello = greet
greet = 42
print(hello("Python"))
print(greet("World"))
```

**Error on second call:**

```
TypeError: 'int' object is not callable
```

**Why headache?**
Overwriting function name destroys it.

---

## 8. Function Returning Function but Misused

```python
def outer():
    def inner():
        return "Hello"
    return inner

print(outer())
```

**Output:**

```
<function outer.<locals>.inner at 0x...>
```

**Why headache?**
Forgot to **call** the returned function. Needs `outer()()` to get `"Hello"`.

---

## 9. Keyword-Only Arguments Misunderstood

```python
def func(a, *, b, c):
    return a + b + c

print(func(1, 2, 3))
```

**Error:**

```
TypeError: func() takes 1 positional argument but 3 were given
```

**Why headache?**
`b` and `c` must be passed as keywords: `func(1, b=2, c=3)`.

---

## 10. Mutable Objects and In-Place Changes

```python
def modify(lst):
    lst.append(100)
    return lst

numbers = [1, 2, 3]
modify(numbers)
print(numbers)
```

**Output:**

```
[1, 2, 3, 100]
```

**Why headache?**
Function changed the original list (because lists are mutable).

---

## 11. Confusing Nested Scopes

```python
def outer():
    x = "outer"
    def inner():
        x = "inner"
    inner()
    return x

print(outer())
```

**Output:**

```
outer
```

**Why headache?**
`inner()` created its own local `x`. To modify `outer`’s `x`, need `nonlocal x`.

---

## 12. Function vs Value Trap

```python
def get_number():
    return 5

x = get_number
print(x + 10)
```

**Error:**

```
TypeError: unsupported operand type(s) for +: 'function' and 'int'
```

**Why headache?**
Forgot parentheses `()` to call the function.

---

## 13. Multiple Returns at Different Indents

```python
def check(n):
    if n > 0:
        return "Positive"
    elif n == 0:
        return "Zero"
    return "Negative"

print(check(5))   # Positive
print(check(0))   # Zero
print(check(-1))  # Negative
```

**Headache potential:** Easy to miss the final `return`. Without it, `None` would be returned.

---

## 14. Function Identity

```python
def f(): pass
def g(): pass

print(f == g)
```

**Output:**

```
False
```

**Why headache?**
Two functions with same body are still different objects.

---

# Key Takeaways (63rd – Headache Level)

1. **Mutable defaults, shadowing names, forgetting return** are classic interview pitfalls.
2. **Scope confusion (global/local, nonlocal)** leads to tricky bugs.
3. Functions are **first-class objects**: aliasing and overwriting them can break code.
4. **Nested functions and closures** are often misunderstood.
5. Small details (`()` call, keyword-only arguments) can cause errors.

---