# 063-Methods and Functions Homework Overview

## 1. Default Mutable Argument Trap

```python
def append_item(val, lst=[]):
    lst.append(val)
    return lst

print(append_item(1))  # [1]
print(append_item(2))  # ?
```

**Output:**

```
[1]
[1, 2]
```

**Explanation:** Default arguments are evaluated **once** when the function is defined, not every time it’s called. The same list object is reused.
**Fix:** Use `None` and create inside:

```python
def append_item(val, lst=None):
    if lst is None:
        lst = []
    lst.append(val)
    return lst
```

---

## 2. Local vs Global

```python
x = 10

def func():
    print(x)
    x = 5

func()
```

**Error:**

```
UnboundLocalError: local variable 'x' referenced before assignment
```

**Explanation:** Python sees `x = 5` inside the function, so it treats `x` as local, but we tried to use it before assignment.
**Fix:** Use `global x` or rename variable.

---

## 3. Return vs Print

```python
def add(a, b):
    print(a + b)

result = add(3, 4)
print("Result:", result)
```

**Output:**

```
7
Result: None
```

**Explanation:** The function only prints, it doesn’t return. `result` is `None`.

---

## 4. Function Returning Function

```python
def outer(x):
    def inner(y):
        return x + y
    return inner

f = outer(10)
print(f(5))  # ?
```

**Output:**

```
15
```

**Explanation:** `outer` returns `inner`, which remembers the value of `x` (closure).

---

## 5. Variable Shadowing in Nested Scope

```python
x = "global"

def outer():
    x = "outer"
    def inner():
        print(x)
    inner()

outer()
```

**Output:**

```
outer
```

**Explanation:** `inner()` looks for `x` in **enclosing scope** (outer function), not global.

---

## 6. \*args and \*\*kwargs Mixing

```python
def func(a, *args, **kwargs):
    print("a:", a)
    print("args:", args)
    print("kwargs:", kwargs)

func(1, 2, 3, x=10, y=20)
```

**Output:**

```
a: 1
args: (2, 3)
kwargs: {'x': 10, 'y': 20}
```

**Explanation:** Shows how positional and keyword arguments are captured.

---

## 7. Lambda in a Loop Trap

```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)

for f in funcs:
    print(f())
```

**Output:**

```
2
2
2
```

**Explanation:** Lambdas capture variable by reference, not value. At the end, `i = 2`, so all return 2.
**Fix:** Capture in default argument:

```python
funcs = [lambda i=i: i for i in range(3)]
```

---

## 8. Recursion Depth

```python
def recurse(n):
    if n == 0:
        return 0
    return n + recurse(n-1)

print(recurse(5))   # ?
```

**Output:**

```
15
```

**Explanation:** Simple recursive sum. But if `n` is too large, you’ll hit `RecursionError`.

---

## 9. Function Aliasing

```python
def greet(name):
    return f"Hello {name}"

hi = greet
print(hi("Python"))
```

**Output:**

```
Hello Python
```

**Explanation:** Functions are objects. You can assign them to new variables and call them.

---

## 10. Function in a List

```python
def square(x): return x*x
def cube(x): return x*x*x

funcs = [square, cube]
for f in funcs:
    print(f(3))
```

**Output:**

```
9
27
```

**Explanation:** Functions can be stored in collections and iterated.

---

## 11. Keyword-Only Arguments

```python
def func(a, *, b):
    return a + b

print(func(2, b=3))
print(func(2, 3))   # ?
```

**Error:**

```
TypeError: func() takes 1 positional argument but 2 were given
```

**Explanation:** `*` forces `b` to be keyword-only.

---

## 12. Function as Argument

```python
def apply(func, value):
    return func(value)

print(apply(len, "Python"))
```

**Output:**

```
6
```

**Explanation:** Passing functions to functions is a key functional programming feature.

---

## 13. Closures with State

```python
def counter():
    count = 0
    def inner():
        nonlocal count
        count += 1
        return count
    return inner

c = counter()
print(c())  # 1
print(c())  # 2
```

**Explanation:** `nonlocal` lets nested functions modify enclosing variables, useful for counters.

---

# Key Takeaways (63rd Concept)

* Small problems expose **scope traps, mutable defaults, print vs return confusion**.
* Functions can **return other functions** and **capture variables**.
* **Lambdas in loops** and **default arguments** are common interview tricks.
* `*args` and `**kwargs` give flexibility in passing arguments.
* Functions are **first-class objects**: pass them around, store them, and return them.

---