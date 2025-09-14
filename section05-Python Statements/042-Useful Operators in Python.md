# 042-Useful Operators in Python


## 1. **Generators**

A **generator** is like a function but instead of `return`, it uses `yield` to produce values one at a time (lazy evaluation).

```python
def squares(n):
    for i in range(n):
        yield i * i

gen = squares(5)
print(next(gen))  # 0
print(next(gen))  # 1
print(list(gen))  # [4, 9, 16]
```

* Efficient for large datasets (doesn’t store all values in memory).
* Useful in streaming/real-time processing.

**Tricky Q:**

```python
def tricky():
    yield 1
    yield 2
    return 3

print(list(tricky()))  
# [1, 2]  -> `return` stops the generator but doesn’t add value
```

---

## 2. **Enumerate**

Adds an **index counter** to iteration.

```python
items = ['a', 'b', 'c']
for idx, val in enumerate(items, start=1):
    print(idx, val)
# 1 a
# 2 b
# 3 c
```

**Tricky Q:**

```python
names = ["A", "B", "C"]
print(dict(enumerate(names)))  
# {0: 'A', 1: 'B', 2: 'C'}
```

---

## 3. **Index Counting**

Manual vs. `enumerate`.

```python
lst = [10, 20, 30]
for i in range(len(lst)):
    print(i, lst[i])
```

But **enumerate** is cleaner.

---

## 4. **Zip Function**

Combine iterables element-wise.

```python
a = [1, 2, 3]
b = ['x', 'y', 'z']
for pair in zip(a, b):
    print(pair)  
# (1, 'x') (2, 'y') (3, 'z')
```

**Unzipping:**

```python
nums, chars = zip(*zip(a, b))
print(nums, chars)  # (1, 2, 3) ('x', 'y', 'z')
```

**Tricky Q:**

```python
a = [1, 2, 3]
b = ['x', 'y']
print(list(zip(a, b)))  # [(1, 'x'), (2, 'y')] -> stops at shortest list
```

---

## 5. **`in` Keyword**

Membership test.

```python
print("a" in "apple")   # True
print(3 in [1, 2, 3])   # True
print("key" in {"key": 1})  # True (checks keys only!)
```

---

## 6. **min() and max()**

Find min/max in iterables.

```python
nums = [3, 7, 2, 9]
print(min(nums))        # 2
print(max(nums))        # 9
```

With `key` function:

```python
words = ["apple", "banana", "kiwi"]
print(min(words, key=len))  # "kiwi"
print(max(words, key=len))  # "banana"
```

---

## 7. **shuffle()**

From `random` module, modifies list in place.

```python
import random
lst = [1, 2, 3, 4, 5]
random.shuffle(lst)
print(lst)  # Random order
```

---

## 8. **randint()**

Generate random integer.

```python
from random import randint
print(randint(1, 10))  # between 1 and 10 inclusive
```

---

## 9. **input()**

Always returns a **string**.

```python
name = input("Enter your name: ")
print(type(name))  # str
```

---

## 10. **Type Conversion with Input**

```python
age = int(input("Enter your age: "))
print(age + 1)  # works since age is int

float_num = float(input("Enter a decimal: "))
print(float_num * 2)
```

**Tricky Q:**

```python
val = input("Enter: ")   # suppose user enters 10
print(val * 3)   # "101010" (string repetition)
print(int(val) * 3)  # 30 (integer math)
```

---