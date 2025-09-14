# 131-Python Web Scraping - Book Examples Part One

# **Web Scraping with Python – Complete Guide**

---

## **1. Introduction**

* **Web scraping**: Extracting data from websites automatically.
* **Use cases**: Price comparison, research, collecting articles, scraping tables, images, etc.
* **Ethics & Legality**:

  * Check `robots.txt` (`https://website.com/robots.txt`) to see scraping rules.
  * Don’t overload servers; use delays.
  * Respect copyright.

---

## **2. Tools & Libraries**

| Library         | Purpose                                                |
| --------------- | ------------------------------------------------------ |
| `requests`      | Send HTTP requests (GET/POST)                          |
| `BeautifulSoup` | Parse HTML and XML                                     |
| `lxml`          | Fast parser for BeautifulSoup                          |
| `Selenium`      | Handle JavaScript-heavy pages (dynamic content)        |
| `pandas`        | Store and manipulate scraped data (tables)             |
| `re`            | Regular expressions for text parsing                   |
| `time`          | Add delays between requests                            |
| `urllib.parse`  | Build or join URLs                                     |
| `os/shutil`     | Manage files/folders (save images, create directories) |

---

## **3. Fetching Web Pages**

### **Using `requests`**

```python
import requests

url = "https://example.com"
headers = {
    "User-Agent": "Mozilla/5.0 ..."
}

response = requests.get(url, headers=headers)
html = response.text
```

* **Headers**: Avoid blocking by servers.
* **Status check**:

```python
if response.status_code == 200:
    print("Success!")
else:
    print("Failed:", response.status_code)
```

---

### **Dynamic Pages – Selenium**

```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("https://example.com")
html = driver.page_source
driver.quit()
```

* Needed for pages that **load content via JavaScript**.
* Can **click buttons, scroll, fill forms**.

---

## **4. Parsing HTML with BeautifulSoup**

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, 'lxml')
```

### **Common Methods**

| Method                      | Purpose                          |
| --------------------------- | -------------------------------- |
| `soup.find(tag)`            | First occurrence of tag          |
| `soup.find_all(tag)`        | All occurrences of tag           |
| `soup.select(css_selector)` | Elements via CSS selectors       |
| `tag.get_text()`            | Extract text                     |
| `tag['attribute']`          | Access attributes like href, src |
| `tag.get('attribute')`      | Safe attribute access            |

---

### **Example: Scraping Paragraphs**

```python
paragraphs = soup.find_all('p')
for p in paragraphs:
    print(p.get_text().strip())
```

---

### **Example: Scraping Links**

```python
links = soup.find_all('a')
for a in links:
    print(a.get('href'))
```

---

### **Example: Scraping Tables with Pandas**

```python
import pandas as pd

tables = pd.read_html("https://en.wikipedia.org/wiki/List_of_countries_by_population")
df = tables[0]  # first table
print(df.head())
```

---

## **5. Handling Images**

* **Select images**:

```python
images = soup.select('.mw-file-element')  # Wikipedia class
```

* **Extract URLs**:

```python
from urllib.parse import urljoin

img_urls = []
for img in images:
    src = img.get('src')
    if src:
        img_urls.append(urljoin("https:", src))
```

* **Download images**:

```python
import requests

for i, url in enumerate(img_urls[:5]):  # first 5 images
    img_res = requests.get(url, headers=headers)
    with open(f'image_{i}.jpg', 'wb') as f:
        f.write(img_res.content)
```

---

## **6. Handling Relative URLs**

```python
from urllib.parse import urljoin

full_url = urljoin("https://example.com", "/path/image.jpg")
```

---

## **7. Using Regular Expressions**

```python
import re

text = "Call us at 123-456-7890"
pattern = r"\d{3}-\d{3}-\d{4}"
matches = re.findall(pattern, text)
print(matches)  # ['123-456-7890']
```

* Useful for **phone numbers, emails, codes**.

---

## **8. Pagination & Looping Through Pages**

```python
base_url = "https://example.com/page="
for page in range(1, 6):
    url = base_url + str(page)
    res = requests.get(url, headers=headers)
    soup = BeautifulSoup(res.text, 'lxml')
    # Extract data
```

---

## **9. Handling Exceptions**

```python
try:
    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()
except requests.exceptions.RequestException as e:
    print("Error:", e)
```

* **Timeout** → Avoid hanging requests
* **raise\_for\_status()** → Catch HTTP errors

---

## **10. Respectful Scraping**

* **Delays between requests**:

```python
import time
time.sleep(2)  # wait 2 seconds
```

* **Check robots.txt**:

```python
robots_url = "https://example.com/robots.txt"
r = requests.get(robots_url)
print(r.text)
```

* **Avoid scraping too fast**, avoid overloading server.

---

## **11. Saving Data**

### **Save to CSV**

```python
import csv

data = [["Name", "Link"], ["Example", "https://example.com"]]
with open("data.csv", "w", newline="", encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerows(data)
```

### **Save to JSON**

```python
import json

data = {"name": "Example", "link": "https://example.com"}
with open("data.json", "w", encoding='utf-8') as f:
    json.dump(data, f, indent=4)
```

---

## **12. Advanced Tips**

1. **JavaScript-rendered content** → Use Selenium or Playwright.
2. **Headers & cookies** → Use `requests` session to maintain state.

```python
session = requests.Session()
session.headers.update(headers)
response = session.get(url)
```

3. **Proxy & IP rotation** → Avoid IP blocking for heavy scraping.
4. **Captcha handling** → Sometimes requires manual solving or APIs.
5. **Scraping Wikipedia / stable pages** → Use **API** instead of HTML when available.

   * Example: `https://en.wikipedia.org/w/api.php?action=query&titles=Jonas_Salk&prop=extracts&format=json`

---

## **13. Workflow Summary**

1. Identify the **website and data you want**.
2. Inspect elements using **browser DevTools** (`F12`).
3. Decide **static HTML vs dynamic JS**.
4. Use `requests` or `Selenium` to fetch pages.
5. Parse HTML with **BeautifulSoup**.
6. Select elements using **tags, classes, ids, CSS selectors**.
7. Extract text, attributes (`href`, `src`).
8. Handle relative URLs with `urljoin`.
9. Download files/images if needed (`wb` mode).
10. Clean and save data (`CSV`, `JSON`).
11. Respect website rules (`robots.txt`) and add delays.

---
