# 117-Python Regular Expressions Part Two

## **1. Character Classes**

| Symbol | Meaning                                   | Example                            |
| ------ | ----------------------------------------- | ---------------------------------- |
| `\d`   | Any digit `[0-9]`                         | `\d\d` → matches 2 digits          |
| `\D`   | Any non-digit                             | `\D` → matches letters, symbols    |
| `\w`   | Any alphanumeric character `[a-zA-Z0-9_]` | `\w` → letters, digits, underscore |
| `\W`   | Any non-alphanumeric                      | `\W` → symbols, spaces             |
| `\s`   | Any whitespace (`space`, `\t`, `\n`)      | `\s`                               |
| `\S`   | Any non-whitespace                        | `\S`                               |

---

## **2. Quantifiers**

| Quantifier | Meaning                      | Example                     |
| ---------- | ---------------------------- | --------------------------- |
| `{n}`      | Exactly n occurrences        | `\d{3}` → exactly 3 digits  |
| `{n,m}`    | Between n and m occurrences  | `\d{2,5}` → 2 to 5 digits   |
| `{n,}`     | At least n occurrences       | `\d{3,}` → 3 or more digits |
| `*`        | 0 or more occurrences        | `A*` → 0 or more 'A's       |
| `+`        | 1 or more occurrences        | `A+` → 1 or more 'A's       |
| `?`        | 0 or 1 occurrence (optional) | `A?` → 0 or 1 'A'           |

---

## **3. Using `re.search()`**

```python
import re

text = "The date is 12-05 in the text"
pattern = r"\d{2}-\d{2}"

match = re.search(pattern, text)
if match:
    print(match.group())  # Full match: 12-05
```

* `match.group()` → Returns the matched string.
* `match.span()` → Returns `(start, end)` index of the match.

---

## **4. Using Groups**

* Parentheses `()` allow **capturing subgroups**.

```python
text = "The date is 12-05"
pattern = r"(\d{2})-(\d{2})"

match = re.search(pattern, text)
if match:
    print(match.group())    # Full match: 12-05
    print(match.group(1))   # First group: 12
    print(match.group(2))   # Second group: 05
```

---

## **5. Compiling Regex Patterns**

* Use `re.compile()` to **reuse a pattern efficiently**:

```python
pattern = re.compile(r"(\d{2})-(\d{2})")
match = pattern.search("Today is 12-05")
print(match.group(1))  # 12
print(match.group(2))  # 05
```

* Benefits:

  * Better performance if **same regex is used multiple times**
  * Easier to **store and reuse**

---

## **6. Putting it Together: Complex Example**

```python
text = "Dates: 12-05, 23-06, 01-01"
pattern = re.compile(r"(\d{2})-(\d{2})")

for m in pattern.finditer(text):
    print(f"Full: {m.group()}, Month: {m.group(1)}, Day: {m.group(2)}")
```

**Output:**

```
Full: 12-05, Month: 12, Day: 05
Full: 23-06, Month: 23, Day: 06
Full: 01-01, Month: 01, Day: 01
```

---

## **7. Summary Table: Regex Essentials**

| Concept         | Example                       | Notes                             |
| --------------- | ----------------------------- | --------------------------------- |
| Character class | `\d \D \w \W \s \S`           | Match digits, letters, spaces etc |
| Quantifiers     | `{n}`, `{n,m}`, `*`, `+`, `?` | Specify occurrences               |
| Grouping        | `(\d{2})-(\d{2})`             | Capture subparts of match         |
| Compile         | `re.compile(r'pattern')`      | Reusable, efficient regex object  |
| Search          | `re.search(pattern, text)`    | First occurrence                  |
| Find all        | `re.findall(pattern, text)`   | List of all matches               |
| Find iter       | `re.finditer(pattern, text)`  | Iterator of match objects         |

---