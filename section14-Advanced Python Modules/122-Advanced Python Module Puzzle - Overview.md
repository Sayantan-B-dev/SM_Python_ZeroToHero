# 122-Advanced Python Module Puzzle - Overview


## **Exercise: Zipping and Extracting Files**

### **Step 1: Create Sample Files**

1. Create three text files: `file1.txt`, `file2.txt`, `file3.txt`.
2. Each file should contain some **sample text**.

```python
# Example
with open("file1.txt", "w") as f:
    f.write("This is file 1")

with open("file2.txt", "w") as f:
    f.write("This is file 2")

with open("file3.txt", "w") as f:
    f.write("This is file 3")
```

---

### **Step 2: Zip Individual Files**

1. Use the `zipfile` module.
2. Add all three files to a zip archive `my_archive.zip`.

```python
import zipfile

z = zipfile.ZipFile('my_archive.zip', 'w')
z.write('file1.txt', compress_type=zipfile.ZIP_DEFLATED)
z.write('file2.txt', compress_type=zipfile.ZIP_DEFLATED)
z.write('file3.txt', compress_type=zipfile.ZIP_DEFLATED)
z.close()
```

---

### **Step 3: Extract the Zip Archive**

1. Create a folder `extracted_files`.
2. Extract all files from the zip into that folder.

```python
z = zipfile.ZipFile('my_archive.zip', 'r')
z.extractall('extracted_files')
z.close()
```

---

### **Step 4: Zip a Folder**

1. Create a folder `my_folder` and put some text files in it.
2. Use `shutil.make_archive()` to zip the folder into `my_folder_archive.zip`.

```python
import shutil

shutil.make_archive('my_folder_archive', 'zip', 'my_folder')
```

---

### **Step 5: Extract Folder Archive**

1. Use `shutil.unpack_archive()` to extract the folder into `unpacked_folder`.

```python
shutil.unpack_archive('my_folder_archive.zip', 'unpacked_folder', 'zip')
```

---

### **Bonus Challenges**

1. Write a function `zip_files(file_list, zip_name)` that takes a list of files and creates a zip.
2. Write a function `extract_zip(zip_name, extract_to)` that extracts a zip archive to a folder.
3. Use `os.listdir()` to verify **all files are extracted correctly**.

---