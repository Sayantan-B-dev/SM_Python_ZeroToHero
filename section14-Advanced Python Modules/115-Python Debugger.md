# 115-Python Debugger


## **1. What is `pdb`?**

* `pdb` = **Python Debugger**.
* Allows you to **pause a program**, inspect variables, step through code, and find bugs interactively.
* Works for **any Python script**.

---

## **2. Importing `pdb` and Setting a Breakpoint**

```python
import pdb

def add(a, b):
    pdb.set_trace()  # Pause execution here
    result = a + b
    return result

x = 5
y = 10
sum_xy = add(x, y)
print("Sum:", sum_xy)
```

* When the program reaches `pdb.set_trace()`, it **pauses execution** and opens an **interactive prompt**.

---

## **3. Common `pdb` Commands**

| Command           | Description                                         |
| ----------------- | --------------------------------------------------- |
| `n` or `next`     | Execute **next line** in the current function       |
| `s` or `step`     | Step **into function** calls                        |
| `c` or `continue` | Continue execution until next breakpoint or end     |
| `l` or `list`     | Show **current lines of code** around breakpoint    |
| `p <variable>`    | **Print value** of a variable                       |
| `q` or `quit`     | Quit debugger and stop program                      |
| `b <line>`        | Set **breakpoint** at a specific line               |
| `!<statement>`    | Execute a Python statement without leaving debugger |

---

## **4. Example Workflow**

```python
import pdb

def factorial(n):
    pdb.set_trace()  # Pause here
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)

print(factorial(5))
```

**Steps in debugger:**

1. Program pauses at `pdb.set_trace()`.
2. Use `p n` to see current value of `n`.
3. Use `n` to go to next line.
4. Use `s` to step into recursive call.
5. Continue with `c` to finish execution.

---

## **5. Practical Tips**

1. Place `pdb.set_trace()` **just before the suspected bug**.
2. Inspect variables with `p <var>`.
3. Step into loops and functions to **understand flow**.
4. You can combine **conditional breakpoints**:

```python
import pdb

for i in range(10):
    if i == 5:
        pdb.set_trace()
    print(i)
```

* Pauses only when `i == 5`.

---

## **6. Alternative Ways to Run `pdb`**

1. **From terminal**:

```bash
python -m pdb myscript.py
```

* Runs the script in **interactive debugging mode**.

2. **Using IDEs**: Most modern IDEs (PyCharm, VSCode) integrate `pdb` automatically.

---

## **Summary**

* **`pdb.set_trace()`** = Pause program anywhere.
* Commands:

  * `n` = next line
  * `s` = step into
  * `c` = continue
  * `p var` = inspect variable
  * `q` = quit debugger
* Helps to **inspect state, follow execution, and debug complex code**.

---