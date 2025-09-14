# 140-Introduction to PDFs and Spreadsheets with Python

# 📊 Working with Spreadsheets in Python

Spreadsheets usually = **Excel (.xlsx)** or **OpenDocument (.ods)**.
In Python, the main libraries are:

* **`openpyxl`** → best for `.xlsx` (Excel 2010+)
* **`pandas`** → for data analysis, can read/write Excel/CSV easily
* **`odfpy`** → for `.ods` (LibreOffice / OpenOffice)

---

## 🔹 1. Install

```bash
pip install openpyxl pandas odfpy
```

---

## 🔹 2. Create & Write Excel (`openpyxl`)

```python
from openpyxl import Workbook

# Create workbook & sheet
wb = Workbook()
ws = wb.active
ws.title = "Report"

# Write data
ws["A1"] = "Name"
ws["B1"] = "Score"
ws.append(["Alice", 95])
ws.append(["Bob", 88])

# Save
wb.save("report.xlsx")
```

---

## 🔹 3. Read Excel (`openpyxl`)

```python
from openpyxl import load_workbook

wb = load_workbook("report.xlsx")
ws = wb["Report"]

for row in ws.iter_rows(values_only=True):
    print(row)
```

---

## 🔹 4. Using Pandas (easiest for data)

```python
import pandas as pd

# Write
df = pd.DataFrame({
    "Name": ["Alice", "Bob"],
    "Score": [95, 88]
})
df.to_excel("scores.xlsx", index=False)

# Read
df2 = pd.read_excel("scores.xlsx")
print(df2)
```

👉 Use **pandas** when you want **dataframes, analysis, and charts**.
Use **openpyxl** when you want **fine control** (cell formatting, formulas, styles).

---

## 🔹 5. OpenDocument (.ods) with odfpy

```python
from odf.opendocument import OpenDocumentSpreadsheet
from odf.table import Table, TableRow, TableCell
from odf.text import P

doc = OpenDocumentSpreadsheet()
table = Table(name="Sheet1")

tr = TableRow()
tc1 = TableCell(); tc1.addElement(P(text="Name"))
tc2 = TableCell(); tc2.addElement(P(text="Score"))
tr.addElement(tc1); tr.addElement(tc2)
table.addElement(tr)

doc.spreadsheet.addElement(table)
doc.save("example.ods")
```

---

# 📑 Working with PDFs in Python

PDFs are **page-based documents**.
Main libraries:

* **`reportlab`** → create PDFs from scratch
* **`PyPDF2`** (or `pypdf`) → merge, split, rotate, extract text
* **`pandas + reportlab`** → export dataframes as styled PDFs

---

## 🔹 1. Install

```bash
pip install reportlab pypdf
```

---

## 🔹 2. Create PDF with ReportLab

```python
from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas

# Create PDF
c = canvas.Canvas("hello.pdf", pagesize=A4)
c.drawString(100, 750, "Hello, PDF World!")
c.save()
```

---

## 🔹 3. Create Table PDF with Platypus

```python
from reportlab.platypus import SimpleDocTemplate, Table, TableStyle
from reportlab.lib import colors

doc = SimpleDocTemplate("table.pdf")
data = [["Name", "Score"], ["Alice", 95], ["Bob", 88]]

table = Table(data)
table.setStyle(TableStyle([
    ("BACKGROUND", (0,0), (-1,0), colors.grey),
    ("TEXTCOLOR", (0,0), (-1,0), colors.whitesmoke),
    ("ALIGN", (0,0), (-1,-1), "CENTER"),
    ("GRID", (0,0), (-1,-1), 1, colors.black)
]))

doc.build([table])
```

---

## 🔹 4. Manipulate Existing PDFs (`pypdf`)

```python
from pypdf import PdfReader, PdfWriter

# Read pages
reader = PdfReader("hello.pdf")
print(len(reader.pages))
print(reader.pages[0].extract_text())

# Merge PDFs
writer = PdfWriter()
for f in ["file1.pdf", "file2.pdf"]:
    pdf = PdfReader(f)
    for page in pdf.pages:
        writer.add_page(page)

with open("merged.pdf", "wb") as out:
    writer.write(out)
```

---

# ✅ Takeaways

* **Excel** → use `openpyxl` for full control, `pandas` for data work.
* **ODS** → use `odfpy`.
* **PDF** → use `reportlab` to create, `pypdf` to manipulate.
* Workflows:

  * Generate reports (Excel/CSV → PDF)
  * Merge/split/extract PDFs
  * Export styled tables from Python into documents

---