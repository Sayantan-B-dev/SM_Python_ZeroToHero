# 036-Python Objects and Data Structures Assessment Test Solutions

---

### 🔹 Advanced / Tricky Python Interview Questions (Based on Numbers, Strings, Lists, Dicts, Tuples, Sets, Booleans)

---

#### **Numbers**

1. Why is `0.1 + 0.2 != 0.3` in Python?

   * Floating-point precision issue due to binary representation.

2. Predict the output:

   ```python
   a = 10
   b = 3
   print(a // b)   # floor division
   print(a / b)    # float division
   print(a % b)    # modulus
   print(divmod(a, b))
   ```

   * `3`, `3.333...`, `1`, `(3, 1)`

3. Tricky:

   ```python
   x = 2 ** 3 ** 2
   ```

   * Exponentiation is **right-associative**, so `2 ** (3 ** 2) = 2 ** 9 = 512`.

---

#### **Strings**

1. Output?

   ```python
   s = "abcde"
   print(s[::-2])
   ```

   * `"eca"`

2. Palindrome check (interview classic):

   ```python
   s = "madam"
   print(s == s[::-1])  # True
   ```

3. Interning behavior:

   ```python
   a = "hello"
   b = "hello"
   print(a is b)   # True (sometimes, due to interning)
   ```

---

#### **Lists**

1. Trick:

   ```python
   list1 = [1,2,3]
   list2 = list1
   list2.append(4)
   print(list1)
   ```

   * `[1,2,3,4]` (both refer to same object).

2. Nested reference:

   ```python
   list1 = [[1,2]] * 3
   list1[0][0] = 99
   print(list1)
   ```

   * `[[99,2],[99,2],[99,2]]` (same inner list repeated).

3. Sorting trick:

   ```python
   nums = [2, -1, 5, 0]
   print(sorted(nums, key=lambda x: abs(x)))
   ```

   * `[0, -1, 2, 5]`

---

#### **Dictionaries**

1. Trick:

   ```python
   d = {True: "yes", 1: "no", 1.0: "maybe"}
   print(d)
   ```

   * `{True: "maybe"}` because `True == 1 == 1.0` → keys collide.

2. Merging dicts:

   ```python
   d1 = {"a":1}
   d2 = {"a":2, "b":3}
   print({**d1, **d2})
   ```

   * `{'a':2, 'b':3}` (later dict overwrites).

3. Key order:

   ```python
   d = {"x":1, "y":2, "z":3}
   print(list(d.keys())[0])
   ```

   * Always `"x"` in Python 3.7+ (insertion ordered).

---

#### **Tuples**

1. Mutable inside immutable:

   ```python
   t = (1, [2,3], 4)
   t[1][0] = 99
   print(t)
   ```

   * `(1, [99,3], 4)` → tuple is immutable, but its contents may be mutable.

2. Single-element tuple:

   ```python
   t = (1)
   print(type(t))  # int
   t = (1,)
   print(type(t))  # tuple
   ```

---

#### **Sets**

1. Trick:

   ```python
   s = {1, 2, 2, 3, 4}
   print(s)
   ```

   * `{1, 2, 3, 4}` → duplicates removed.

2. Frozen sets (immutable sets):

   ```python
   fs = frozenset([1,2,3])
   print(fs)
   ```

   * `frozenset({1,2,3})`

3. Set operations:

   ```python
   a = {1,2,3}
   b = {3,4,5}
   print(a & b, a | b, a - b)
   ```

   * `{3}`, `{1,2,3,4,5}`, `{1,2}`

---

#### **Booleans**

1. Short-circuit behavior:

   ```python
   print(0 and 5)     # 0
   print(1 and 5)     # 5
   print(0 or 5)      # 5
   print([] or "hi")  # hi
   ```

2. Weird comparison:

   ```python
   print(True == 1)      # True
   print(False == 0)     # True
   print(True + True)    # 2
   print(bool("False"))  # True (non-empty string)
   ```

---
