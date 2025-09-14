# 128-Python Web Scraping - Grabbing a Class

## **1. Importing Libraries**

```python
import requests
from bs4 import BeautifulSoup
```

* `requests` → Used to **send HTTP requests** to a webpage and get its HTML content.
* `BeautifulSoup` → Used to **parse HTML content** and extract elements.

---

## **2. Setting Headers**

```python
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}
```

* Websites sometimes **block automated requests**.
* Setting a **User-Agent header** makes your request appear as a normal browser visit.

---

## **3. Sending a GET Request**

```python
res2 = requests.get("https://en.wikipedia.org/wiki/Jonas_Salk", headers=headers)
```

* `requests.get()` → Sends a GET request to the URL.
* `res2.text` → The **HTML content** of the page as a string.

---

## **4. Parsing HTML with BeautifulSoup**

```python
soup = BeautifulSoup(res2.text, 'lxml')
```

* `BeautifulSoup(html, parser)` → Creates a **soup object** to navigate the HTML.
* `'lxml'` → Fast and robust parser.

---

## **5. Extracting the Page Title**

```python
title = soup.find('h1').text
```

* `soup.find('h1')` → Finds the **first `<h1>` tag** (Wikipedia uses `<h1>` for the page title).
* `.text` → Extracts **text inside the tag** (without HTML tags).

**Example Output:**

```
Jonas Salk
```

---

## **6. Extracting All Paragraphs**

```python
paragraphs = soup.select('p')
```

* `soup.select('p')` → Selects **all `<p>` tags** (paragraphs).
* Returns a **list of tag objects**.

---

## **7. Looping Through Paragraphs**

```python
text = ""
for p in paragraphs:
    content = p.get_text().strip()  # get text and remove whitespace
    if content:                     # skip empty paragraphs
        text += content + "\n"      # add newline after each paragraph
```

* `p.get_text()` → Gets the text inside the paragraph, ignoring HTML tags.
* `.strip()` → Removes **leading/trailing whitespace**.
* `if content:` → Skips empty paragraphs.
* `text += content + "\n"` → Adds paragraph text to the **final text string**, separated by newlines.

---

## **8. Displaying Output**

```python
print(title)
print(text[:100])
```

* `print(title)` → Shows the page title.
* `print(text[:100])` → Shows **first 100 characters** of the page content.
* You can change `100` to `500` or `all` to see more.

---

## **9. Summary of Soup Methods Used**

| Method/Property      | Purpose                                     |
| -------------------- | ------------------------------------------- |
| `soup.find(tag)`     | Finds the **first occurrence** of the tag   |
| `soup.find_all(tag)` | Finds **all occurrences** of the tag        |
| `soup.select(css)`   | Finds elements using **CSS selectors**      |
| `tag.get_text()`     | Gets the **text inside an HTML element**    |
| `tag['attribute']`   | Access a specific **attribute** (like href) |
| `.strip()`           | Removes **leading/trailing whitespace**     |

---

### **10. Notes for Wikipedia Scraping**

1. Wikipedia pages often have `<p>` tags that are **empty or contain references** (`[1]`, `[2]`).
2. To skip references, you may need to **clean text using regex**.
3. Always set **User-Agent** to avoid being blocked.

---