# 108-Generators Homework Overview

## **1. Generator Comprehension**

* **Syntax:** Similar to list comprehension but uses parentheses `()` instead of `[]`.
* **Memory efficient:** Produces values lazily, one at a time.

```python
# List comprehension
squares_list = [x**2 for x in range(5)]
print(squares_list)  # [0, 1, 4, 9, 16]

# Generator comprehension
squares_gen = (x**2 for x in range(5))
print(squares_gen)  # <generator object <genexpr> at ...>

for val in squares_gen:
    print(val)
```

**Output:**

```
0
1
4
9
16
```

---

## **2. Common Generator Problems**

### **A. Fibonacci Sequence**

```python
def fib_gen(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

fib = fib_gen(10)
print(list(fib))  # Convert generator to list
```

---

### **B. Prime Number Generator**

```python
def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5)+1):
        if num % i == 0:
            return False
    return True

def prime_gen(n):
    num = 2
    while n > 0:
        if is_prime(num):
            yield num
            n -= 1
        num += 1

for prime in prime_gen(10):
    print(prime)
```

---

### **C. Infinite Generator Example**

```python
def infinite_counter(start=0):
    while True:
        yield start
        start += 1

counter = infinite_counter(5)
print(next(counter))  # 5
print(next(counter))  # 6
print(next(counter))  # 7
```

* Useful for **streaming data**, never stores all values in memory.

---

### **D. Generator for Reading Large Files**

```python
def read_file_line_by_line(file_path):
    with open(file_path, 'r') as f:
        for line in f:
            yield line.strip()

for line in read_file_line_by_line('bigfile.txt'):
    print(line)
```

* Reads **one line at a time**, memory efficient for huge files.

---

### **E. Generator for Squares with Condition**

```python
def square_gen(n):
    for i in range(n):
        if i % 2 == 0:
            yield i**2

for val in square_gen(10):
    print(val)
```

**Output:**

```
0
4
16
36
64
```

---

### **F. Using `next()` with Generators**

```python
gen = (x*2 for x in range(5))
print(next(gen))  # 0
print(next(gen))  # 2
print(next(gen))  # 4
# Continues until StopIteration
```

---

## **3. Advantages of Generators**

1. **Lazy evaluation** → calculates values on demand.
2. **Memory efficient** → never stores entire sequence.
3. **Can represent infinite sequences**.
4. **Composable with `for` loops, `next()`, and generator expressions**.
5. **Simplifies code** for sequences like Fibonacci, primes, squares, etc.

---

## **4. Generator Interview Problem Ideas**

1. Fibonacci numbers using generator.
2. Prime numbers up to `n` using generator.
3. Squares or cubes with conditions.
4. Filter even/odd numbers lazily.
5. Reading huge files line by line.
6. Infinite counting or streaming sequences.
7. Transforming one generator into another with **map/filter style**:

```python
gen = (x**2 for x in range(10) if x%2==0)
```

---