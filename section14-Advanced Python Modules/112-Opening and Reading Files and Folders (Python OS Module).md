# 112-Opening and Reading Files and Folders (Python OS Module)

## **1. Current Working Directory (PWD) and Listing Files**

```python
import os

# Get current working directory
cwd = os.getcwd()
print("Current Directory:", cwd)

# List files and directories in current directory
files = os.listdir(cwd)
print("Files and folders:", files)
```

---

## **2. Moving Files with `shutil`**

```python
import shutil

# Move a file to another directory
source_file = 'example.txt'
destination_dir = 'backup_folder'
shutil.move(source_file, destination_dir)
```

* If the destination **doesn’t exist**, it will raise an error.

---

## **3. Deleting Files and Directories**

### **A. Delete a single file**

```python
import os
os.unlink('file_to_delete.txt')  # Removes the file
```

### **B. Delete an empty directory**

```python
os.rmdir('empty_folder')
```

### **C. Delete a directory with contents**

```python
import shutil
shutil.rmtree('folder_with_files')
```

### **D. Safe deletion with `send2trash` (optional)**

```python
# Install send2trash first
# pip install send2trash
from send2trash import send2trash

send2trash('file_to_trash.txt')  # Moves file to recycle bin
```

* **Benefit:** Safer than `unlink()` or `rmtree()` because file can be restored.

---

## **4. Walking Through Directories with `os.walk()`**

* `os.walk()` **yields a tuple** for each directory in the tree:

```python
for dirpath, dirnames, filenames in os.walk('.'):
    print("Current Directory:", dirpath)
    print("Subdirectories:", dirnames)
    print("Files:", filenames)
    print('-'*40)
```

* **Example output:**

```
Current Directory: .
Subdirectories: ['folder1', 'folder2']
Files: ['file1.txt', 'file2.py']
----------------------------------------
Current Directory: ./folder1
Subdirectories: []
Files: ['file3.txt']
```

**Key Notes:**

* Walks recursively through all subdirectories.
* Useful for **batch file operations**, searching, or processing files in folders.

---

## **5. Reading and Writing Files (Basic)**

### **Open and read a file**

```python
# Open file in read mode
with open('example.txt', 'r') as f:
    content = f.read()  # Reads entire file
    print(content)
```

### **Read line by line**

```python
with open('example.txt', 'r') as f:
    for line in f:
        print(line.strip())
```

### **Write to a file**

```python
with open('output.txt', 'w') as f:
    f.write("Hello World\n")
```

### **Append to a file**

```python
with open('output.txt', 'a') as f:
    f.write("Adding new line\n")
```

---

## **6. Summary Table of File Operations**

| Operation                     | Module     | Function/Method          |
| ----------------------------- | ---------- | ------------------------ |
| Current directory             | os         | os.getcwd()              |
| List files/folders            | os         | os.listdir(path)         |
| Move file                     | shutil     | shutil.move(file, dir)   |
| Delete file                   | os         | os.unlink(path)          |
| Delete empty directory        | os         | os.rmdir(path)           |
| Delete non-empty directory    | shutil     | shutil.rmtree(path)      |
| Safe delete (recycle bin)     | send2trash | send2trash(path)         |
| Walk directory tree           | os         | os.walk(path)            |
| Open file for reading/writing | builtin    | open('file','r'/'w'/'a') |

---