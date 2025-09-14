# 109-Generators Homework Solutions

## **1. Fibonacci Sequence (Nth Value Only)**

**Problem:** Generate Fibonacci numbers lazily, return only the Nth number without storing the entire sequence.

```python
def fib_nth(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Get 10th Fibonacci number
fib_gen = fib_nth(10)
nth_value = None
for val in fib_gen:
    nth_value = val
print(nth_value)  # 34
```

**Concept:** Lazy evaluation avoids creating the full list.

---

## **2. Prime Number Generator (Infinite)**

**Problem:** Generate an **infinite stream of prime numbers**.

```python
def is_prime(num):
    if num < 2:
        return False
    for i in range(2, int(num**0.5)+1):
        if num % i == 0:
            return False
    return True

def prime_gen():
    n = 2
    while True:
        if is_prime(n):
            yield n
        n += 1

primes = prime_gen()
for _ in range(10):
    print(next(primes))
```

**Interview Tip:** Test handling infinite sequences and stopping conditions.

---

## **3. Flatten Nested Lists Generator**

**Problem:** Flatten arbitrarily nested lists without recursion stack overflow.

```python
def flatten(lst):
    for i in lst:
        if isinstance(i, list):
            yield from flatten(i)
        else:
            yield i

nested = [1, [2, [3, 4], 5], 6]
print(list(flatten(nested)))  # [1, 2, 3, 4, 5, 6]
```

**Concept:** Use `yield from` to **delegate to sub-generator**.

---

## **4. Sliding Window Generator**

**Problem:** Yield sliding windows of size `n` from a sequence.

```python
def sliding_window(seq, n):
    for i in range(len(seq) - n + 1):
        yield seq[i:i+n]

for window in sliding_window([1,2,3,4,5], 3):
    print(window)
```

**Output:**

```
[1, 2, 3]
[2, 3, 4]
[3, 4, 5]
```

**Use Case:** Time-series data, moving average.

---

## **5. Countdown Generator**

**Problem:** Generate numbers counting down from a start value to 0.

```python
def countdown(n):
    while n >= 0:
        yield n
        n -= 1

for i in countdown(5):
    print(i)
```

**Output:** `5 4 3 2 1 0`

---

## **6. Prime Factors Generator**

**Problem:** Generate prime factors lazily.

```python
def prime_factors(n):
    i = 2
    while i*i <= n:
        if n % i:
            i += 1
        else:
            n //= i
            yield i
    if n > 1:
        yield n

print(list(prime_factors(120)))  # [2, 2, 2, 3, 5]
```

---

## **7. Fibonacci Using `send()` (Advanced Generator Feature)**

**Problem:** Dynamically change Fibonacci step using generator `send()`.

```python
def fib_send():
    a, b = 0, 1
    while True:
        val = (yield a)
        if val is not None:
            a, b = val, b
        else:
            a, b = b, a+b

gen = fib_send()
print(next(gen))  # 0
print(next(gen))  # 1
print(gen.send(10))  # Change first value to 10, output 10
```

**Concept:** Shows **generator can receive external input** and resume state.

---

## **8. Chain Generator (like itertools.chain)**

**Problem:** Combine multiple iterables into a single generator.

```python
def chain(*iterables):
    for it in iterables:
        for item in it:
            yield item

for val in chain([1,2], 'abc', (10, 20)):
    print(val)
```

**Output:** `1 2 a b c 10 20`

---

## **9. File Line Reader Generator**

**Problem:** Read a large file lazily line by line.

```python
def read_file(file_path):
    with open(file_path, 'r') as f:
        for line in f:
            yield line.strip()

# Usage:
# for line in read_file("largefile.txt"):
#     print(line)
```

**Concept:** Memory-efficient for **huge files**.

---

## **10. Interview Edge Case Problems**

1. **Peek next value without consuming generator**

```python
import itertools
gen = (x for x in range(5))
peek = next(itertools.tee(gen)[0])
```

2. **Sum of first N Fibonacci numbers using generator**

```python
sum(fib_gen(10))
```

3. **Filter even numbers using generator expression**

```python
even_gen = (x for x in range(20) if x%2==0)
```

4. **Nested generator comprehension**

```python
gen = (y for x in range(3) for y in range(x))
print(list(gen))  # [0,0,1]
```

---

### **11. Key Takeaways for Interviews**

* Generators **pause execution** at `yield`, resuming state automatically.
* Can be **infinite or finite**.
* Used for **memory-efficient sequence generation**.
* **Advanced:** `send()`, `yield from`, generator comprehension, chaining.
* Practice **problem-solving with sequences, nested structures, streams**.

---