# 041-While Loops in Python

---

# 1. Basic While Loop

```python
i = 0
while i < 5:
    print(i)
    i += 1
```

* Classic form: must manually update the loop variable.

---

# 2. Infinite While with Break

```python
while True:
    x = input("Enter 'q' to quit: ")
    if x == 'q':
        break
```

* Interviewers may ask how to **exit cleanly** from infinite loops.

---

# 3. Continue in While

```python
i = 0
while i < 5:
    i += 1
    if i % 2 == 0:
        continue
    print(i)
```

* Skips even numbers, prints only odds.

---

# 4. Pass (Placeholder)

```python
i = 0
while i < 3:
    pass  # Does nothing (common in interview stubs)
```

* Used when code is "to be filled in later".

---

# 5. While with Else

```python
i = 0
while i < 3:
    print(i)
    i += 1
else:
    print("Loop finished without break")
```

* `else` runs only if loop **wasn’t broken**.

---

# 6. Nested While Loops

```python
i = 1
while i <= 3:
    j = 1
    while j <= 2:
        print(i, j)
        j += 1
    i += 1
```

* Used in **matrix/grid traversal** problems.

---

# 7. Avoiding Infinite Loop Traps

```python
nums = [1, 2, 3]
i = 0
while i < len(nums):
    nums.append(nums[i] + 10)  # Expands forever
    i += 1
```

* Common **pitfall**: list length grows, condition never false.

---

# 8. Iterating Through Lists with While

```python
nums = [10, 20, 30]
i = 0
while i < len(nums):
    print(nums[i])
    i += 1
```

* Less pythonic than `for`, but important for **index-based iteration**.

---

# 9. Iterating Through Strings

```python
s = "python"
i = 0
while i < len(s):
    print(s[i])
    i += 1
```

---

# 10. Iterating Through Dictionaries

```python
d = {"a": 1, "b": 2}
keys = list(d.keys())
i = 0
while i < len(keys):
    key = keys[i]
    print(key, d[key])
    i += 1
```

* Trick: Must explicitly grab `keys()` or `items()`.

---

# 11. While + Break for Searching

```python
nums = [10, 20, 30, 40, 50]
i = 0
while i < len(nums):
    if nums[i] == 30:
        print("Found at index", i)
        break
    i += 1
```

* Classic interview test: **linear search with while loop**.

---

# 12. While with Fibonacci

```python
a, b = 0, 1
while b < 50:
    print(b, end=" ")
    a, b = b, a + b
```

* Useful in **sequence generation** problems.

---

# 13. Tricky Case – Floating Point While

```python
x = 0.0
while x != 1.0:
    x += 0.1
    if x > 2: 
        break
print(x)
```

* Trap: floating point precision → loop may never exactly hit `1.0`.

---

# 14. Looping Until Valid Input

```python
while True:
    try:
        n = int(input("Enter a number: "))
        break
    except ValueError:
        print("Invalid, try again")
```

* Interviewers test **robust input handling**.

---

# 15. Collatz Conjecture Example

```python
n = 7
while n != 1:
    print(n, end=" → ")
    if n % 2 == 0:
        n //= 2
    else:
        n = 3*n + 1
print(1)
```

* Shows ability to implement **classic math puzzles**.

---

# 16. While with Iterators

```python
nums = iter([1, 2, 3])
while True:
    try:
        print(next(nums))
    except StopIteration:
        break
```

* Trick: **while loop can emulate `for` with iterators**.

---

# 17. Complex FAANG-Style Puzzle

### Detect cycle in a linked list (Floyd’s Algorithm)

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

a, b, c, d = Node(1), Node(2), Node(3), Node(4)
a.next, b.next, c.next, d.next = b, c, d, b  # cycle back to b

slow, fast = a, a
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        print("Cycle detected")
        break
```

* High-level FAANG **while loop problem**.

---

# Core Interview Takeaways

* `while` is **manual** loop control → harder to misuse in interviews.
* Know `break`, `continue`, `pass`, and especially `while-else`.
* Handle **tricky edge cases**: infinite loops, floating-point issues, modifying containers mid-loop.
* Use `while` in real **problem-solving patterns**: searching, input validation, cycle detection, Fibonacci.

---