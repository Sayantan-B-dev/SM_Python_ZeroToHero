# 144-Working with PDF Files in Python


# 📑 PyPDF2 → pypdf Guide

---

## 🔹 1. Installation

Old (unmaintained):

```bash
pip install PyPDF2
```

New (maintained, recommended):

```bash
pip install pypdf
```

---

## 🔹 2. Import & Version Differences

### Old style (`PyPDF2`)

```python
from PyPDF2 import PdfFileReader, PdfFileWriter

reader = PdfFileReader(open("file.pdf", "rb"))
writer = PdfFileWriter()
```

### New style (`pypdf`)

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("file.pdf")
writer = PdfWriter()
```

👉 Difference:

* `PdfFileReader` → **`PdfReader`**
* `PdfFileWriter` → **`PdfWriter`**
* `PdfFileMerger` → merged into `PdfWriter`

---

## 🔹 3. Basic Operations

### ✅ Open & Read PDF

```python
from pypdf import PdfReader

pdf_r = PdfReader("input.pdf")

print(len(pdf_r.pages))              # number of pages
print(pdf_r.pages[0].extract_text()) # extract text from page 1
```

---

### ✅ Write / Create New PDF

```python
from pypdf import PdfWriter

writer = PdfWriter()
writer.add_blank_page(width=300, height=400)

with open("new.pdf", "wb") as f:
    writer.write(f)
```

---

### ✅ Copy Pages (Extract)

```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

# Extract first 2 pages
for i in range(2):
    writer.add_page(reader.pages[i])

with open("extract.pdf", "wb") as f:
    writer.write(f)
```

---

### ✅ Merge PDFs

```python
from pypdf import PdfReader, PdfWriter

writer = PdfWriter()

for file in ["file1.pdf", "file2.pdf"]:
    reader = PdfReader(file)
    for page in reader.pages:
        writer.add_page(page)

with open("merged.pdf", "wb") as f:
    writer.write(f)
```

---

### ✅ Split PDFs

```python
reader = PdfReader("big.pdf")

for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as f:
        writer.write(f)
```

---

### ✅ Rotate Pages

```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

page = reader.pages[0]
page.rotate(90)   # rotate clockwise 90°
writer.add_page(page)

with open("rotated.pdf", "wb") as f:
    writer.write(f)
```

---

### ✅ Add Watermark

```python
reader = PdfReader("input.pdf")
watermark = PdfReader("watermark.pdf").pages[0]
writer = PdfWriter()

for page in reader.pages:
    page.merge_page(watermark)
    writer.add_page(page)

with open("watermarked.pdf", "wb") as f:
    writer.write(f)
```

---

### ✅ Encryption & Passwords

```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

writer.encrypt("mypassword")

with open("secure.pdf", "wb") as f:
    writer.write(f)
```

To open an encrypted PDF:

```python
reader = PdfReader("secure.pdf")
reader.decrypt("mypassword")
```

---

### ✅ Metadata

```python
reader = PdfReader("input.pdf")
print(reader.metadata)   # title, author, subject, etc.

writer = PdfWriter()
writer.add_metadata({
    "/Title": "My Report",
    "/Author": "Sayantan",
})
```

---

## 🔹 4. Summary of Operations

| Operation    | Method (old)                      | Method (new `pypdf`)             |
| ------------ | --------------------------------- | -------------------------------- |
| Open PDF     | `PdfFileReader(file)`             | `PdfReader(file)`                |
| Write PDF    | `PdfFileWriter()`                 | `PdfWriter()`                    |
| Count pages  | `reader.getNumPages()`            | `len(reader.pages)`              |
| Extract text | `reader.getPage(i).extractText()` | `reader.pages[i].extract_text()` |
| Add page     | `writer.addPage(page)`            | `writer.add_page(page)`          |
| Rotate       | `page.rotateClockwise(90)`        | `page.rotate(90)`                |
| Merge PDFs   | `PdfFileMerger`                   | `PdfWriter` (loop pages)         |
| Metadata     | `reader.getDocumentInfo()`        | `reader.metadata`                |
| Encrypt      | `writer.encrypt(password)`        | `writer.encrypt(password)`       |

---

✅ **Takeaway**:

* Use **`pypdf`** instead of `PyPDF2`.
* Most function names are **simplified** (`getPage → pages[i]`, `extractText → extract_text`).
* Core operations = **read, write, split, merge, rotate, watermark, encrypt, metadata**.

---