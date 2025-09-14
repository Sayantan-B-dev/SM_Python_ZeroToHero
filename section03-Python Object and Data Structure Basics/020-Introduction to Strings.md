# 020-Introduction to Strings

---

### 1. **Definition**

* A **string (`str`)** is a sequence of characters enclosed in **single quotes `'...'`** or **double quotes `"..."`**.

```python
s1 = "Hello"
s2 = 'Python'
```

---

### 2. **Using Single and Double Quotes Together**

* Useful when a string contains quotes.

```python
text1 = "He said, 'Hello!'"
text2 = 'She replied, "Hi!"'
```

---

### 3. **Indexing in Strings**

* Strings are **ordered sequences**.
* Each character has an **index** starting from 0.

```python
s = "Python"
print(s[0])   # 'P'
print(s[3])   # 'h'
print(s[-1])  # 'n' (last character)
```

---

### 4. **Slicing Strings**

* Syntax: `string[start:stop:step]`

  * **start** → Starting index (inclusive)
  * **stop** → Ending index (exclusive)
  * **step** → Interval between indices

```python
s = "Python"
print(s[0:4])    # 'Pyth' (0 to 3)
print(s[::2])    # 'Pto' (every 2nd character)
print(s[1:5:2])  # 'yh' (indexes 1 and 3)
print(s[::-1])   # 'nohtyP' (reversed string)
```

---

### 5. **Escape Sequences**

* Special characters inside strings using `\`.
  \| Escape Sequence | Meaning |
  \|-----------------|---------|
  \| `\'` | Single quote |
  \| `\"` | Double quote |
  \| `\\` | Backslash |
  \| `\n` | New line |
  \| `\t` | Tab |
  \| `\r` | Carriage return |
  \| `\b` | Backspace |

**Example:**

```python
text = "Hello\nWorld"
print(text)
# Output:
# Hello
# World
```

---

### 6. **Length of a String**

* Use `len()` to get the number of characters in a string:

```python
s = "Python"
len(s)  # 6
```

---

### 7. **Summary**

* Strings can be enclosed in `'` or `"`.
* Indexing starts at 0; negative indexing counts from the end.
* Slicing allows extracting parts of a string.
* Escape sequences handle special characters.
* `len()` measures string length.

---