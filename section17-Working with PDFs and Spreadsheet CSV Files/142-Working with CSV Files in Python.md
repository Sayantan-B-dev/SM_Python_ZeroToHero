# 142-Working with CSV Files in Python


# 📊 Working with CSV, Excel, and Google Sheets in Python

---

## 🔹 1. CSV with `pandas` (easiest & most powerful)

```python
import pandas as pd

# Read CSV
df = pd.read_csv("data.csv")

# Do some processing
df["Total"] = df["Price"] * df["Quantity"]

# Save back to CSV
df.to_csv("output.csv", index=False)
```

✅ Pros: Handles large data, automatic headers, type conversion.
❌ Cons: Overkill if you just need simple read/write.

---

## 🔹 2. CSV with `csv` module (built-in, lightweight)

```python
import csv

# Read CSV
with open("data.csv", encoding="utf-8") as f:
    reader = csv.reader(f)
    data = list(reader)    # reformats into a list of lists
    print(data)

# Write CSV
rows = [["Name", "Age"], ["Alice", 25], ["Bob", 30]]
with open("output.csv", mode="w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(rows)   # write multiple rows
```

👉 `csv.writer.writerow([...])` → writes one row
👉 `csv.writer.writerows([...])` → writes multiple rows

⚠️ Always use `newline=""` in `open()` to avoid blank lines in Windows.

---

## 🔹 3. Excel with `openpyxl`

(Full control of `.xlsx` spreadsheets)

```python
from openpyxl import Workbook, load_workbook

# Create new Excel
wb = Workbook()
ws = wb.active
ws.append(["Name", "Score"])
ws.append(["Alice", 90])
wb.save("example.xlsx")

# Read Excel
wb2 = load_workbook("example.xlsx")
ws2 = wb2.active
for row in ws2.iter_rows(values_only=True):
    print(row)
```

📍 Docs: [python-excel.org](https://www.python-excel.org/) (portal for Python & Excel libraries).

---

## 🔹 4. Google Sheets API with Python

(Use Google’s official client or `gspread` library)

### Install

```bash
pip install gspread oauth2client
```

### Example

```python
import gspread
from oauth2client.service_account import ServiceAccountCredentials

# Define scope
scope = ["https://spreadsheets.google.com/feeds",
         "https://www.googleapis.com/auth/drive"]

# Authenticate with service account
creds = ServiceAccountCredentials.from_json_keyfile_name("credentials.json", scope)
client = gspread.authorize(creds)

# Open Google Sheet by name
sheet = client.open("MySheet").sheet1

# Read data
data = sheet.get_all_values()
print(data)

# Write data
sheet.append_row(["Alice", 95])
```

👉 Requires you to:

1. Create a Google Cloud project
2. Enable Sheets API
3. Download `credentials.json` (service account key)
4. Share the sheet with that service account’s email

---

# ✅ Takeaways

* **CSV** →

  * Use `csv` module for simple row/column I/O
  * Use `pandas` for **analysis, transformations, large files**
* **Excel (`.xlsx`)** → use `openpyxl` (cell formatting, formulas, charts).
* **Google Sheets** → use `gspread` + Google API credentials.
* **General rule** → if you need **data manipulation**, go with **pandas**; if you need **formatting or external integration**, use **openpyxl / gspread**.

---