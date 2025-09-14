# 024-Print Formatting with Strings

---

### 1. **Basic `print()`**

```python
name = "Alice"
age = 25
print("My name is", name, "and I am", age, "years old.")
```

* Uses commas → automatically adds spaces.
* Works, but not flexible for complex formatting.

---

### 2. **Old-Style String Formatting (`%`)**

* Syntax: `'string % type' % value`

```python
fruit = "apples"
count = 5
print("I like %s" % fruit)       # 'I like apples'
print("I have %d %s" % (count, fruit))  # 'I have 5 apples'
print("Price: %.2f" % 3.14159)   # 'Price: 3.14' → float with 2 decimals
```

* Format types:

  * `%s` → string
  * `%d` → integer
  * `%f` → float
  * `%.2f` → float with 2 decimal places

---

### 3. **`.format()` Method**

* Use `{}` as placeholders and call `.format()`:

```python
name = "Bob"
age = 30
print("My name is {} and I am {} years old.".format(name, age))
```

#### **Indexing**

```python
print("{1} is {0} years old.".format(age, name))  # 'Bob is 30 years old.'
```

#### **Named Variables**

```python
print("My name is {n} and I am {a} years old.".format(n=name, a=age))
```

#### **Float Formatting**

```python
pi = 3.14159265
print("Pi rounded: {:.2f}".format(pi))       # 2 decimals → 3.14
print("Width 10: {:10.2f}".format(pi))       # width 10, 2 decimals → '      3.14'
```

#### **Alignment**

```python
text = "Hello"
print("{:<10}".format(text))  # left-aligned → 'Hello     '
print("{:>10}".format(text))  # right-aligned → '     Hello'
print("{:^10}".format(text))  # centered → '  Hello   '
```

---

### 4. **f-Strings (Python 3.6+)**

* Prefix string with `f` and embed variables in `{}`:

```python
name = "Alice"
age = 25
print(f"My name is {name} and I am {age} years old.")
```

#### **Expressions inside f-strings**

```python
print(f"Next year I will be {age + 1}")
```

#### **Float Formatting**

```python
pi = 3.14159265
print(f"Pi: {pi:.2f}")        # 2 decimals → 3.14
print(f"Pi: {pi:10.2f}")      # width 10, 2 decimals → '      3.14'
print(f"Pi: {pi:<10.2f}End")  # left-aligned
print(f"Pi: {pi:^10.2f}End")  # centered
```

#### **Using variables in the same line**

```python
width, precision = 10, 4
print(f"Pi: {pi:{width}.{precision}f}")
```

---

### 5. **Comparison Between Methods**

| Method         | Syntax Example                 | Notes                                             |
| -------------- | ------------------------------ | ------------------------------------------------- |
| `%` formatting | `"I like %s" % fruit`          | Old style, still works                            |
| `.format()`    | `"My name is {}".format(name)` | Flexible, indexing, named variables, alignment    |
| `f-string`     | `f"My name is {name}"`         | Fast, readable, supports expressions, Python 3.6+ |

---

### 6. **Key Tips**

* Use **f-strings** for readability and expressions.
* Use `.format()` if you need **Python <3.6 compatibility**.
* Float formatting: `{value:width.precisionf}`
* Alignment: `<` left, `>` right, `^` center.
* `%` style still works but is mostly legacy.

---