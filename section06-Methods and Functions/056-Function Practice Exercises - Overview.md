# 056-Function Practice Exercises - Overview

## 1. Reverse a String

**Problem:** Write a function that reverses a string.

```python
def reverse_string(s):
    return s[::-1]

print(reverse_string("hello"))  # olleh
```

---

## 2. Find Maximum of Three Numbers

**Problem:** Without using `max()`, write a function that returns the largest of three numbers.

```python
def max_of_three(a, b, c):
    if a >= b and a >= c:
        return a
    elif b >= a and b >= c:
        return b
    else:
        return c

print(max_of_three(10, 25, 7))  # 25
```

---

## 3. Check Palindrome

**Problem:** Return `True` if a given word is palindrome.

```python
def is_palindrome(word):
    return word == word[::-1]

print(is_palindrome("madam"))  # True
print(is_palindrome("python")) # False
```

---

## 4. Count Vowels in a String

**Problem:** Return number of vowels in a string.

```python
def count_vowels(s):
    vowels = "aeiouAEIOU"
    return sum(1 for char in s if char in vowels)

print(count_vowels("Interview"))  # 4
```

---

## 5. Sum of Digits of a Number

**Problem:** Write a function that returns the sum of digits of an integer.

```python
def sum_digits(n):
    return sum(int(d) for d in str(abs(n)))

print(sum_digits(1234))  # 10
```

---

## 6. FizzBuzz (Classic)

**Problem:** Write a function that prints numbers 1 to 20, but:

* For multiples of 3 print "Fizz"
* For multiples of 5 print "Buzz"
* For multiples of both print "FizzBuzz"

```python
def fizzbuzz(n):
    for i in range(1, n+1):
        if i % 3 == 0 and i % 5 == 0:
            print("FizzBuzz")
        elif i % 3 == 0:
            print("Fizz")
        elif i % 5 == 0:
            print("Buzz")
        else:
            print(i)

fizzbuzz(20)
```

---

## 7. Check Prime

**Problem:** Return `True` if a number is prime.

```python
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n**0.5)+1):
        if n % i == 0:
            return False
    return True

print(is_prime(29))  # True
```

---

## 8. Factorial of a Number

**Problem:** Write a function to compute factorial using loop.

```python
def factorial(n):
    result = 1
    for i in range(1, n+1):
        result *= i
    return result

print(factorial(5))  # 120
```

---

## 9. Find Unique Elements in a List

**Problem:** Return list of unique elements (remove duplicates).

```python
def unique_elements(lst):
    return list(set(lst))

print(unique_elements([1,2,2,3,4,4,5]))  # [1,2,3,4,5] (order may vary)
```

---

## 10. Second Largest Number in List

**Problem:** Find second largest number without using `sorted()`.

```python
def second_largest(lst):
    largest = second = float('-inf')
    for num in lst:
        if num > largest:
            second = largest
            largest = num
        elif largest > num > second:
            second = num
    return second

print(second_largest([10, 20, 4, 45, 99]))  # 45
```

---

# Summary (56th Concept)

These **Level 1 interview problems** are designed to check:

* Understanding of Python functions (`def`, arguments, returns).
* Ability to apply **loops** and **conditionals** inside functions.
* Handling of **strings, numbers, and lists** in basic algorithmic problems.
* Comfort with **simple logic** without relying only on built-in functions.

---