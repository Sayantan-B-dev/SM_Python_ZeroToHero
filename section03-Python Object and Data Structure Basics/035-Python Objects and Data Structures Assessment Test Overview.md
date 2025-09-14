# 035-Python Objects and Data Structures Assessment Test Overview

---

### Object Types and Data Structures

**Numbers:** Represent integers (`int`) and floating point numbers (`float`) for math operations.
**Strings:** Ordered sequences of characters, immutable.
**Lists:** Ordered, mutable collections, can hold mixed data types.
**Tuples:** Ordered, immutable collections, usually for fixed data.
**Dictionaries:** Key-value pairs, unordered (Python 3.7+ maintains insertion order).

---

### Numbers

Equation example (equal to 100.25):

```python
(10**2) + (5*2)/4 - 1 + 0.25
```

**Expressions:**

* `4 * (6 + 5)` → **44**
* `4 * 6 + 5` → **29**
* `4 + 6 * 5` → **34**
* `3 + 1.5 + 4` → type is **float**

**Square root / Square:**

* Square root → `math.sqrt(x)` or `x**0.5`
* Square → `x**2`

---

### Strings

`s = 'hello'`

* Get `'e'`:

  ```python
  s[1]
  ```

* Reverse string:

  ```python
  s[::-1]
  ```

* Get `'o'`:

  ```python
  s[4]      # Method 1  
  s[-1]     # Method 2  
  ```

---

### Lists

* Build `[0,0,0]`:

  ```python
  [0,0,0]              # Method 1  
  [0]*3                # Method 2  
  ```

* Replace `'hello'`:

  ```python
  list3 = [1,2,[3,4,'hello']]  
  list3[2][2] = 'goodbye'  
  ```

* Sort list:

  ```python
  list4 = [5,3,4,6,1]  
  list4.sort()  
  ```

---

### Dictionaries

* `{'simple_key':'hello'}` → `d['simple_key']`
* `{'k1':{'k2':'hello'}}` → `d['k1']['k2']`
* `{'k1':[{'nest_key':['this is deep',['hello']]}]}` → `d['k1'][0]['nest_key'][1][0]`
* `{'k1':[1,2,{'k2':['this is tricky',{'tough':[1,2,['hello']]}]}]}` → `d['k1'][2]['k2'][1]['tough'][2][0]`

**Can you sort a dictionary?**
Not directly, because dictionaries map keys to values. But you can sort **keys** or **items** into a list.

---

### Tuples

* **Difference from lists:** Tuples are immutable.
* **Create a tuple:**

  ```python
  t = (1,2,3)
  ```

---

### Sets

* **Unique feature:** No duplicates, unordered.
* Unique values from list:

  ```python
  list5 = [1,2,2,33,4,4,11,22,3,3,2]  
  set(list5)  
  ```

---

### Booleans

* `2 > 3` → False
* `3 <= 2` → False
* `3 == 2.0` → False
* `3.0 == 3` → True
* `4**0.5 != 2` → False

**Final Question:**

```python
l_one = [1,2,[3,4]]  
l_two = [1,2,{'k1':4}]  
l_one[2][0] >= l_two[2]['k1']   # 3 >= 4 → False
```

---