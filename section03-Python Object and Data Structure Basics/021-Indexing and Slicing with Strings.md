# 021-Indexing and Slicing with Strings

---

### 1. **String Indexing**

* Strings are **ordered sequences**; each character has an **index**.
* **Positive indexing:** starts from 0

```python
s = "Python"
s[0]  # 'P'
s[3]  # 'h'
```

* **Negative indexing:** starts from -1 (last character)

```python
s[-1]  # 'n'
s[-3]  # 'h'
```

---

### 2. **Basic Slicing**

* Syntax: `string[start:stop:step]`

  * **start** → starting index (inclusive)
  * **stop** → ending index (exclusive)
  * **step** → interval between indices

```python
s = "Python"
s[0:4]   # 'Pyth' → indexes 0 to 3
s[2:5]   # 'tho' → indexes 2 to 4
s[:3]    # 'Pyt' → start defaults to 0
s[3:]    # 'hon' → stop defaults to end
```

---

### 3. **Step / Skipping Characters**

```python
s = "Python"
s[::2]   # 'Pto' → every 2nd character
s[1::2]  # 'yhn' → start from index 1
s[::-1]  # 'nohtyP' → reversed string
s[::-2]  # 'nhy' → reversed skipping every 2nd character
```

---

### 4. **Reverse Strings**

* Most common methods:

```python
s = "Python"
s[::-1]           # slicing trick → 'nohtyP'
''.join(reversed(s))  # using reversed() → 'nohtyP'
```

---

### 5. **Tricky / Less Known Cases**

1. **Out-of-bounds indices**

```python
s = "Python"
s[0:100]   # 'Python' → no error, just stops at end
s[10:20]   # '' → empty string
```

2. **Negative slicing**

```python
s = "Python"
s[-5:-2]   # 'yth' → from index -5 to -3
```

3. **Step with negative numbers**

* Reversing part of a string:

```python
s = "Python"
s[5:2:-1]  # 'noh' → indexes 5,4,3
```

4. **Skipping beyond string length**

```python
s = "Python"
s[::10]  # 'P' → picks every 10th character
```

5. **Combining start, stop, step**

```python
s = "Python"
s[4:1:-1]  # 'ohy' → indexes 4,3,2
s[-2:-5:-1] # 'ohy' → negative indexing reverse
```

6. **Empty slices**

* Occurs when slicing **step direction doesn’t match indices**:

```python
s[1:5:-1]  # '' → step is -1 but start < stop
```

---

### 6. **Summary**

* Indexing: access single characters (positive or negative).
* Slicing: extract substrings with `[start:stop:step]`.
* Reverse: `s[::-1]`.
* Step can be negative to reverse and skip characters.
* Python is **tolerant with out-of-range indices**, but step direction matters.

---