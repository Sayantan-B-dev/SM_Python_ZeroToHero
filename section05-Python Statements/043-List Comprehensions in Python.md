# 043-List Comprehensions in Python


List comprehensions are a **concise way to create lists** using a single line of code. They replace loops like this:

```python
# Traditional
squares = []
for i in range(5):
    squares.append(i*i)

# List comprehension
squares = [i*i for i in range(5)]
```

---

## 1. **Basic Example**

```python
nums = [1, 2, 3, 4, 5]
squares = [n*n for n in nums]
print(squares)  # [1, 4, 9, 16, 25]
```

---

## 2. **String Operations**

```python
funny_words = ["lol", "rofl", "lmao"]
reversed_words = [word[::-1] for word in funny_words]
print(reversed_words)  # ['lol', 'flor', 'oaml']
```

---

## 3. **With `if` Condition**

Filters items.

```python
nums = [10, 15, 20, 25, 30]
even = [n for n in nums if n % 2 == 0]
print(even)  # [10, 20, 30]
```

---

## 4. **With `if…else` (Inline Ternary)**

```python
nums = [1, 2, 3, 4, 5]
labels = ["even" if n % 2 == 0 else "odd" for n in nums]
print(labels)  # ['odd', 'even', 'odd', 'even', 'odd']
```

---

## 5. **Nested Loops**

Flatten a 2D list:

```python
matrix = [[1, 2, 3], [4, 5], [6]]
flattened = [num for row in matrix for num in row]
print(flattened)  # [1, 2, 3, 4, 5, 6]
```

Cartesian product:

```python
colors = ["red", "blue"]
objects = ["ball", "car"]
pairs = [(c, o) for c in colors for o in objects]
print(pairs)  
# [('red', 'ball'), ('red', 'car'), ('blue', 'ball'), ('blue', 'car')]
```

---

## 6. **Set & Dict Comprehension (Extra Useful)**

```python
# Set comprehension
unique = {ch for ch in "banana"}
print(unique)  # {'b', 'a', 'n'}

# Dict comprehension
nums = [1, 2, 3]
square_dict = {n: n*n for n in nums}
print(square_dict)  # {1: 1, 2: 4, 3: 9}
```

---

## 7. **Tricky Interview Examples**

### a) Remove duplicates but preserve order

```python
nums = [1, 2, 2, 3, 4, 4]
unique = []
[unique.append(x) for x in nums if x not in unique]
print(unique)  # [1, 2, 3, 4]
```

### b) Flatten + filter in one line

```python
matrix = [[1, 2], [3, 4], [5, 6]]
flattened_even = [x for row in matrix for x in row if x % 2 == 0]
print(flattened_even)  # [2, 4, 6]
```

### c) Nested condition

```python
nums = range(10)
labels = [
    "fizzbuzz" if n % 15 == 0 else
    "fizz" if n % 3 == 0 else
    "buzz" if n % 5 == 0 else n
    for n in nums
]
print(labels)  
# [0, 1, 2, 'fizz', 4, 'buzz', 'fizz', 7, 8, 'fizz', 'buzz', 11, 'fizz', 13, 14]
```

---

✅ So with list comprehensions, you can handle:

* Basic loops
* Filtering with `if`
* Conditional replacement with `if...else`
* Nested loops (flattening, Cartesian products)
* Even dicts/sets

---