# 145-PDFs and Spreadsheets Python Puzzle Exercise

# 📑 Tricky Problems with PDFs

### 1. **Unreadable Text Extraction**

* Some PDFs don’t give proper text when using `.extract_text()`.
* Reason: text may be stored as **scanned images** or **vector glyphs** (not actual text).
* Fix:

  * Use **OCR** with `pytesseract` + `PIL` for scanned PDFs.

  ```python
  from pdf2image import convert_from_path
  import pytesseract

  pages = convert_from_path("scanned.pdf")
  for p in pages:
      text = pytesseract.image_to_string(p)
      print(text)
  ```

---

### 2. **Encrypted or Password-Protected PDFs**

* Opening may fail with `PdfReadError`.
* Fix: decrypt first.

  ```python
  reader = PdfReader("secure.pdf")
  reader.decrypt("mypassword")
  ```

---

### 3. **Rotated Pages**

* Extracted text may appear rotated.
* Fix: rotate back before processing.

  ```python
  page = reader.pages[0]
  page.rotate(-90)
  ```

---

### 4. **Merging PDFs with Different Sizes**

* Pages get cropped or shifted.
* Fix: use `page.merge_page()` with scaling/translation OR use `reportlab` to create a consistent canvas.

---

### 5. **Metadata Issues**

* Some PDFs lose metadata when modified.
* Fix: explicitly set metadata when writing:

  ```python
  writer.add_metadata({"/Title": "Report", "/Author": "Sayantan"})
  ```

---

# 📊 Tricky Problems with Spreadsheets

### 1. **Encoding Errors in CSV**

* Common: `UnicodeDecodeError` when reading CSV.
* Fix: always set encoding explicitly.

  ```python
  import csv
  with open("data.csv", encoding="utf-8") as f:
      reader = csv.reader(f)
  ```

---

### 2. **Extra Blank Lines (Windows CSV)**

* Writing CSV may insert blank rows.
* Fix: add `newline=""`.

  ```python
  with open("output.csv", "w", newline="", encoding="utf-8") as f:
      writer = csv.writer(f)
      writer.writerow(["Name", "Age"])
  ```

---

### 3. **Large Excel Files**

* Reading/writing big `.xlsx` files with `openpyxl` is slow.
* Fix:

  * Use **`pandas`** for speed (`read_excel`, `to_excel`)
  * Or use **`pyxlsb`** for binary Excel (`.xlsb`).

---

### 4. **Formulas in Excel**

* `openpyxl` can **read formulas but not evaluate them**.
* Fix: either use Excel itself or `xlwings` (controls real Excel app).

---

### 5. **Merged Cells**

* Iteration fails because merged cells return only one value.
* Fix: unmerge first or handle merged cells carefully.

```python
for row in ws.iter_rows():
    for cell in row:
        print(cell.value)
```

---

### 6. **Google Sheets API Errors**

* Common: `403 PERMISSION_DENIED`.
* Fix: share the sheet with your **service account email** (from credentials).

---

### 7. **Large CSV Handling**

* Very large CSVs don’t fit into memory.
* Fix: read in **chunks** with pandas:

  ```python
  for chunk in pd.read_csv("big.csv", chunksize=50000):
      process(chunk)
  ```

---

# ✅ Takeaways

* **PDF tricky points**: text extraction (OCR needed), encryption, rotation, merging with mismatched sizes, metadata.
* **Spreadsheet tricky points**: encoding (`utf-8` vs system defaults), blank lines in CSV, performance on large files, formula handling, Google Sheets API permissions.
* Always **specify encoding**, **handle errors gracefully**, and **test with different platforms (Windows/Linux)** to avoid surprises.

---