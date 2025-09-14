# 120-Quick Note on Paths

## **1. Using the `os` Module**

* Handles **file and directory paths** in a platform-independent way.

```python
import os

# Current working directory
cwd = os.getcwd()
print(cwd)

# Join paths (cross-platform)
file_path = os.path.join(cwd, 'folder', 'file.txt')
print(file_path)

# Absolute path
abs_path = os.path.abspath('file.txt')
print(abs_path)

# Check if file or folder exists
print(os.path.exists(file_path))  # True/False
```

---

## **2. Path Separators**

* Different OS have different separators:

  * Windows → `\` (backslash)
  * Linux / Mac → `/` (forward slash)
* **Use `os.path.join()`** to avoid hardcoding separators.

```python
folder = "data"
filename = "test.txt"

# Correct cross-platform path
path = os.path.join(folder, filename)
print(path)
```

---

## **3. Common `os.path` Functions**

| Function                 | Description                  |
| ------------------------ | ---------------------------- |
| `os.path.join(a, b, …)`  | Join paths cross-platform    |
| `os.path.exists(path)`   | Check if path exists         |
| `os.path.isdir(path)`    | Check if directory           |
| `os.path.isfile(path)`   | Check if file                |
| `os.path.basename(path)` | Get file/folder name         |
| `os.path.dirname(path)`  | Get parent directory         |
| `os.path.abspath(path)`  | Get absolute path            |
| `os.path.split(path)`    | Split into (dir, file)       |
| `os.path.splitext(path)` | Split into (file, extension) |

---

## **4. Using `pathlib` (Modern, Recommended)**

```python
from pathlib import Path

# Current directory
cwd = Path.cwd()
print(cwd)

# Join paths
file_path = cwd / 'folder' / 'file.txt'
print(file_path)

# Check existence
print(file_path.exists())

# Create directories
(Path.cwd() / 'new_folder').mkdir(exist_ok=True)

# Get parent
print(file_path.parent)
```

* `pathlib` is **object-oriented** and **cross-platform**.

---

## **5. Device-Specific Notes**

1. **Windows paths**

   * Drive letters: `C:\Users\Username\Documents`
   * Can use raw string `r"C:\Users\..."` to avoid escape issues
   * `os.path.join()` handles the backslash automatically

2. **Linux / Mac paths**

   * Rooted at `/`
   * Forward slash `/` used in paths
   * `os.path.join()` works the same way

3. **Relative vs Absolute Paths**

   * Relative → relative to current working directory
   * Absolute → full path from root or drive

```python
relative = Path('folder/file.txt')
absolute = relative.resolve()
print(absolute)
```

---

## **6. Quick Tips**

* Always use `os.path.join()` or `Path` objects to avoid OS-specific bugs.
* Avoid manually typing `\` in Windows (use raw string `r"..."` if needed).
* For **network drives or external devices**, treat them like regular paths, e.g., `\\NetworkDrive\folder\file.txt` (Windows).

---