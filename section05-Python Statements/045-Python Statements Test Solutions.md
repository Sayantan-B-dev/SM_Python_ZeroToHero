# 045-Python Statements Test Solutions


## 1. `if` / `elif` / `else` Edge Cases

### Truthy vs Falsy

```python
# Tricky: non-boolean values in conditions
if []:
    print("Empty list is True")
else:
    print("Empty list is False")   # ✅ Correct: [] is falsy

if " ":
    print("A space string is True")  # ✅ Careful: " " != "" (not empty)
```

---

### Conditional Assignment

```python
x = 10
y = 20
max_val = x if x > y else y
print(max_val)  # 20
```

---

### Chained Conditions

```python
n = 15
if n % 3 == 0 and n % 5 == 0:
    print("FizzBuzz")   # ✅ runs first
elif n % 3 == 0:
    print("Fizz")
elif n % 5 == 0:
    print("Buzz")
```

---

## 2. `for` Loops with Trickiness

### Mutating While Iterating

```python
nums = [1, 2, 3, 4]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)   # ⚠️ modifies list while iterating
print(nums)  # Output? [1, 3]  (not [1,3,4]) → tricky!
```

---

### Tuple Unpacking

```python
pairs = [(1, 'a'), (2, 'b'), (3, 'c')]
for num, letter in pairs:
    print(num, letter)  # Unpacks automatically
```

---

### Loop `else` Clause

```python
for i in range(5):
    if i == 3:
        break
else:
    print("Completed without break")
# Nothing prints, because break stops else from running
```

---

## 3. `while` Loops

### Simulating Do-While

```python
n = 0
while True:
    print(n)
    n += 1
    if n >= 3:
        break
```

---

### Continue/Break Combo

```python
i = 0
while i < 6:
    i += 1
    if i % 2 == 0:
        continue   # skips evens
    if i == 5:
        break
    print(i)  # prints only odd numbers < 5
```

---

## 4. `try/except/finally` Statement

```python
try:
    val = int("abc")   # Raises ValueError
except ValueError as e:
    print("Caught:", e)
finally:
    print("Always runs")
```

---

## 5. `with` Statement (Context Manager)

```python
with open("temp.txt", "w") as f:
    f.write("safe write")
# No need for f.close()
```

---

## 6. `match-case` (Python 3.10+)

```python
status = 404
match status:
    case 200:
        print("OK")
    case 404 | 403:
        print("Not Found or Forbidden")  # Multiple options
    case _:
        print("Other")
```

---

## 7. Combined Tricky Example (Interview-ish)

```python
def classify_number(n):
    if not n:
        return "Zero"
    elif n < 0:
        return "Negative"
    elif n % 2 == 0:
        return "Even"
    return "Odd"

nums = [0, -3, 4, 7]
print([classify_number(n) for n in nums])
# ['Zero', 'Negative', 'Even', 'Odd']
```

---