# 019-Variable Assignments

---

### 1. **Variable Assignment**

* Variables store data in Python.
* No need to declare type explicitly (dynamic typing).

```python
x = 10       # integer
name = "John"  # string
pi = 3.14     # float
```

* You can assign multiple variables in one line:

```python
a, b, c = 5, 3.2, "Hello"
```

* You can assign the same value to multiple variables:

```python
x = y = z = 0
```

---

### 2. **Rules for Variable Names**

1. Can contain letters, numbers, and underscores (`_`).
2. Must **start with a letter or underscore** (not a number).
3. **Case-sensitive:** `var` and `Var` are different.
4. Cannot be Python **keywords** (`if`, `for`, `class`, etc.).
5. Avoid special characters or spaces.

**Examples:**

```python
valid_var = 5
_var2 = "Hello"
VarName = 10
```

```python
2var = 5      # ❌ Invalid
my-var = 3    # ❌ Invalid
```

---

### 3. **Dynamic Typing in Python**

* Python is **dynamically typed**, meaning the type of a variable is determined **at runtime** and can change.

```python
x = 5       # x is int
x = "Hi"    # now x is string
```

**Pros of Dynamic Typing**

* **Flexible:** No need to declare types explicitly.
* **Faster to write code** → Less boilerplate.
* **Easy prototyping** → Good for beginners and rapid development.

**Cons of Dynamic Typing**

* **Type errors at runtime** → Can lead to unexpected bugs.
* **Harder to maintain** → Large codebases may become confusing.
* **Performance:** Slower than statically typed languages in some cases.

---

### 4. **Checking Variable Type**

* Use the `type()` function:

```python
x = 10
type(x)  # <class 'int'>

y = 3.14
type(y)  # <class 'float'>

z = "Python"
type(z)  # <class 'str'>
```

---

### 5. **Best Practices**

* Use **descriptive variable names**.
* Avoid changing variable types frequently in the same scope.
* Consider **type hints** for large projects:

```python
x: int = 5
name: str = "Alice"
```

---