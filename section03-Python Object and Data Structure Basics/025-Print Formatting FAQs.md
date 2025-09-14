# 025-Print Formatting FAQs

---

### **1. What is `.format()` and why use it?**

* `.format()` allows **inserting variables into strings** using `{}` placeholders.
* More flexible than `%` formatting.

```python
name = "Alice"
age = 25
print("My name is {} and I am {} years old.".format(name, age))
```

---

### **2. How do I use indexing with `.format()`?**

* You can **reorder arguments** by index:

```python
print("{1} is {0} years old.".format(age, name))  # 'Alice is 25 years old.'
```

---

### **3. Can I use variable names with `.format()`?**

```python
print("My name is {n} and I am {a} years old.".format(n=name, a=age))
```

* **Yes**, makes code more readable and avoids order confusion.

---

### **4. How do I format floats with `.format()`?**

```python
pi = 3.14159265
print("{:.2f}".format(pi))         # 2 decimals → 3.14
print("{:10.2f}".format(pi))       # width 10 → '      3.14'
```

---

### **5. How do I align text/numbers using `.format()`?**

```python
text = "Hi"
print("{:<10}".format(text))  # left-aligned
print("{:>10}".format(text))  # right-aligned
print("{:^10}".format(text))  # centered
```

---

### **6. What is an f-String?**

* **f-Strings** are **formatted string literals**, introduced in Python 3.6.
* Embed **variables or expressions directly inside `{}`**.

```python
name = "Bob"
age = 30
print(f"My name is {name} and I am {age} years old.")
```

---

### **7. Can f-Strings evaluate expressions?**

```python
x, y = 5, 10
print(f"{x} + {y} = {x + y}")  # '5 + 10 = 15'
```

---

### **8. How do I format floats in f-Strings?**

```python
pi = 3.14159265
print(f"Pi: {pi:.2f}")      # 2 decimals → 3.14
print(f"Pi: {pi:10.2f}")    # width 10 → '      3.14'
print(f"Pi: {pi:<10.2f}End")  # left-aligned
```

---

### **9. Can I use variables for width and precision in f-Strings?**

```python
width, precision = 10, 4
print(f"Pi: {pi:{width}.{precision}f}")  # width 10, 4 decimals → '    3.1416'
```

---

### **10. When should I use `.format()` vs f-Strings?**

| Feature             | `.format()`           | f-String  |
| ------------------- | --------------------- | --------- |
| Python Version      | Works in 2.7+ and 3.x | 3.6+ only |
| Expressions         | ❌                     | ✅         |
| Readability         | Moderate              | High      |
| Variable Name Usage | ✅                     | ✅         |
| Alignment & Float   | ✅                     | ✅         |

---

### **11. Can f-Strings call functions inside `{}`?**

```python
def greet(name):
    return f"Hello {name}!"
print(f"{greet('Alice')}")  # 'Hello Alice!'
```

---

### **12. Mixing `.format()` and f-Strings**

* **Avoid mixing** in the same string; pick one style for clarity.

---