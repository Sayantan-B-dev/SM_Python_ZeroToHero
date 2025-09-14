# 062-Nested Statements and Scope

## 1. Scope in Python

* **Scope** defines where a variable can be accessed.
* Python uses the **LEGB rule** to decide which variable to use when there are multiple with the same name.

### LEGB Rule:

1. **L → Local**: Inside the current function.
2. **E → Enclosing**: Inside enclosing functions (nested).
3. **G → Global**: Defined at the top-level of the script/module.
4. **B → Built-in**: Reserved names like `len`, `print`, etc.

---

## 2. Nested Functions and Scope

### Example 1: Basic Nested Function

```python
def outer():
    x = "outer-x"

    def inner():
        x = "inner-x"
        print("Inside inner:", x)
    
    inner()
    print("Inside outer:", x)

outer()
```

**Output:**

```
Inside inner: inner-x
Inside outer: outer-x
```

* `inner()` used its **local `x`**.
* `outer()` used its **own local `x`**, not affected by `inner`.

---

### Example 2: Accessing Enclosing Scope (E in LEGB)

```python
def outer():
    x = "outer-x"

    def inner():
        print("Inner sees:", x)  # No local x, so it looks in enclosing scope
    
    inner()

outer()
```

**Output:**

```
Inner sees: outer-x
```

---

### Example 3: Modifying Enclosing Scope with `nonlocal`

```python
def outer():
    x = "outer-x"

    def inner():
        nonlocal x
        x = "modified by inner"
        print("Inner modified x")

    inner()
    print("Outer after inner:", x)

outer()
```

**Output:**

```
Inner modified x
Outer after inner: modified by inner
```

* Without `nonlocal`, the assignment inside `inner()` would create a new local variable instead of modifying `outer`’s `x`.

---

## 3. Global Scope

### Example 4: Global Variable Access

```python
x = "global-x"

def func():
    print("Inside func:", x)

func()
print("Outside:", x)
```

**Output:**

```
Inside func: global-x
Outside: global-x
```

---

### Example 5: Modifying Global Variable with `global`

```python
x = 5

def update():
    global x
    x = 10

update()
print("x after update:", x)
```

**Output:**

```
x after update: 10
```

⚠️ Using `global` often leads to **side effects** and is **bad practice** in production code.

---

## 4. Better Option than `global` → Pass as Parameter

Instead of modifying a global variable, **return the value** and reassign:

```python
x = 5

def update(val):
    val = val + 5
    return val

x = update(x)
print("x after update:", x)
```

**Output:**

```
x after update: 10
```

This avoids hidden state changes.

---

## 5. Comprehensive Example – LEGB in Action

```python
y = "global-y"

def outer():
    y = "outer-y"
    
    def inner():
        y = "inner-y"
        print("1:", y)  # Local
    
    def inner2():
        print("2:", y)  # Enclosing
    
    def inner3():
        print("3:", len([1,2,3]))  # Built-in
    
    inner()
    inner2()
    inner3()

outer()
print("4:", y)  # Global
```

**Output:**

```
1: inner-y
2: outer-y
3: 3
4: global-y
```

This demonstrates **all 4 LEGB levels**.

---

## 6. Tricky Interview Examples

### Example 6: Shadowing Global Variables

```python
count = 100

def func():
    count = 50
    print(count)

func()
print(count)
```

**Output:**

```
50
100
```

* The `count` inside function is **local**, global `count` is untouched.

---

### Example 7: Mutable Objects Trap

```python
nums = [1, 2, 3]

def modify(lst):
    lst.append(4)   # modifies in-place
    return lst

modify(nums)
print(nums)
```

**Output:**

```
[1, 2, 3, 4]
```

* Even without `global`, **mutable objects** can be modified.
* Interviewers test this to check if you know side effects of mutables.

---

## 7. Key Takeaways

1. **LEGB Rule** controls variable resolution.
2. `global` → modifies global variables but should be avoided.
3. `nonlocal` → modifies enclosing function variables.
4. Better practice: pass values as **parameters** and return results.
5. Mutables (lists, dicts, sets) can be **modified inside functions** without declaring global.

---