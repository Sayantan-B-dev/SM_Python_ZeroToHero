# 123-Advanced Python Module Puzzle - Solution

## **1. Setup: Import Modules**

```python
import os
import zipfile
import shutil
import re
```

---

## **2. Navigate Folders Using `os`**

```python
# Current working directory
cwd = os.getcwd()
print("Current folder:", cwd)

# List all files/folders
print(os.listdir(cwd))

# Change directory
os.chdir('some_folder')
print("New folder:", os.getcwd())
```

---

## **3. Zip Multiple Files Dynamically**

```python
# List of files to zip
files_to_zip = [f for f in os.listdir() if f.endswith('.txt')]

# Create zip archive
with zipfile.ZipFile('archive.zip', 'w') as z:
    for file in files_to_zip:
        z.write(file, compress_type=zipfile.ZIP_DEFLATED)
```

---

## **4. Extract Zip Archive**

```python
with zipfile.ZipFile('archive.zip', 'r') as z:
    z.extractall('extracted_files')
```

---

## **5. Zip and Unzip Entire Folder Using `shutil`**

```python
# Zip entire folder
shutil.make_archive('my_folder_archive', 'zip', 'my_folder')

# Extract folder archive
shutil.unpack_archive('my_folder_archive.zip', 'unpacked_folder', 'zip')
```

---

## **6. Searching for a Phone Number in Multiple Files**

* Example: Pattern `123-456-7890` or `1234567890`

```python
# Regex pattern for phone numbers
phone_pattern = r'\b\d{3}[-]?\d{3}[-]?\d{4}\b'

# Folder to search
search_folder = 'extracted_files'

for root, dirs, files in os.walk(search_folder):
    for file in files:
        if file.endswith('.txt'):
            file_path = os.path.join(root, file)
            with open(file_path, 'r') as f:
                content = f.read()
                matches = re.findall(phone_pattern, content)
                if matches:
                    print(f"In file {file_path}: {matches}")
```

**Explanation:**

* `os.walk()` → iterate through **all folders and subfolders**
* `re.findall()` → find all phone numbers matching pattern

---

## **7. Bonus Operations**

1. **Move files to another folder**

```python
target_folder = 'backup'
os.makedirs(target_folder, exist_ok=True)
for file in os.listdir():
    if file.endswith('.txt'):
        shutil.move(file, target_folder)
```

2. **Copy files instead of moving**

```python
for file in os.listdir():
    if file.endswith('.txt'):
        shutil.copy(file, target_folder)
```

3. **Delete files safely**

```python
import send2trash
for file in os.listdir():
    if file.endswith('.bak'):
        send2trash.send2trash(file)
```

4. **Check file size**

```python
for file in os.listdir():
    if os.path.isfile(file):
        print(file, os.path.getsize(file), "bytes")
```

---

### ✅ **Summary**

* Use `os` to **navigate folders** and list files.
* Use `zipfile` for **individual files** and `shutil` for **entire folders**.
* Use **regex** to search phone numbers in multiple files.
* Combine **moving, copying, and deleting** files for folder management.
