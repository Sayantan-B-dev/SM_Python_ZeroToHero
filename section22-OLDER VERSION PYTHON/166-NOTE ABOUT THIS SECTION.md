# 166-NOTE ABOUT THIS SECTION
---

# 🐍 Python 2 vs Python 3

| **Feature**         | **Python 2**                                                     | **Python 3**                                    |
| ------------------- | ---------------------------------------------------------------- | ----------------------------------------------- |
| **Release Year**    | 2000                                                             | 2008                                            |
| **Support**         | Official support ended Jan 1, 2020                               | Still active and updated                        |
| **Print**           | `print "Hello"` (statement)                                      | `print("Hello")` (function)                     |
| **Division**        | `5/2 = 2` (integer division by default)                          | `5/2 = 2.5` (true division by default)          |
| **Unicode**         | Strings are ASCII by default, need `u"text"` for Unicode         | Strings are Unicode by default                  |
| **xrange vs range** | `xrange()` exists (efficient iterator), `range()` returns a list | Only `range()` (works like Python 2’s `xrange`) |
| **Error Handling**  | `except Exception, e:`                                           | `except Exception as e:`                        |
| **Input Function**  | `raw_input()` for strings, `input()` evaluates                   | `input()` always returns string                 |
| **Iterators**       | `.next()` method used                                            | `next()` function used                          |
| **Libraries**       | Many libraries written for Python 2 (legacy)                     | All modern libraries support Python 3           |
| **Community**       | Deprecated, no new features                                      | Standard for all new development                |

---

### ✅ Quick Takeaway:

* **Python 2** = old, unsupported, ASCII strings, integer division by default.
* **Python 3** = modern, Unicode strings, true division, and all new projects use it.

---