# 118-Python Regular Expressions Part Three

## **1. Pipe `|` Operator (OR)**

* Acts as **logical OR** in regex.
* Matches **either pattern on the left or right**.

```python
import re

text = "I like cats and dogs"
pattern = r"cats|dogs"

matches = re.findall(pattern, text)
print(matches)  # ['cats', 'dogs']
```

* Useful for **matching multiple alternatives** in a single regex.

---

## **2. Period `.` as Wildcard**

* Matches **any single character except newline `\n`**.

```python
text = "the cat sat on the floor watching a bat"
pattern = r"..a"  # Any 2 characters followed by 'a'
matches = re.findall(pattern, text)
print(matches)  # ['the', ' cat', ' sat', ' wat', ' bat']
```

* Very flexible for **pattern variations**.

---

## **3. Start `^` and End `$` Anchors**

```python
text1 = "123abc"
pattern = r"^\d"  # Checks if string **starts with a digit**
match = re.search(pattern, text1)
print(match.group())  # 1

pattern2 = r"\d$"    # Checks if string **ends with a digit**
text2 = "abc123"
print(re.search(pattern2, text2).group())  # 3
```

---

## **4. Character Sets `[]` and Quantifiers**

* `[abc]` → Match **any one character in set**
* `[^abc]` → Match **any character NOT in set** (negation)
* `+` → **One or more occurrences**

### **Example 1: Extract numbers from string**

```python
text = "Phone: 123-456-7890"
numbers = re.findall(r'[\d]+', text)
print(numbers)  # ['123', '456', '7890']
```

### **Example 2: Remove punctuation and split words**

```python
test_string = "Hello! This, is a test."
clean = re.findall(r"[^!,. ]+", test_string)
print(clean)  # ['Hello', 'This', 'is', 'a', 'test']
result = " ".join(clean)
print(result)  # 'Hello This is a test'
```

---

## **5. Dash-Mixed Words**

* Use `[\w-]+` to **match words that can include dashes**:

```python
text = "My email is test-user@example.com and my code is A-123-B"
pattern = r'[\w-]+'
matches = re.findall(pattern, text)
print(matches)  
# ['My', 'email', 'is', 'test-user', 'example', 'com', 'and', 'my', 'code', 'is', 'A-123-B']
```

* Useful for **emails, hyphenated words, or codes**.

---

## **6. Summary Table of Additional Syntax**

| Syntax   | Meaning / Use                           | Example     |       |       |
| -------- | --------------------------------------- | ----------- | ----- | ----- |
| \`       | \`                                      | OR operator | \`cat | dog\` |
| `.`      | Wildcard (any character except newline) | `..a`       |       |       |
| `^`      | Start of string                         | `^\d`       |       |       |
| `$`      | End of string                           | `\d$`       |       |       |
| `[]`     | Character set                           | `[abc]`     |       |       |
| `[^]`    | Negation (not in set)                   | `[^!,. ]`   |       |       |
| `+`      | One or more occurrences                 | `\d+`       |       |       |
| `\w`     | Alphanumeric + underscore               | `\w+`       |       |       |
| `[\w-]+` | Word including hyphen                   | `A-123-B`   |       |       |

---