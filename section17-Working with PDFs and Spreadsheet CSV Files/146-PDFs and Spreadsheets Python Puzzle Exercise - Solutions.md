# 146-PDFs and Spreadsheets Python Puzzle Exercise - Solutions

# 📑 PDF Problems for Interviews

### 1. Extract all text from a PDF

* Simple: use `pypdf.PdfReader`.
* Trick: PDF may contain images (no text).
* Expected: mention OCR fallback (`pytesseract` + `pdf2image`).

---

### 2. Merge multiple PDFs into one

* Show how to loop through multiple files and combine pages.
* Edge case: different page sizes (solution: normalize with `reportlab` or scaling).

---

### 3. Split a PDF into separate pages

* Save each page into its own PDF file.
* Edge case: preserve metadata for each output.

---

### 4. Add watermark to every page

* Merge a watermark page onto all others.
* Edge case: watermark transparency.

---

### 5. Encrypt/Decrypt a PDF

* Encrypt a PDF with a password.
* Then, demonstrate reading it back using the password.

---

### 6. Count words/pages in a PDF

* `len(reader.pages)` for page count.
* `extract_text()` + `split()` for word count.
* Edge case: text extraction fails if PDF is scanned.

---

### 7. Parse PDF Invoices / Tables

* Interviewers may test: “Extract all invoice numbers from a batch of PDFs.”
* Expected: regex on extracted text, or structured parsing with `pdfplumber`.

---

# 📊 Spreadsheet Problems for Interviews

### 1. Read and process CSV file

* Example: “Read a CSV of student marks and output top scorer.”
* Expected: use `pandas` or `csv.reader`.
* Edge case: handle UTF-8 encoding issues, blank lines.

---

### 2. Convert CSV to Excel

* Simple pipeline: `pandas.read_csv()` → `to_excel()`.
* Edge case: large files (use `chunksize`).

---

### 3. Clean spreadsheet data

* Example: “Remove duplicate rows and save cleaned data.”

```python
df = pd.read_excel("data.xlsx")
df = df.drop_duplicates()
df.to_excel("cleaned.xlsx", index=False)
```

---

### 4. Work with Excel formulas

* Q: “Can `openpyxl` calculate formulas?”
* A: No, it only **reads formulas, not evaluate**.
* Trick: mention `xlwings` or let Excel handle recalculation.

---

### 5. Handle merged cells in Excel

* Interviewers may ask how to read merged cells (common in reports).
* Answer: iterate carefully, or unmerge before processing.

---

### 6. Append rows to CSV without overwriting

```python
import csv
with open("output.csv", "a", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["Alice", 90])
```

---

### 7. Connect to Google Sheets via API

* Interview question: “How would you push processed data to Google Sheets?”
* Expected: mention `gspread` + service account credentials.

---

# ✅ Interview Takeaways

👉 For **PDF**:

* Know `pypdf` basics: read, write, split, merge, watermark, encrypt.
* Be ready to talk about **OCR for scanned PDFs**.
* Know how to handle **metadata** and **page rotations**.

👉 For **Spreadsheets**:

* Comfortable with **`pandas`**, **`csv` module**, and **`openpyxl`**.
* Mention **encoding problems** and **large file handling**.
* Google Sheets API for cloud workflows.

👉 Interview Tip:
Don’t just code — **explain trade-offs**:

* “For simple row ops, I’d use `csv`. For analysis, `pandas`. For Excel formatting, `openpyxl`.”
* “For text extraction from PDFs, I’d try `pypdf`, but if it fails, I’d fall back to OCR.”

---