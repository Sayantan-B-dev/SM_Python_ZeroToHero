# 061-Lambda Expressions, Map, and Filter Functions

## 1. `map(function, iterable, ...)`

* Applies a **function** to every element of an iterable (or multiple iterables).
* Returns a **map object (iterator)**, which can be converted to `list`, `tuple`, `set`, etc.

### Basic Example

```python
nums = [1, 2, 3, 4]
squares = map(lambda x: x**2, nums)
print(list(squares))  # [1, 4, 9, 16]
```

### With Multiple Iterables

```python
a = [1, 2, 3]
b = [4, 5, 6]
sums = map(lambda x, y: x + y, a, b)
print(list(sums))  # [5, 7, 9]
```

---

## 2. `filter(function, iterable)`

* Applies a **boolean-returning function** to elements of an iterable.
* Keeps only the elements where the function returns `True`.

### Basic Example

```python
nums = [1, 2, 3, 4, 5, 6]
evens = filter(lambda x: x % 2 == 0, nums)
print(list(evens))  # [2, 4, 6]
```

---

## 3. Using `map` and `filter` with Other Data Structures

### With Tuples

```python
tup = (1, 2, 3, 4, 5)
double = map(lambda x: x*2, tup)
print(tuple(double))  # (2, 4, 6, 8, 10)
```

### With Sets

```python
s = {10, 15, 20, 25}
filtered = filter(lambda x: x > 15, s)
print(set(filtered))  # {20, 25}
```

### With Dictionaries

```python
d = {"a": 1, "b": 2, "c": 3}
keys = map(lambda kv: kv[0], d.items())
values = filter(lambda kv: kv[1] > 1, d.items())
print(list(keys))     # ['a', 'b', 'c']
print(dict(values))   # {'b': 2, 'c': 3}
```

---

## 4. What Can You Do with Map/Filter Results?

Since `map` and `filter` return iterators:

* Convert to `list`, `tuple`, `set`, `dict`.
* Chain with other higher-order functions.
* Pass into `sum`, `max`, `min`, `sorted`, `any`, `all`.

### Example: Chaining

```python
nums = [1, 2, 3, 4, 5, 6]
result = sum(map(lambda x: x**2, filter(lambda y: y % 2 == 0, nums)))
print(result)  # 56 (squares of 2,4,6 → 4+16+36)
```

---

## 5. Lambda Functions

* Anonymous, inline functions using `lambda args: expression`.
* Used when defining a full function with `def` would be overkill.

### Example

```python
add = lambda x, y: x + y
print(add(3, 7))  # 10
```

---

## 6. Lambda with Map and Filter

### Example: Uppercasing Strings

```python
names = ["alice", "bob", "charlie"]
upper = list(map(lambda x: x.upper(), names))
print(upper)  # ['ALICE', 'BOB', 'CHARLIE']
```

### Example: Filtering Palindromes

```python
words = ["level", "python", "madam", "java"]
palindromes = list(filter(lambda w: w == w[::-1], words))
print(palindromes)  # ['level', 'madam']
```

---

## 7. Advanced Tricks

### a) Mapping with Conditional Logic

```python
nums = [1, 2, 3, 4, 5]
labels = list(map(lambda x: "even" if x % 2 == 0 else "odd", nums))
print(labels)  # ['odd', 'even', 'odd', 'even', 'odd']
```

---

### b) Filtering with Multiple Conditions

```python
nums = range(20)
filtered = list(filter(lambda x: x % 2 == 0 and x % 3 == 0, nums))
print(filtered)  # [0, 6, 12, 18]
```

---

### c) Nested Map + Filter

```python
data = ["123", "abc", "456", "def"]
digits = list(map(int, filter(lambda x: x.isdigit(), data)))
print(digits)  # [123, 456]
```

---

### d) Map + Dict Comprehension

```python
names = ["Alice", "Bob", "Charlie"]
lengths = dict(map(lambda n: (n, len(n)), names))
print(lengths)  # {'Alice': 5, 'Bob': 3, 'Charlie': 7}
```

---

### e) Chaining Map → Filter → Map

```python
nums = [5, 10, 15, 20, 25, 30]
pipeline = list(
    map(lambda x: x*2,
        filter(lambda y: y > 15,
               map(lambda z: z-5, nums)))
)
print(pipeline)  # [20, 30, 40, 50]
```

---

## 8. Interview-Level Examples

### Example 1: Find All Prime Numbers Using Filter

```python
def is_prime(n):
    return n > 1 and all(n % i for i in range(2, int(n**0.5)+1))

nums = range(2, 50)
primes = list(filter(is_prime, nums))
print(primes)
```

---

### Example 2: Normalize Data Using Map

```python
data = [100, 200, 300, 400]
normalized = list(map(lambda x: x / max(data), data))
print(normalized)  # [0.25, 0.5, 0.75, 1.0]
```

---

### Example 3: Complex Processing Pipeline

```python
transactions = [120, -50, 300, -200, 0, 450]

result = list(
    map(lambda x: f"Credit: {x}" if x > 0 else f"Debit: {-x}",
        filter(lambda t: t != 0, transactions))
)

print(result)
# ['Credit: 120', 'Debit: 50', 'Credit: 300', 'Debit: 200', 'Credit: 450']
```

---

### Example 4: Count Word Frequencies with Map

```python
from collections import Counter

text = "map filter lambda map filter python python python"
words = text.split()
freq = Counter(map(lambda w: w.lower(), words))
print(freq)
# Counter({'python': 3, 'map': 2, 'filter': 2, 'lambda': 1})
```

---

## 9. Best Practices

1. Use `map` and `filter` when transformation/filtering is **simple**; otherwise prefer list comprehensions for readability.

   ```python
   [x**2 for x in nums if x%2==0]  # Often clearer
   ```
2. `lambda` is powerful but overuse can hurt readability; prefer `def` for complex logic.
3. Convert results (`list`, `set`, `dict`) immediately if you need re-iteration, since iterators get exhausted.
4. Combine with built-ins like `sum`, `any`, `all`, `sorted` for efficiency.

---

# Summary (61st Concept)

* **`map`**: transforms each element.
* **`filter`**: selects based on condition.
* Both return **iterators**, can be converted or chained.
* **`lambda`**: anonymous functions, often used inline.
* Works with **lists, sets, tuples, dicts**.
* Can be combined in **pipelines** for advanced transformations.
* Interview problems often test: primes, normalization, pipelines, text processing, dict transformations.

---