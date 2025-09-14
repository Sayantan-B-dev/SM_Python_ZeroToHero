# 116-Python Regular Expressions Part One

## **1. What is Regex?**

* **Regex (Regular Expression)** is a **pattern matching language** used to find, search, replace, or split strings.
* In Python, regex is handled via the **`re` module**.

---

## **2. Importing `re` Module**

```python
import re
```

---

## **3. Basic Patterns**

* `\d` → any digit `[0-9]`
* `\d{2}` → exactly 2 digits
* `.` → any character
* `\w` → alphanumeric character `[a-zA-Z0-9_]`
* `\s` → whitespace

### **Example: Matching "55-55"**

```python
text = "The date is 55-55 in the text."

# Option 1: Using \d\d-\d\d
pattern = r"\d\d-\d\d"
match = re.search(pattern, text)
print(match)  # <re.Match object ...>
print(match.group())  # 55-55

# Option 2: Using \d{2}-\d{2}
pattern2 = r"\d{2}-\d{2}"
print(re.findall(pattern2, text))  # ['55-55']
```

---

## **4. `re.search()` vs `re.findall()` vs `re.finditer()`**

1. **`re.search(pattern, text)`**

   * Finds **first occurrence** of the pattern
   * Returns a **match object**

```python
match = re.search(r'\d{2}-\d{2}', text)
if match:
    print(match.group())  # First match
    print(match.span())   # Position (start, end)
```

2. **`re.findall(pattern, text)`**

   * Returns a **list of all matches**

```python
text = "Dates: 12-05, 23-06, 01-01"
all_matches = re.findall(r'\d{2}-\d{2}', text)
print(all_matches)  # ['12-05', '23-06', '01-01']
```

3. **`re.finditer(pattern, text)`**

   * Returns an **iterator of match objects**
   * Can get **each match and its position**

```python
for m in re.finditer(r'\d{2}-\d{2}', text):
    print(m.group(), m.span())
```

**Output:**

```
12-05 (7, 12)
23-06 (14, 19)
01-01 (21, 26)
```

---

## **5. Using Groups and Capture**

```python
text = "Call me at 123-456-7890"
pattern = r"(\d{3})-(\d{3})-(\d{4})"
match = re.search(pattern, text)
if match:
    print(match.group())    # Full match: 123-456-7890
    print(match.group(1))   # First group: 123
    print(match.group(2))   # Second group: 456
    print(match.group(3))   # Third group: 7890
```

* **Groups** allow capturing specific parts of a pattern.

---

## **6. Anchors and Boundaries (Optional)**

* `^` → start of string
* `$` → end of string
* `\b` → word boundary

```python
text = "Hello 55-55 and 12-34"
print(re.findall(r'\b\d{2}-\d{2}\b', text))  # ['55-55', '12-34']
```

---

## **7. Summary Table**

| Function        | Description               | Returns                              |
| --------------- | ------------------------- | ------------------------------------ |
| `re.search()`   | First occurrence          | Match object                         |
| `re.findall()`  | All occurrences           | List of matches                      |
| `re.finditer()` | Iterator of match objects | Iterator with `.group()` & `.span()` |
| `match.group()` | Get matched string        | String                               |
| `match.span()`  | Get start and end index   | Tuple (start, end)                   |

---