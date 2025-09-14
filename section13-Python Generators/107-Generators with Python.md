# 107-Generators with Python

## **1. What is a Generator?**

* A **generator** is a **special type of function** that **yields values one at a time**, allowing you to **pause and resume execution**.
* Uses the **`yield`** statement instead of `return`.
* **Key behavior**:

  1. Computes one value at a time.
  2. Suspends execution at `yield`.
  3. Resumes where it left off when the next value is requested.
  4. Memory efficient: does **not store the entire sequence** in memory.

---

## **2. Basic Generator Example**

```python
def simple_gen():
    yield 1
    yield 2
    yield 3

gen_obj = simple_gen()

print(next(gen_obj))  # 1
print(next(gen_obj))  # 2
print(next(gen_obj))  # 3
# print(next(gen_obj))  # Raises StopIteration
```

**Explanation:**

* `simple_gen()` returns a **generator object**.
* Each `next()` resumes execution **from the last yield**.
* When all values are exhausted, `StopIteration` is raised.

---

## **3. Iterables vs Generators**

| Concept   | Description                                                      |
| --------- | ---------------------------------------------------------------- |
| Iterable  | Object you can loop over (`list`, `tuple`, `dict`)               |
| Iterator  | Object with `__next__()` method (can iterate over iterable)      |
| Generator | Iterator created using a function with `yield` (lazy evaluation) |

```python
lst = [1,2,3]
it = iter(lst)  # convert list to iterator

print(next(it))  # 1
print(next(it))  # 2
```

* Generators are **iterators**, but **iterators aren’t always generators**.

---

## **4. Custom Generator Example**

```python
def square_gen(n):
    for i in range(n):
        yield i**2

sq = square_gen(5)
for val in sq:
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

* Generates squares **one by one**, no need to store all in memory.

---

## **5. Memory Efficiency**

* Large sequences can be generated **without creating a full list in memory**.
* Example: generate **1 million numbers**:

```python
def big_gen(n):
    for i in range(n):
        yield i

gen = big_gen(1000000)
```

* Only **one number exists in memory** at a time.
* Using `list(range(1000000))` would consume much more memory.

---

## **6. Fibonacci Generator Example**

```python
def fib_gen(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

fib = fib_gen(10)
for val in fib:
    print(val)
```

**Output:**

```
0
1
1
2
3
5
8
13
21
34
```

---

## **7. Using `next()` and Generator Objects**

```python
fib = fib_gen(5)
print(next(fib))  # 0
print(next(fib))  # 1
print(next(fib))  # 1
print(next(fib))  # 2
print(next(fib))  # 3
# print(next(fib))  # StopIteration
```

* Each `next()` resumes **from the last yield**.

---

## **8. Iterating Generators with `for` Loop**

```python
fib = fib_gen(7)
for val in fib:
    print(val)
```

* Automatically handles `StopIteration`.
* Safer than repeatedly calling `next()`.

---

## **9. Converting Iterable to Iterator**

```python
lst = [10, 20, 30]
it = iter(lst)  # iterator object
print(next(it))  # 10
```

* **Generators are automatically iterators**, so you don’t need `iter()`.

---

## **10. Summary of Key Points**

1. **Generators** use `yield` to produce **one value at a time**.
2. **Execution is paused/resumed**, maintaining local state.
3. **Memory efficient** → useful for large sequences.
4. Can **raise StopIteration** when exhausted.
5. Can be **used with `next()` or `for` loop**.
6. **Custom generators** allow generating sequences like Fibonacci, squares, etc.
7. **Iterables vs Iterators vs Generators**:

   * Iterable → can be looped over
   * Iterator → object with `__next__()`
   * Generator → lazy iterator from a function with `yield`

---