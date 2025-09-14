# 110-Introduction to Advanced Python Modules

## **1. `collections` Module**

* Provides **specialized container datatypes**.
* Useful for **efficient and readable data handling**.

### Common Classes:

1. **Counter** – counts hashable objects

```python
from collections import Counter

data = ['a', 'b', 'a', 'c', 'b', 'a']
count = Counter(data)
print(count)  # Counter({'a': 3, 'b': 2, 'c': 1})
```

2. **defaultdict** – dictionary with default value for missing keys

```python
from collections import defaultdict

d = defaultdict(int)
d['a'] += 1
print(d['b'])  # 0, automatically created
```

3. **namedtuple** – tuple with named fields

```python
from collections import namedtuple

Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)  # 10 20
```

4. **deque** – double-ended queue for fast append/pop from both ends

```python
from collections import deque

dq = deque([1,2,3])
dq.appendleft(0)
dq.pop()
print(dq)  # deque([0, 1, 2])
```

---

## **2. `os` Module**

* Interacts with **operating system** (file system, directories, environment).

```python
import os

print(os.getcwd())          # Current working directory
os.mkdir('test_dir')        # Create directory
os.listdir('.')             # List files in current directory
os.rename('old.txt','new.txt')  # Rename file
os.path.exists('file.txt')      # Check if file exists
```

---

## **3. `datetime` Module**

* Handles **dates and times** in Python.

```python
import datetime

# Current date & time
now = datetime.datetime.now()
print(now)

# Specific date
d = datetime.date(2025, 9, 14)
print(d)

# Time difference
today = datetime.date.today()
future = datetime.date(2025, 12, 25)
delta = future - today
print(delta.days)
```

---

## **4. `math` Module**

* Provides **mathematical functions** and constants.

```python
import math

print(math.sqrt(16))    # 4.0
print(math.ceil(4.3))   # 5
print(math.floor(4.7))  # 4
print(math.factorial(5)) # 120
print(math.pi)          # 3.14159...
print(math.sin(math.pi/2)) # 1.0
```

---

## **5. `random` Module**

* Generates **random numbers and selections**.

```python
import random

print(random.randint(1,10))       # Random integer 1-10
print(random.random())            # Random float 0-1
print(random.choice([1,2,3,4]))  # Random element from list
print(random.sample(range(10), 3)) # Random 3 elements without repetition
random.shuffle([1,2,3,4])        # Shuffle list in place
```

---

## **6. Python Debugger (`pdb`)**

* **Debug Python code** step by step.

```python
import pdb

def add(a,b):
    pdb.set_trace()  # Start debugger
    return a+b

print(add(5,6))
```

* Commands in pdb:

  * `n` → next line
  * `c` → continue
  * `s` → step into function
  * `l` → list code
  * `p var` → print variable

---

## **7. `timeit` Module**

* Measures **execution time of small code snippets**.

```python
import timeit

code = "sum([i for i in range(1000)])"
t = timeit.timeit(code, number=1000)
print(t)  # Total time for 1000 executions
```

---

## **8. `re` Module (Regular Expressions)**

* Used for **pattern matching and text processing**.

```python
import re

text = "My phone number is 123-456-7890"
pattern = r'\d{3}-\d{3}-\d{4}'

# Find all matches
print(re.findall(pattern, text))  # ['123-456-7890']

# Match at start
print(re.match(r'My', text))  # <re.Match object...>

# Search anywhere
print(re.search(r'phone', text))  # <re.Match object...>

# Replace
print(re.sub(r'\d', '*', text))  # My phone number is ***-***-****
```

---

## **9. `zip` and `unzip`**

* **Combine multiple iterables** using `zip`.
* **Unzip** using `*`.

```python
a = [1,2,3]
b = ['x','y','z']

# Zip
z = list(zip(a,b))
print(z)  # [(1,'x'), (2,'y'), (3,'z')]

# Unzip
x, y = zip(*z)
print(x, y)  # (1,2,3) ('x','y','z')
```

---

### **Summary Table**

| Module      | Key Use Case                                     |
| ----------- | ------------------------------------------------ |
| collections | Counters, deques, namedtuples, defaultdict       |
| os          | File system operations, directories, environment |
| datetime    | Date & time operations, differences              |
| math        | Mathematical operations, constants               |
| random      | Random numbers, shuffle, choice                  |
| pdb         | Debugging Python code interactively              |
| timeit      | Measure code execution time                      |
| re          | Pattern matching, search, replace                |
| zip/unzip   | Combine and separate iterables                   |

---