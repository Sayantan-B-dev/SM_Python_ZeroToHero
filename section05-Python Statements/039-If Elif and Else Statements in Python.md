# 039-If Elif and Else Statements in Python

## 1. Nested `if` vs `elif`

```python
x = 10
y = 20

if x > 5:
    if y > 15:
        print("Case 1")
elif y > 15:   # Notice: this will *never* run if x > 5
    print("Case 2")
else:
    print("Case 3")
```

**Trick:**
Many confuse `elif` as just another `if`. But `elif` only runs if all previous `if`s fail.
Output → `"Case 1"` (never `"Case 2"`, even though `y > 15`).

---

## 2. Boolean short-circuiting inside `if`

```python
nums = []
if nums and nums[0] == 10:
    print("First element is 10")
else:
    print("Safe check, no IndexError")
```

**Trick:**
`nums and nums[0] == 10` prevents Python from evaluating `nums[0]` when the list is empty.
This tests if you understand **short-circuit evaluation**.

---

## 3. Comparison chaining with `if`

```python
x = 5
if 0 < x < 10:
    print("x is between 0 and 10")
```

Equivalent to:

```python
if 0 < x and x < 10:
    ...
```

**Trick:** Many don’t know Python allows **chained comparisons**, which is elegant and clean.

---

## 4. Subtle difference: `is` vs `==`

```python
a = 256
b = 256
if a is b:
    print("Case 1")

x = 1000
y = 1000
if x is y:
    print("Case 2")
```

* Output → `"Case 1"` only.
* Why? Small integers are **interned** in Python, so `is` works there, but not for large ones.
  **Trick:** Interviewers test if you confuse `is` with `==`.

---

## 5. Multiple conditions with priority

```python
score = 87

if score > 90:
    grade = "A"
elif score > 80:
    grade = "B"
elif score > 70:
    grade = "C"
else:
    grade = "D"

print(grade)
```

**Trick:** Order matters. Even though `score > 70` is true, `"B"` comes first.
Changing order could break logic.

---

## 6. `if` with mutable objects

```python
d = {}
if d:
    print("Not Empty")
else:
    print("Empty Dict")
```

* Empty containers evaluate to `False`.
  **Trick:** Interviewers may ask:
  “What evaluates to False in Python?”
  Answer → `0, 0.0, '', [], {}, set(), None, False`.

---

## 7. Using `if` with assignment expressions (`:=`)

```python
if (n := len([1, 2, 3, 4])) > 3:
    print(f"List has {n} elements")
```

**Trick:** Tests knowledge of the **walrus operator** (assignment inside condition). Introduced in Python 3.8.

---

## 8. Unintended truthiness

```python
val = "False"
if val:
    print("This prints!")
```

**Trick:**
Non-empty strings are always `True`, even if the content looks like `"False"`.

---

## 9. Subtle bug with `if not`

```python
def check(x=None):
    if not x:
        print("No input given")
    else:
        print("Got:", x)

check([])   # ?
```

Output → `"No input given"` because empty list is `False`.
**Trick:** Interviews check if you understand **truthiness** vs **actual None checking**.
Better → `if x is None:`.

---

## 10. Nested structures in FAANG-style puzzle

```python
nums = [10, 20, 30, 40]

if nums:
    if nums[0] == 10:
        if nums[-1] == 40:
            print("Starts with 10 and ends with 40")
```

**Trick:** Efficient nested checks mimic **real-world filtering logic**.

---

### Core Interview Takeaways

* Understand **truthy/falsey values**.
* Know **short-circuiting** and avoid unnecessary checks.
* Avoid `is` for value comparison.
* Order in `elif` chains matters.
* Use `:=` for concise logic.
* Be cautious of mutable defaults and "falsy but not None".

---