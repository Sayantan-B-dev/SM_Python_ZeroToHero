# 054-Overview of Quick Function Exercises #1-10

## 1. Factorial With Recursion and Iteration

Write a function that computes factorial both iteratively and recursively.

* Tests understanding of recursion vs looping.

```python
def factorial_iter(n):
    result = 1
    for i in range(1, n+1):
        result *= i
    return result

def factorial_rec(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial_rec(n-1)
```

---

## 2. Fibonacci Generator With Memoization

Classic but tricky if optimized.

```python
def fibonacci(n, memo={}):
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fibonacci(n-1, memo) + fibonacci(n-2, memo)
    return memo[n]
```

---

## 3. Palindrome Checker (Recursive)

Check if a string is palindrome using recursion.

```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    if len(s) <= 1:
        return True
    if s[0] != s[-1]:
        return False
    return is_palindrome(s[1:-1])
```

---

## 4. Nested Tuple Unpacking Function

Return multiple values with structured unpacking.

```python
def min_max_avg(nums):
    return (min(nums), max(nums)), sum(nums)/len(nums)

(low, high), avg = min_max_avg([3, 6, 9, 12])
```

---

## 5. Decorator for Logging

A function that modifies another function to log calls.

```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"Result: {result}")
        return result
    return wrapper

@logger
def add(a, b):
    return a + b
```

---

## 6. Flatten Nested Lists (Recursive)

Turn `[[1,2,[3]],4]` into `[1,2,3,4]`.

```python
def flatten(lst):
    result = []
    for item in lst:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result
```

---

## 7. Prime Number Checker With Efficient Logic

```python
def is_prime(n):
    if n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    i = 5
    while i*i <= n:
        if n % i == 0 or n % (i+2) == 0:
            return False
        i += 6
    return True
```

---

## 8. Sorting By Custom Function (Higher-Order Function)

Sort a list of strings by length and then alphabetically.

```python
words = ["apple", "bat", "banana", "cat", "antelope"]
sorted_words = sorted(words, key=lambda w: (len(w), w))
```

---

## 9. Collatz Conjecture (Tricky Loop + Recursion)

```python
def collatz(n):
    print(n, end=" ")
    if n == 1:
        return
    elif n % 2 == 0:
        return collatz(n//2)
    else:
        return collatz(3*n + 1)

collatz(6)  # 6 3 10 5 16 8 4 2 1
```

---

## 10. Function With Variable-Length Arguments

Sum only even numbers from any number of inputs.

```python
def sum_even(*args):
    return sum(x for x in args if x % 2 == 0)

print(sum_even(1,2,3,4,5,6))  # 12
```

---

## 11. Word Frequency Counter

Count occurrences of words in a sentence.

```python
def word_count(sentence):
    words = sentence.lower().split()
    freq = {}
    for w in words:
        freq[w] = freq.get(w, 0) + 1
    return freq
```

---

## 12. Ackermann Function (Very Tricky Recursion)

Mathematical recursion with deep call stacks.

```python
def ackermann(m, n):
    if m == 0:
        return n + 1
    if m > 0 and n == 0:
        return ackermann(m-1, 1)
    return ackermann(m-1, ackermann(m, n-1))
```

(Be careful: grows explosively.)

---

## 13. Function Returning Function (Closure)

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15
```

---

## 14. Greatest Common Divisor (Euclid’s Algorithm)

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a
```

---

## 15. Function That Validates Email With Regex

```python
import re

def validate_email(email):
    pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
    return re.match(pattern, email) is not None
```

---

## 16. Lambda With `map`/`filter`/`reduce`

```python
from functools import reduce

nums = [1,2,3,4,5,6]

squares = list(map(lambda x: x**2, nums))
evens = list(filter(lambda x: x%2==0, nums))
product = reduce(lambda a,b: a*b, nums)
```

---

## 17. Function With Multiple Return Paths

```python
def analyze(n):
    if n < 0:
        return "Negative"
    elif n == 0:
        return "Zero"
    elif n % 2 == 0:
        return "Positive Even"
    else:
        return "Positive Odd"
```

---

## 18. Recursive Binary Search

```python
def binary_search(lst, target, left=0, right=None):
    if right is None:
        right = len(lst)-1
    if left > right:
        return -1
    mid = (left+right)//2
    if lst[mid] == target:
        return mid
    elif lst[mid] > target:
        return binary_search(lst, target, left, mid-1)
    else:
        return binary_search(lst, target, mid+1, right)
```

---

## 19. Anagram Checker

```python
def is_anagram(s1, s2):
    return sorted(s1.replace(" ","").lower()) == sorted(s2.replace(" ","").lower())
```

---

## 20. Sudoku Row Validator

More complex: check if a row in Sudoku is valid.

```python
def valid_row(row):
    nums = [n for n in row if n != 0]
    return len(nums) == len(set(nums))
```

---

## Summary (54th Concept)

* Complex function problems test **recursion, argument handling, closures, decorators, loops, conditionals, and algorithm design**.
* Examples covered: factorial, Fibonacci, palindrome, flatten, decorators, prime, Collatz, GCD, closures, regex validation, binary search, Sudoku check, etc.
* These problems help build strong fundamentals in writing **clean, efficient, and reusable Python functions**.

---