# 114-Python Math and Random Modules

## **1. Math Module**

* Provides **mathematical functions, constants, and rounding utilities**.
* Use `help(math)` to see **all available functions**.

```python
import math
help(math)  # Shows documentation for math module
```

---

### **2. Rounding Numbers**

* **`round(number)`** – rounds to nearest integer (ties go to nearest even number)

```python
print(round(4.5))  # 4
print(round(5.5))  # 6
```

* **`math.floor(number)`** – rounds **down**
* **`math.ceil(number)`** – rounds **up**

```python
print(math.floor(4.7))  # 4
print(math.ceil(4.3))   # 5
```

---

### **3. Mathematical Constants**

```python
print(math.pi)     # 3.141592653589793
print(math.e)      # 2.718281828459045
print(math.inf)    # Infinity
print(math.nan)    # Not a Number
```

---

### **4. Logarithms**

```python
print(math.log(8, 2))  # log base 2 of 8 -> 3.0
print(math.log(math.e)) # Natural log (base e) -> 1.0
```

* `math.log(x, base)` → log of x to the given base.
* `math.log(x)` → natural log by default (base e).

---

### **5. Trigonometry**

```python
# Angle in radians
theta = math.pi / 4
print(math.sin(theta))  # 0.7071067811865475
print(math.cos(theta))  # 0.7071067811865475

# Convert between degrees and radians
print(math.radians(90))  # 1.5707963267948966
print(math.degrees(math.pi/2))  # 90.0
```

* Useful in **physics, graphics, rotations, navigation**.

---

### **6. NumPy (Fun & Scientific Computing)**

* Powerful library for **arrays, vectorized operations, and math functions**.

```python
import numpy as np

arr = np.array([1,2,3,4])
print(np.sqrt(arr))  # [1. 1.414 1.732 2.0]
print(np.mean(arr))  # 2.5
print(np.sin(arr))   # Apply sin element-wise
```

* **Memory efficient and fast** for large computations.

---

## **7. Random Module**

* Provides **pseudo-random number generation**.

```python
import random
```

### **7.1 Seed**

* Controls **reproducibility of random numbers**.

```python
random.seed(42)
print(random.randint(1,10))  # Always same sequence with same seed
```

### **7.2 Random Integers and Floats**

```python
print(random.randint(1,100))    # Random integer in [1,100]
print(random.uniform(0, 10))    # Random float in [0.0, 10.0]
```

### **7.3 Random Choice / Sample**

```python
lst = ['a','b','c','d']

# Random single element
print(random.choice(lst))

# Random multiple elements (with replacement)
print(random.choices(lst, k=3))

# Random multiple elements (without replacement)
print(random.sample(lst, 3))
```

### **7.4 Shuffle**

```python
cards = [1,2,3,4,5]
random.shuffle(cards)
print(cards)  # Randomly shuffled list
```

### **7.5 Gaussian / Normal Distribution**

```python
# Mean=0, Stddev=1
print(random.gauss(0, 1))
```

* Useful for **simulating real-world distributions**, e.g., height, IQ, or measurements.

---

## **8. Summary Table of Key Math & Random Functions**

| Module | Function                | Description                           |
| ------ | ----------------------- | ------------------------------------- |
| math   | floor(x)                | Round down                            |
| math   | ceil(x)                 | Round up                              |
| math   | round(x)                | Round to nearest integer              |
| math   | log(x, base)            | Logarithm                             |
| math   | sin, cos, tan           | Trigonometry                          |
| math   | radians(x) / degrees(x) | Convert angles                        |
| math   | pi, e, inf, nan         | Constants                             |
| random | seed(x)                 | Initialize RNG                        |
| random | randint(a,b)            | Random integer \[a,b]                 |
| random | uniform(a,b)            | Random float \[a,b]                   |
| random | choice(seq)             | Random element                        |
| random | choices(seq, k)         | Multiple elements with replacement    |
| random | sample(seq, k)          | Multiple elements without replacement |
| random | shuffle(list)           | Shuffle in place                      |
| random | gauss(mu, sigma)        | Gaussian distributed value            |

---