# 040-For Loops in Python
---

# 1. Basic Iteration

```python
for i in range(5):
    print(i)
```

* Iterates `0 → 4`.
* Fundamental, but you’ll rarely see *just this* in interviews.

---

# 2. Iterating with Index + Value

```python
nums = [10, 20, 30]
for idx, val in enumerate(nums):
    print(idx, val)
```

* Interviewers love `enumerate()` because it avoids the common `range(len(nums))` anti-pattern.

---

# 3. Tuple Unpacking in Loops

```python
pairs = [(1, 'a'), (2, 'b'), (3, 'c')]
for num, letter in pairs:
    print(num, letter)
```

* Python can **unpack tuples directly inside the loop**.
* Trick: If tuple sizes mismatch → `ValueError`.

---

# 4. Iterating Nested Structures

```python
matrix = [[1, 2], [3, 4], [5, 6]]
for row in matrix:
    for col in row:
        print(col)
```

* Useful in **2D array** or **grid-based problems**.

---

# 5. Dictionary Iteration

```python
d = {'a': 1, 'b': 2, 'c': 3}

for key in d:          # default iterates keys
    print(key)

for key, val in d.items():
    print(key, val)

for val in d.values():
    print(val)
```

* Trick: Interviewers ask **“what does a `for` loop iterate by default in dicts?”** → Keys.

---

# 6. Iterating Sets

```python
s = {3, 1, 4, 2}
for val in s:
    print(val)
```

* Trick: **No guaranteed order** in sets (important for interviews).

---

# 7. Iterating with Conditions (Filtering)

```python
nums = [1, 2, 3, 4, 5, 6]
for n in nums:
    if n % 2 == 0:
        print("Even:", n)
```

* Tests your ability to combine **loops + conditions**.

---

# 8. Loop with `else`

```python
for n in [2, 3, 5, 7]:
    if n == 4:
        break
else:
    print("No break encountered")
```

* Trick: The `else` after a `for` executes **only if the loop doesn’t break**.
* Very underused, but interviewers may throw it at you.

---

# 9. Modifying While Iterating (Trick)

```python
nums = [1, 2, 3, 4]
for n in nums:
    nums.append(n + 10)   # Dangerous
    if len(nums) > 7:
        break
print(nums)
```

* Trick: Mutating a list while iterating → unexpected behavior.
* FAANG loves to check if you know this pitfall.

---

# 10. Iterating Multiple Lists (zip)

```python
names = ["Alice", "Bob", "Charlie"]
scores = [85, 90, 95]

for name, score in zip(names, scores):
    print(name, score)
```

* `zip()` → iterates in parallel.
* Trick: Stops at the shortest list.

---

# 11. Nested Tuple Unpacking

```python
records = [("John", (85, 90)), ("Jane", (88, 92))]
for name, (math, cs) in records:
    print(f"{name} → Math:{math}, CS:{cs}")
```

* Useful in **complex datasets** (CSV/JSON style).

---

# 12. Iterating Generators

```python
gen = (x*x for x in range(5))
for val in gen:
    print(val)
```

* Trick: Once exhausted, a generator can’t be reused.

---

# 13. Breaking Infinite Loops Gracefully

```python
for i in iter(int, 1):   # keeps asking for int() until 1 returned
    print(i)
```

* `iter(func, sentinel)` trick → stops loop when sentinel is hit.
* Rare but clever use.

---

# 14. Reverse Iteration

```python
nums = [1, 2, 3, 4]
for n in reversed(nums):
    print(n)
```

* Clean alternative to `nums[::-1]`.

---

# 15. FAANG-Style Puzzle

### Flatten a nested list

```python
nested = [[1, 2], [3, [4, 5]], 6]

def flatten(lst):
    for item in lst:
        if isinstance(item, list):
            yield from flatten(item)  # recursion + loop
        else:
            yield item

print(list(flatten(nested)))  # [1, 2, 3, 4, 5, 6]
```

* Combines `for`, recursion, `yield from`.
* Interview gold.

---

# 16. Advanced Trick: Loop Variable Scope

```python
nums = [1, 2, 3]
squares = [lambda: n*n for n in nums]

print(squares[0]())  # 9, not 1
```

* Trick: Loop variables are **late-bound** in lambdas.
* Fix → `[lambda n=n: n*n for n in nums]`.

---

# Core Interview Takeaways

* Know **iteration methods**: `enumerate`, `zip`, `items`, `values`, `reversed`.
* Understand **loop + else** (rare).
* Be cautious when **modifying during iteration**.
* Master **tuple unpacking** for clean code.
* Handle **generators** and **infinite loops** smartly.

---