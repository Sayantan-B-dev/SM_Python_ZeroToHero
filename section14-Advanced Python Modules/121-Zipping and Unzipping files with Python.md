# 121-Zipping and Unzipping files with Python

## **1. Creating and Writing Files**

* First, create some sample files to zip:

```python
# Create two files
with open("file1.txt", "w") as f:
    f.write("Hello from file 1")

with open("file2.txt", "w") as f:
    f.write("Hello from file 2")
```

---

## **2. Zipping Individual Files Using `zipfile`**

```python
import zipfile

# Create a Zip file in write mode
z = zipfile.ZipFile('my_files.zip', 'w')

# Add files to the zip
z.write('file1.txt', compress_type=zipfile.ZIP_DEFLATED)
z.write('file2.txt', compress_type=zipfile.ZIP_DEFLATED)

# Close the zip file
z.close()
```

* `compress_type=zipfile.ZIP_DEFLATED` → compresses the files.
* You can open the zip in **read mode** to check its contents or extract:

```python
z = zipfile.ZipFile('my_files.zip', 'r')
z.extractall('extracted_files')  # Extract all files to folder
z.close()
```

---

## **3. Zipping Entire Folders Using `shutil`**

* Useful for **zipping a directory instead of individual files**:

```python
import shutil

# Create a zip archive from a folder
shutil.make_archive('my_folder_archive', 'zip', 'folder_to_zip')  # folder_to_zip is existing folder
```

* Parameters:

  * `'my_folder_archive'` → output zip filename (without `.zip`)
  * `'zip'` → archive format
  * `'folder_to_zip'` → folder to compress

* Extract archive:

```python
shutil.unpack_archive('my_folder_archive.zip', 'extracted_folder', 'zip')
```

* Parameters:

  * `'my_folder_archive.zip'` → zip file to extract
  * `'extracted_folder'` → folder where contents will go
  * `'zip'` → file format

---

## **4. Quick Summary**

| Task                   | Method / Function                                |
| ---------------------- | ------------------------------------------------ |
| Zip individual files   | `zipfile.ZipFile('name.zip','w')` + `write()`    |
| Add compression        | `compress_type=zipfile.ZIP_DEFLATED`             |
| Extract files          | `extractall('folder')`                           |
| Zip entire folder      | `shutil.make_archive('name','zip','folder')`     |
| Extract folder archive | `shutil.unpack_archive('name.zip','dest','zip')` |

---