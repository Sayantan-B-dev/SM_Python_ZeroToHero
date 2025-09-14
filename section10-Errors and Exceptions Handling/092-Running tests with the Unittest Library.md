# 092-Running tests with the Unittest Library

## **1. What is Unit Testing?**

* **Unit testing** is the practice of testing **individual units or components** of code (usually functions or methods) to ensure they work correctly.
* Python provides a built-in module called **`unittest`** for this purpose.

---

## **2. Installing `unittest`**

* `unittest` is **built into Python**, so you **don’t need to install it** separately.
* Just make sure you are using **Python 3.x**.

```bash
python --version
# Should be 3.x
```

---

## **3. Writing a Unit Test**

* Unit tests are written as classes that **inherit from `unittest.TestCase`**.
* Assertions like `self.assertEqual` are used to check results.

---

### **Example 1: Testing a Simple Function**

Suppose we have a function that capitalizes words in a string:

```python
# my_module.py

def format_name(name):
    """
    Converts the name string to title case.
    """
    return name.title()
```

Now, write a unit test:

```python
# test_my_module.py
import unittest
from my_module import format_name

class TestFormatName(unittest.TestCase):
    
    def test_title_case(self):
        self.assertEqual(format_name("john doe"), "John Doe")
        self.assertEqual(format_name("JANE DOE"), "Jane Doe")
        self.assertEqual(format_name("alice"), "Alice")

if __name__ == "__main__":
    unittest.main()
```

---

### **Explanation**

1. **`unittest.TestCase`**

   * Base class for all test cases.
   * Provides methods like `assertEqual`, `assertTrue`, `assertFalse`, `assertRaises`, etc.

2. **`self.assertEqual(a, b)`**

   * Checks if `a == b`.
   * If not, the test **fails**.

3. **`.title()`**

   * Converts the first character of each word to uppercase and the rest to lowercase.

   ```python
   "john doe".title()  # "John Doe"
   ```

4. **`unittest.main()`**

   * Runs all the tests in the file when executed.

---

## **4. Running the Unit Test**

1. **Run via command line:**

```bash
python test_my_module.py
```

2. **Output Example:**

```
...
----------------------------------------------------------------------
Ran 3 tests in 0.001s

OK
```

* Each dot (`.`) represents a passing test.
* If a test fails, it will show an `AssertionError`.

---

## **5. Additional `unittest` Features**

| Feature        | Example                                          |
| -------------- | ------------------------------------------------ |
| `assertTrue`   | `self.assertTrue(5 > 3)`                         |
| `assertFalse`  | `self.assertFalse(5 < 3)`                        |
| `assertRaises` | `with self.assertRaises(ZeroDivisionError): 1/0` |
| `setUp`        | Method run **before each test**                  |
| `tearDown`     | Method run **after each test**                   |

---

### **Example 2: Testing Exception**

```python
def divide(a, b):
    return a / b

class TestDivide(unittest.TestCase):
    def test_zero_division(self):
        with self.assertRaises(ZeroDivisionError):
            divide(5, 0)
```

---

## ✅ **Summary**

* `unittest` is **built-in**, no installation needed.
* Use `TestCase` to group tests.
* Use assertions like `assertEqual`, `assertTrue`, `assertFalse`.
* `.title()` is a string method you can test with `assertEqual`.
* Run tests with `unittest.main()` or `python -m unittest test_file.py`.

---