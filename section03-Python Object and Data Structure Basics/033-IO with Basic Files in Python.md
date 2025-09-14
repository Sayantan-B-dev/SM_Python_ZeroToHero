# 033-IO with Basic Files in Python

---

### 1. **Input from User**

* Use `input()` to take user input. Always returns a **string**.

```python
name = input("Enter your name: ")  # User types something
age = int(input("Enter your age: "))  # convert input to integer
```

---

### 2. **Output to Console**

* Use `print()` to display output:

```python
print("Hello, Python!")
print(f"My name is {name} and I am {age} years old.")  # f-string formatting
```

---

### 3. **Opening Files**

* Use `open()` to open a file:

```python
f = open("example.txt", "r")  # 'r' → read mode
```

* Common **modes**:
  \| Mode | Description |
  \|------|-------------|
  \| `'r'` | Read (default) |
  \| `'w'` | Write (overwrite file) |
  \| `'a'` | Append (add to file) |
  \| `'rb'` | Read binary |
  \| `'wb'` | Write binary |
  \| `'r+'` | Read and write |

---

### 4. **Reading from Files**

```python
f = open("example.txt", "r")
content = f.read()  # Reads entire file
f.close()
```

* **Problem**: If you call `f.read()` again, it returns `''` because **file pointer is at the end**.
* **Fix**: use `seek(0)` to reset pointer:

```python
f.seek(0)
content = f.read()
```

* **Read lines as a list**:

```python
lines = f.readlines()  # ['line1\n', 'line2\n', ...]
```

---

### 5. **Writing to Files**

```python
f = open("output.txt", "w")
f.write("Hello World!\n")
f.write("Python File Handling")
f.close()
```

* Append mode:

```python
f = open("output.txt", "a")
f.write("\nNew Line Added")
f.close()
```

---

### 6. **Using `with open()` (Recommended)**

* Automatically closes the file after block execution → safer.

```python
# Reading
with open("example.txt", "r") as f:
    content = f.read()
    lines = f.readlines()  # optional

# Writing
with open("output.txt", "w") as f:
    f.write("Hello World!")

# Appending
with open("output.txt", "a") as f:
    f.write("\nAppending a new line")
```

* Modes can be specified:

```python
with open("file.txt", mode="r") as f:
    ...
```

---

### 7. **Key Notes**

* Always **close** a file after opening (use `f.close()` or `with open()`).
* **`read()`** reads entire content, **`readline()`** reads one line, **`readlines()`** reads all lines into a list.
* **`seek(0)`** moves the pointer back to the start if you need to reread.
* **`write()`** overwrites in `'w'` mode, adds in `'a'` mode.

---