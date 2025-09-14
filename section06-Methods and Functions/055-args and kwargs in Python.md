# 055-args and kwargs in Python

## 1. The Basics

### `*args`

* Collects **positional arguments** into a **tuple**.
* Useful when you don’t know beforehand how many positional arguments a caller will pass.

Example:

```python
def add_all(*args):
    return sum(args)

print(add_all(1, 2, 3))       # 6
print(add_all(5, 10, 15, 20)) # 50
```

Here, `args` behaves like `(1,2,3)` or `(5,10,15,20)`.

---

### `**kwargs`

* Collects **keyword arguments** into a **dictionary**.
* Useful when you don’t know beforehand what named arguments will be passed.

Example:

```python
def introduce(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

introduce(name="Shayantani", age=26, hobby="Music")
```

Output:

```
name: Shayantani
age: 26
hobby: Music
```

---

## 2. Why We Need `*args` and `**kwargs`

1. **Flexibility** → Accept any number of arguments (no fixed function signature).
2. **Reusable code** → Functions can adapt to different inputs.
3. **Wrapper functions / decorators** → Often used when wrapping other functions.
4. **Default extensibility** → You can add extra arguments later without breaking old code.
5. **Mixing positional and keyword args** → Allows structured handling of both.

---

## 3. Rules of Argument Order

When defining functions in Python, the order should be:

1. Regular positional parameters
2. `*args`
3. Default parameters
4. `**kwargs`

Example:

```python
def demo(a, b, *args, c=10, **kwargs):
    print("a:", a)
    print("b:", b)
    print("args:", args)
    print("c:", c)
    print("kwargs:", kwargs)

demo(1, 2, 3, 4, 5, c=20, x=100, y=200)
```

Output:

```
a: 1
b: 2
args: (3, 4, 5)
c: 20
kwargs: {'x': 100, 'y': 200}
```

---

## 4. Examples in Action

### Example 1: Calculator With Any Number of Inputs

```python
def multiply(*args):
    result = 1
    for num in args:
        result *= num
    return result

print(multiply(2, 3, 4))  # 24
print(multiply(10))       # 10
```

---

### Example 2: Formatting Function With Named Inputs

```python
def describe_person(**kwargs):
    details = [f"{key}={value}" for key, value in kwargs.items()]
    return ", ".join(details)

print(describe_person(name="Amit", age=30, city="Kolkata"))
# name=Amit, age=30, city=Kolkata
```

---

### Example 3: Mixing Both

```python
def mix_demo(*args, **kwargs):
    print("Positional:", args)
    print("Keyword:", kwargs)

mix_demo(1, 2, 3, name="Raj", hobby="Cricket")
```

Output:

```
Positional: (1, 2, 3)
Keyword: {'name': 'Raj', 'hobby': 'Cricket'}
```

---

### Example 4: Passing Lists and Dicts With Unpacking

You can also **unpack** iterables and dictionaries when calling a function.

```python
def show(a, b, c):
    print(a, b, c)

nums = [1, 2, 3]
show(*nums)   # same as show(1, 2, 3)

person = {"a": "Alice", "b": "Bob", "c": "Charlie"}
show(**person)   # same as show(a="Alice", b="Bob", c="Charlie")
```

---

### Example 5: Wrapper Function Using Both

This is common in decorators and function chaining.

```python
def wrapper(func):
    def inner(*args, **kwargs):
        print("Before function call")
        result = func(*args, **kwargs)
        print("After function call")
        return result
    return inner

@wrapper
def greet(name, msg="Hello"):
    print(f"{msg}, {name}!")

greet("Shayantani")
```

---

## 5. Key Takeaways (55th Concept)

* `*args` → collects positional arguments into a tuple.
* `**kwargs` → collects keyword arguments into a dictionary.
* Together, they allow **dynamic, flexible, and reusable functions**.
* Useful in building wrappers, decorators, APIs, and libraries where you cannot fix the number or type of arguments.
* Can also be **unpacked** when calling functions (`*list`, `**dict`).

---