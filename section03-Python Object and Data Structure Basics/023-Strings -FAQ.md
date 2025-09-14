# 023-Strings -FAQ

---

### 1. **What is a string?**

* A string is a **sequence of characters** enclosed in `' '` (single quotes), `" "` (double quotes), or `''' '''` / `""" """` (triple quotes for multi-line strings).

---

### 2. **Are strings mutable or immutable?**

* **Immutable** – once created, you cannot change individual characters.

```python
s = "Python"
# s[0] = "p" ❌ Error
```

---

### 3. **How do I concatenate strings?**

```python
s1 = "Hello"
s2 = "World"
s3 = s1 + " " + s2  # 'Hello World'
```

---

### 4. **Can I multiply a string?**

```python
s = "Hi! "
s * 3  # 'Hi! Hi! Hi! '
```

---

### 5. **How do I access characters in a string?**

* **Indexing:**

```python
s = "Python"
s[0]   # 'P' → first character
s[-1]  # 'n' → last character
```

* **Slicing:**

```python
s[1:4]    # 'yth' → characters from index 1 to 3
s[::2]    # 'Pto' → every 2nd character
s[::-1]   # 'nohtyP' → reversed string
```

---

### 6. **What are escape sequences?**

* Special characters with `\` for formatting or including quotes:

```python
\n → newline
\t → tab
\\ → backslash
\' → single quote
\" → double quote
```

---

### 7. **How do I split a string?**

```python
text = "Python is fun"
words = text.split()  # ['Python', 'is', 'fun']
csv = "a,b,c"
csv_list = csv.split(",")  # ['a','b','c']
```

---

### 8. **How do I join a list of strings?**

```python
words = ['Hello', 'Python']
sentence = " ".join(words)  # 'Hello Python'
```

---

### 9. **How to check the length of a string?**

```python
s = "Python"
len(s)  # 6
```

---

### 10. **Common string checks**

| Check            | Example                     | Result |
| ---------------- | --------------------------- | ------ |
| Is alphabetic?   | `"abc".isalpha()`           | True   |
| Is alphanumeric? | `"abc123".isalnum()`        | True   |
| Is digit?        | `"123".isdigit()`           | True   |
| Is whitespace?   | `"   ".isspace()`           | True   |
| Starts/Ends with | `"Python".startswith("Py")` | True   |

---

### 11. **How to change case?**

```python
s = "python"
s.upper()   # 'PYTHON'
s.lower()   # 'python'
s.capitalize() # 'Python'
s.title()      # 'Python' (each word capitalized)
```

---

### 12. **How to replace part of a string?**

```python
s = "Hello World"
s.replace("World", "Python")  # 'Hello Python'
```

---

### 13. **Tricky / Common Issues**

* **Negative indexing and slicing:** `s[-1]` gives last character, slicing with negative step reverses string.
* **Strings are immutable:** operations return **new strings**, original stays unchanged.
* **Whitespace matters:** `"hello"` ≠ `" hello "` unless stripped with `strip()`.

---

### 14. **Multi-line Strings**

```python
s = """This is
a multi-line
string."""
```

---

### 15. **Why use triple quotes?**

* For **multi-line strings** or strings containing both single and double quotes without escaping.

---