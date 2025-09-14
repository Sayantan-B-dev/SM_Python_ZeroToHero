# 119-Timing Your Python Code

## **1. Timing with `time.time()`**

* Simple way to **measure execution time** of code.

```python
import time

# Function example
def generate_numbers(n):
    return [i for i in range(n)]

# Input
num = 5

# Start time
start_time = time.time()

# Code execution
result = generate_numbers(num)
print(result)

# End time
end_time = time.time()

# Total time
total_time = end_time - start_time
print(f"Execution time: {total_time} seconds")
```

**Explanation:**

1. `time.time()` returns **current time in seconds** since epoch.
2. Subtract start from end to get **elapsed time**.

---

## **2. Timing with `timeit` Module**

* More **accurate and repeatable** measurements.
* Can execute a snippet **multiple times** to average performance.

### **Example: Using `timeit.timeit()`**

```python
import timeit

# Function to test
def generate_numbers(n):
    return [i for i in range(n)]

# Statement to execute
stmt = 'generate_numbers(5)'

# Setup code (imports, function definitions)
setup = '''
def generate_numbers(n):
    return [i for i in range(n)]
'''

# Time execution 10000 times
execution_time = timeit.timeit(stmt=stmt, setup=setup, number=10000)
print(f"Execution time: {execution_time} seconds")
```

**Notes:**

* `stmt` = code to run
* `setup` = code to run **once** before timing
* `number` = how many times to repeat

---

## **3. Using Jupyter Notebook Magic `%%timeit`**

* Simplest way in **Jupyter notebooks**.
* Automatically averages **multiple runs** for better accuracy.

```python
%%timeit
def generate_numbers(n):
    return [i for i in range(n)]

generate_numbers(5)
```

**Output Example:**

```
10.2 µs ± 0.3 µs per loop (mean ± std. dev. of 7 runs, 100000 loops each)
```

* Measures **microseconds** and provides **standard deviation**.
* Automatically handles **multiple iterations** for precise measurement.

---

## **4. Tips for Accurate Timing**

1. **Use `timeit` for short code**; `time.time()` may not be accurate for very fast operations.
2. **Avoid I/O operations** in timing (printing slows it down).
3. **Run multiple iterations** (`number` parameter) to get reliable measurements.
4. **Use Jupyter `%%timeit` magic** for quick and easy benchmarking.

---

## **5. Summary Table**

| Method            | Use Case                          | Notes                                      |
| ----------------- | --------------------------------- | ------------------------------------------ |
| `time.time()`     | Quick, approximate timing         | Good for long-running scripts              |
| `timeit.timeit()` | Accurate, repeatable measurements | Can run code many times to average timing  |
| `%%timeit`        | Jupyter Notebook timing           | Auto averages multiple runs, shows std dev |

---