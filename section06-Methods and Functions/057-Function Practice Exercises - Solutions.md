# 057-Function Practice Exercises - Solutions

## 1. Fibonacci Sequence With Recursion

**Problem:** Write a function that returns the nth Fibonacci number.

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

print(fibonacci(6))  # 8
```

---

## 2. Find Missing Number in a Sequence

**Problem:** Given numbers 1–n, one number is missing. Find it.

```python
def find_missing(lst):
    n = len(lst) + 1
    expected_sum = n * (n + 1) // 2
    return expected_sum - sum(lst)

print(find_missing([1,2,4,5]))  # 3
```

---

## 3. Check Armstrong Number

**Problem:** A number is Armstrong if sum of its digits^len = itself. Example: 153 → 1³+5³+3³=153.

```python
def is_armstrong(n):
    digits = str(n)
    power = len(digits)
    return sum(int(d)**power for d in digits) == n

print(is_armstrong(153))  # True
print(is_armstrong(123))  # False
```

---

## 4. Rotate a List k Times

**Problem:** Rotate list elements to the right by k steps.

```python
def rotate_list(lst, k):
    k %= len(lst)
    return lst[-k:] + lst[:-k]

print(rotate_list([1,2,3,4,5], 2))  # [4,5,1,2,3]
```

---

## 5. Count Character Frequency in String

**Problem:** Return dict of character counts.

```python
def char_frequency(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    return freq

print(char_frequency("success"))  # {'s':3,'u':1,'c':2,'e':1}
```

---

## 6. Find All Pairs That Sum to Target

**Problem:** Given list and target, return all unique pairs that sum to target.

```python
def pair_sum(lst, target):
    seen = set()
    pairs = set()
    for num in lst:
        diff = target - num
        if diff in seen:
            pairs.add(tuple(sorted((num, diff))))
        seen.add(num)
    return list(pairs)

print(pair_sum([2,4,3,7,5,8], 10))  # [(3,7),(2,8)]
```

---

## 7. Flatten Nested List (Recursive)

**Problem:** Convert nested lists into one flat list.

```python
def flatten(lst):
    result = []
    for item in lst:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result

print(flatten([1,[2,[3,4],5],6]))  # [1,2,3,4,5,6]
```

---

## 8. Longest Word in Sentence

**Problem:** Find longest word in a string.

```python
def longest_word(sentence):
    words = sentence.split()
    return max(words, key=len)

print(longest_word("Python functions are powerful"))  # "functions"
```

---

## 9. Recursive Sum of Digits Until Single Digit

**Problem:** Keep summing digits until one digit remains. Example: 9875 → 9+8+7+5=29 → 2+9=11 → 1+1=2.

```python
def digital_root(n):
    if n < 10:
        return n
    return digital_root(sum(int(d) for d in str(n)))

print(digital_root(9875))  # 2
```

---

## 10. Validate Balanced Parentheses

**Problem:** Check if brackets are balanced: (), {}, \[].

```python
def is_balanced(s):
    stack = []
    mapping = {')':'(', '}':'{', ']':'['}
    for char in s:
        if char in mapping.values():
            stack.append(char)
        elif char in mapping:
            if not stack or stack[-1] != mapping[char]:
                return False
            stack.pop()
    return not stack

print(is_balanced("{[()]}"))   # True
print(is_balanced("{[(])}"))   # False
```

---

## 11. Find First Non-Repeating Character

**Problem:** Return first character that doesn’t repeat.

```python
def first_non_repeating(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    for ch in s:
        if freq[ch] == 1:
            return ch
    return None

print(first_non_repeating("aabbcdeff"))  # c
```

---

## 12. GCD Using Euclidean Algorithm

**Problem:** Greatest common divisor of two numbers.

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

print(gcd(48,18))  # 6
```

---

## 13. Find All Prime Numbers Up to n (Sieve of Eratosthenes)

```python
def sieve_primes(n):
    primes = [True]*(n+1)
    primes[0]=primes[1]=False
    for i in range(2,int(n**0.5)+1):
        if primes[i]:
            for j in range(i*i,n+1,i):
                primes[j]=False
    return [i for i, val in enumerate(primes) if val]

print(sieve_primes(30))  # [2,3,5,7,11,13,17,19,23,29]
```

---

## Summary (57th Concept)

Level 2 interview problems test:

* **Recursion** (Fibonacci, digital root, flatten).
* **Math + Logic** (Armstrong, GCD, missing number).
* **String and List Manipulation** (frequency, longest word, rotation).
* **Data Structures** (stacks for parentheses, sets for pairs).
* **Efficiency awareness** (sieve for primes, dictionary lookups).

---