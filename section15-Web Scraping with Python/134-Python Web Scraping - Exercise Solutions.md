# 134-Python Web Scraping - Exercise Solutions


# **Final Takeaways – Web Scraping with Python**

---

## **1. Core Skills**

### **a) HTTP Requests**

* Use `requests` to fetch web pages (`GET` and `POST`).
* Add **headers** to mimic a browser (`User-Agent`).
* Check **status codes**: `200` → success, `404` → not found.
* Use `timeout` and `raise_for_status()` to handle errors.

---

### **b) Parsing HTML**

* Use `BeautifulSoup` to parse HTML (`lxml` parser is fast).
* Understand **DOM structure**:

  * Tags (`<div>`, `<p>`, `<a>`), classes, ids.
  * Nested elements.
* Methods:

  * `find()`, `find_all()`
  * `select()` (CSS selectors)
  * `.get_text()` for text
  * `.get('attribute')` or `tag['attribute']` for links/images.

---

### **c) Handling URLs**

* Relative vs absolute URLs: Use `urljoin` to get full URLs.
* Scraping images/files requires converting relative paths.

---

### **d) Looping and Pagination**

* Many sites have multiple pages: increment page numbers or follow `Next` links.
* Stop when:

  * HTTP status code != 200
  * “No content found” or end of pagination

---

### **e) Downloading Files**

* Use `requests.get(url).content` for images/files.
* Save using `wb` mode.
* Optional: create folders with `os.makedirs()`.

---

### **f) Data Storage**

* CSV for structured text data.
* JSON for hierarchical data.
* Optional: databases like SQLite for large-scale scraping.

---

### **g) Handling Dynamic Pages**

* Use `Selenium` or `Playwright` for JavaScript-rendered content.
* Simulate scrolling, button clicks, or form submissions.

---

### **h) Best Practices**

* Respect `robots.txt`.
* Add **delays** (`time.sleep()`) to avoid server overload.
* Handle **exceptions** (`try-except`) for network issues.
* Avoid scraping sensitive/private data.

---

### **i) Optional Advanced Skills**

* Use **regex** for extracting patterns (phone numbers, emails, codes).
* Rotate **proxies and user-agents** for large-scale scraping.
* Scrape **APIs** when available (preferred over HTML scraping).

---

## **2. Common Interview Questions**

### **Conceptual**

1. What is web scraping? How is it different from API usage?
2. How do you handle pagination in scraping?
3. How do you scrape dynamic JavaScript content?
4. How do you handle errors like 404, timeouts, or blocked requests?
5. Explain relative vs absolute URLs and how to handle them.
6. How do you avoid being blocked while scraping?

### **Python Specific**

1. Difference between `find()` and `select()` in BeautifulSoup.
2. How to extract text and attributes from tags.
3. How to download and save images/files in Python.
4. How to use `urljoin` and why it’s needed.
5. How to loop through multiple pages and save results.
6. How to scrape tables using Pandas (`read_html`).

### **Problem Solving / Practical**

1. Scrape all quotes from `quotes.toscrape.com` including author info.
2. Scrape all books from `books.toscrape.com` including title, price, rating, image.
3. Download all images from a webpage and save in a folder.
4. Extract emails or phone numbers from a webpage using regex.
5. Handle a site that requires login before scraping.

---

## **3. Key Takeaways**

* Always **inspect the HTML structure** before coding.
* Use **polite scraping techniques**: delays, headers, respecting robots.txt.
* Start **small**, then scale to pagination and multiple pages.
* Store data in **CSV, JSON, or databases** for analysis.
* Be prepared for **dynamic content** and **website changes** (HTML structure may update).

---
