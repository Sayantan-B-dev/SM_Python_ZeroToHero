# 052-Tuple Unpacking with Python Functions

## 1. What is Tuple Unpacking?

* **Tuple unpacking** means breaking a tuple (or iterable) into individual variables.

* Example:

  ```python
  tup = (10, 20, 30)
  a, b, c = tup
  print(a, b, c)  # 10 20 30
  ```

* This concept is often used in **functions** for clarity, flexibility, and cleaner code.

---

## 2. Tuple Unpacking Inside Functions

When a function **returns a tuple**, we can unpack it into multiple variables at once.

### Example 1: Function Returning a Tuple

```python
def min_max_sum(numbers):
    return min(numbers), max(numbers), sum(numbers)

low, high, total = min_max_sum([5, 10, 15, 20])
print("Lowest:", low)    # 5
print("Highest:", high)  # 20
print("Sum:", total)     # 50
```

Here, the tuple `(min, max, sum)` is unpacked into `low, high, total`.

---

### Example 2: Swapping Variables with Tuple Unpacking

```python
def swap(a, b):
    return b, a

x, y = swap(5, 10)
print(x, y)  # 10 5
```

---

## 3. Tuple Unpacking in Function Parameters (Function Calls)

Python allows unpacking when **passing arguments to a function** using the `*` operator.

### Example 1: Passing a Tuple as Arguments

```python
def add(a, b, c):
    return a + b + c

values = (2, 4, 6)

# Unpack tuple into arguments
print(add(*values))  # 12
```

Here, `*values` unpacks `(2, 4, 6)` into `a=2, b=4, c=6`.

---

### Example 2: Mixing Positional and Unpacked Arguments

```python
def power(base, exp):
    return base ** exp

args = (2, 3)
print(power(*args))       # 8
print(power(5, *args[1:]))  # 5**3 = 125
```

---

### Example 3: Using Multiple Tuples in Function Call

```python
def multiply(a, b, c):
    return a * b * c

t1 = (2, 3)
t2 = (4,)
print(multiply(*t1, *t2))  # 24
```

Here, `*t1` unpacks into `(2, 3)` and `*t2` unpacks into `(4)`.

---

## 4. Function Returning Multiple Tuples and Unpacking

You can even nest unpacking.

```python
def get_coordinates():
    return (10, 20), (30, 40)

(start_x, start_y), (end_x, end_y) = get_coordinates()
print(start_x, start_y)  # 10 20
print(end_x, end_y)      # 30 40
```

---

## 5. Why Use Tuple Unpacking in Functions?

1. **Cleaner code**: No need to access indices like `result[0]`, `result[1]`.
2. **More readable**: You assign meaningful variable names directly.
3. **Flexible argument passing**: You can easily pass pre-packed values into functions.
4. **Supports multiple return values naturally**: Python doesn’t support true multiple returns, but tuples plus unpacking give that effect.

---

## 6. Best Practices

* Always unpack into **meaningful variable names**, not just `a, b, c` unless it’s temporary.
* Use unpacking to keep code concise but avoid overcomplicating with too many unpack levels.
* Combine with `*args` in functions when the number of inputs may vary.

---

## Summary (52nd Concept)

* **Tuple unpacking inside functions**: Assigns function-returned tuples to variables directly.
* **Tuple unpacking in function calls**: Uses `*tuple` to expand values as individual arguments.
* Useful for **multiple returns, swapping, flexible function calls, and readability**.

---