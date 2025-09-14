# 022-String Properties and Methods

---

### 1. **Strings Are Immutable**

* Once created, **you cannot change a string in place**.

```python
s = "Python"
# s[0] = "p"  ❌ Error
# Instead, create a new string:
s = "p" + s[1:]  # 'python'
```

---

### 2. **String Concatenation**

* Combine strings using `+` operator:

```python
s1 = "Hello"
s2 = "World"
s3 = s1 + " " + s2  # 'Hello World'
```

---

### 3. **String Multiplication**

* Repeat strings using `*` operator:

```python
s = "Hi! "
s * 3  # 'Hi! Hi! Hi! '
```

---

### 4. **Important String Methods**

| Method                              | Description                           | Example                                   |
| ----------------------------------- | ------------------------------------- | ----------------------------------------- |
| `upper()`                           | Converts to uppercase                 | `"hello".upper()` → `'HELLO'`             |
| `lower()`                           | Converts to lowercase                 | `"HELLO".lower()` → `'hello'`             |
| `capitalize()`                      | First letter uppercase                | `"python".capitalize()` → `'Python'`      |
| `title()`                           | Capitalizes first letter of each word | `"hello world".title()` → `'Hello World'` |
| `strip()`                           | Removes leading/trailing whitespace   | `"  hi  ".strip()` → `'hi'`               |
| `lstrip()` / `rstrip()`             | Remove left/right whitespace          | `"  hi".lstrip()` → `'hi'`                |
| `replace(old, new)`                 | Replace substring                     | `"Hello".replace("H","J")` → `'Jello'`    |
| `find(sub)` / `index(sub)`          | Find substring index                  | `"Python".find("t")` → 2                  |
| `count(sub)`                        | Count occurrences                     | `"Python".count("o")` → 1                 |
| `startswith(sub)` / `endswith(sub)` | Check start/end                       | `"Python".startswith("Py")` → True        |
| `split(sep)`                        | Split string into list                | `"a,b,c".split(",")` → `['a','b','c']`    |
| `join(iterable)`                    | Join list/iterable into string        | `"-".join(['a','b','c'])` → `'a-b-c'`     |
| `isalnum()`                         | Check if alphanumeric                 | `"abc123".isalnum()` → True               |
| `isalpha()`                         | Check if alphabetic                   | `"abc".isalpha()` → True                  |
| `isdigit()`                         | Check if digits                       | `"123".isdigit()` → True                  |
| `isspace()`                         | Check if whitespace                   | `" ".isspace()` → True                    |

---

### 5. **Splitting Strings**

* `split()` divides string into a list based on a **separator** (default is space):

```python
text = "Python is fun"
words = text.split()  # ['Python', 'is', 'fun']

csv = "a,b,c,d"
csv_list = csv.split(",")  # ['a', 'b', 'c', 'd']
```

* `splitlines()` splits by newlines:

```python
s = "Hello\nWorld"
s.splitlines()  # ['Hello', 'World']
```

---

### 6. **Combining Methods**

* Methods can be **chained**:

```python
text = "  hello world  "
text.strip().title().replace("World", "Python")  # 'Hello Python'
```

---