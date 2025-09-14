# 152-Advanced Strings

# 📝 Python Advanced String Methods Cheat Sheet

---

## 🔹 1. Case Conversion

| Method           | Example                       | Result                |
| ---------------- | ----------------------------- | --------------------- |
| `s.capitalize()` | `"hello".capitalize()`        | `"Hello"`             |
| `s.upper()`      | `"Hi".upper()`                | `"HI"`                |
| `s.lower()`      | `"Hi".lower()`                | `"hi"`                |
| `s.title()`      | `"welcome to python".title()` | `"Welcome To Python"` |
| `s.swapcase()`   | `"PyThOn".swapcase()`         | `"pYtHoN"`            |

---

## 🔹 2. Search & Count

| Method            | Example                    | Result                             |
| ----------------- | -------------------------- | ---------------------------------- |
| `s.count(x)`      | `"banana".count("a")`      | `3`                                |
| `s.find(x)`       | `"banana".find("na")`      | `2` (first index, -1 if not found) |
| `s.rfind(x)`      | `"banana".rfind("na")`     | `4` (last index)                   |
| `s.index(x)`      | `"banana".index("na")`     | `2` (error if not found)           |
| `s.rindex(x)`     | `"banana".rindex("na")`    | `4`                                |
| `s.startswith(x)` | `"hello".startswith("he")` | `True`                             |
| `s.endswith(x)`   | `"hello".endswith("lo")`   | `True`                             |

---

## 🔹 3. Alignment & Formatting

| Method              | Example                | Result     |
| ------------------- | ---------------------- | ---------- |
| `s.center(w, fill)` | `"hi".center(6, "-")`  | `"--hi--"` |
| `s.ljust(w, fill)`  | `"hi".ljust(6, ".")`   | `"hi...."` |
| `s.rjust(w, fill)`  | `"hi".rjust(6, ".")`   | `"....hi"` |
| `s.zfill(w)`        | `"42".zfill(5)`        | `"00042"`  |
| `s.expandtabs(n)`   | `"1\t2".expandtabs(4)` | `"1   2"`  |

---

## 🔹 4. Splitting & Joining

| Method             | Example                   | Result              |
| ------------------ | ------------------------- | ------------------- |
| `s.split()`        | `"a b c".split()`         | `['a','b','c']`     |
| `s.split(",")`     | `"a,b,c".split(",")`      | `['a','b','c']`     |
| `s.rsplit(",", 1)` | `"a,b,c".rsplit(",", 1)`  | `['a,b','c']`       |
| `s.partition(x)`   | `"a=b".partition("=")`    | `('a', '=', 'b')`   |
| `s.rpartition(x)`  | `"a=b=c".rpartition("=")` | `('a=b', '=', 'c')` |
| `s.splitlines()`   | `"a\nb".splitlines()`     | `['a','b']`         |
| `'sep'.join(list)` | `",".join(['a','b'])`     | `"a,b"`             |

---

## 🔹 5. Stripping (remove characters)

| Method           | Example                | Result |
| ---------------- | ---------------------- | ------ |
| `s.strip()`      | `"  hi  ".strip()`     | `"hi"` |
| `s.lstrip()`     | `"  hi".lstrip()`      | `"hi"` |
| `s.rstrip()`     | `"hi  ".rstrip()`      | `"hi"` |
| `s.strip("!?.")` | `"!?hi?".strip("!?.")` | `"hi"` |

---

## 🔹 6. Checking String Properties (Boolean)

| Method            | Example                   | Result  |
| ----------------- | ------------------------- | ------- |
| `s.isalnum()`     | `"abc123".isalnum()`      | `True`  |
| `s.isalpha()`     | `"abc".isalpha()`         | `True`  |
| `s.isdigit()`     | `"123".isdigit()`         | `True`  |
| `s.isdecimal()`   | `"²".isdecimal()`         | `False` |
| `s.isnumeric()`   | `"½".isnumeric()`         | `True`  |
| `s.islower()`     | `"abc".islower()`         | `True`  |
| `s.isupper()`     | `"ABC".isupper()`         | `True`  |
| `s.istitle()`     | `"Hello World".istitle()` | `True`  |
| `s.isascii()`     | `"hello".isascii()`       | `True`  |
| `s.isprintable()` | `"abc\n".isprintable()`   | `False` |
| `s.isspace()`     | `"   ".isspace()`         | `True`  |

---

## 🔹 7. Replace & Translation

| Method                       | Example                       | Result                                |
| ---------------------------- | ----------------------------- | ------------------------------------- |
| `s.replace(x, y)`            | `"hi hi".replace("hi","bye")` | `"bye bye"`                           |
| `s.translate(table)`         | Uses translation mapping      | Powerful multi-char replace           |
| `str.maketrans("abc","123")` | Mapping for translate         | e.g. `"abc".translate(tbl)` → `"123"` |

---

## 🔹 8. Encoding & Bytes

| Method       | Example                 | Result  |
| ------------ | ----------------------- | ------- |
| `s.encode()` | `"hi".encode("utf-8")`  | `b'hi'` |
| `b.decode()` | `b'hi'.decode("utf-8")` | `"hi"`  |

---

## 🔹 9. Miscellaneous

| Method      | Example                      | Result                    |
| ----------- | ---------------------------- | ------------------------- |
| `len(s)`    | `len("hello")`               | `5`                       |
| `min(s)`    | `min("hello")`               | `"e"` (smallest char)     |
| `max(s)`    | `max("hello")`               | `"o"` (largest char)      |
| `ord(c)`    | `ord("A")`                   | `65` (Unicode code point) |
| `chr(i)`    | `chr(65)`                    | `"A"`                     |
| `format()`  | `"{} {}".format("hi","bye")` | `"hi bye"`                |
| `f-strings` | `f"Hi {name}"`               | `"Hi John"`               |

---

# ✅ Takeaways

* **Transformations**: `upper()`, `lower()`, `title()`, `swapcase()`.
* **Search/Check**: `find()`, `count()`, `startswith()`, `endswith()`.
* **Splitting/Joining**: `split()`, `partition()`, `join()`.
* **Validation**: `isalnum()`, `isalpha()`, `isdigit()`, etc.
* **Formatting**: `center()`, `ljust()`, `rjust()`, `zfill()`.
* **Replace/Translate**: `replace()`, `translate()`.

---