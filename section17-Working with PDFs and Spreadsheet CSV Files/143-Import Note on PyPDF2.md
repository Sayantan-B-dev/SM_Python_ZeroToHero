# 143-Import Note on PyPDF2

# 📑 Import Note on `PyPDF2` → `pypdf`

### 🔹 Background

* The old **`PyPDF2`** library was widely used for reading, writing, and editing PDFs in Python.
* Development of **`PyPDF2`** has now **stopped**.
* The project has been taken over and renamed to **`pypdf`** which is the **actively maintained version**.

---

### 🔹 Installation

```bash
pip install pypdf
```

---

### 🔹 Importing

✅ New way (recommended):

```python
from pypdf import PdfReader, PdfWriter
```

⚠️ Old code with `PyPDF2`:

```python
from PyPDF2 import PdfReader, PdfWriter
```

👉 This will still work if you alias:

```python
import pypdf as PyPDF2   # creates backward-compatible alias
```

---

### 🔹 Example Usage

```python
from pypdf import PdfReader, PdfWriter

# Read PDF
reader = PdfReader("input.pdf")
print(len(reader.pages))
print(reader.pages[0].extract_text())

# Write/Merge
writer = PdfWriter()
for page in reader.pages:
    writer.add_page(page)

with open("output.pdf", "wb") as f:
    writer.write(f)
```

---

### 🔹 Key Takeaway

* `pypdf` = **modern, updated, recommended** ✅
* `PyPDF2` = **outdated, no longer maintained** ❌
* If following old tutorials:

  * Just swap `PyPDF2` → `pypdf` in imports.
  * Or alias `pypdf as PyPDF2` to keep code unchanged.

---