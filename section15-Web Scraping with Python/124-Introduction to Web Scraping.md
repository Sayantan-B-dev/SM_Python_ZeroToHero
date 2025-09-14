# 124-Introduction to Web Scraping

## **1. HTML (HyperText Markup Language)**

* **Purpose:** Structure content on web pages.
* **Basics:** Uses **tags** to define elements.

### **Common Tags**

| Tag                         | Purpose                  | Example                                |
| --------------------------- | ------------------------ | -------------------------------------- |
| `<html>`                    | Root element             | `<html>...</html>`                     |
| `<head>`                    | Metadata, scripts, title | `<head><title>Page</title></head>`     |
| `<body>`                    | Main content             | `<body>Content</body>`                 |
| `<h1>`-`<h6>`               | Headings                 | `<h1>Main</h1>`                        |
| `<p>`                       | Paragraph                | `<p>Hello World</p>`                   |
| `<a>`                       | Link                     | `<a href="https://site.com">Click</a>` |
| `<img>`                     | Image                    | `<img src="img.jpg" alt="pic">`        |
| `<div>`                     | Division / container     | `<div class="container"></div>`        |
| `<span>`                    | Inline container         | `<span>Text</span>`                    |
| `<ul>` / `<ol>` / `<li>`    | Lists                    | `<ul><li>Item</li></ul>`               |
| `<table>` / `<tr>` / `<td>` | Table elements           | `<table><tr><td>1</td></tr></table>`   |

**Attributes:** Additional info for tags

* `id`, `class`, `src`, `href`, `alt`, `style`, etc.

**Example:**

```html
<p id="para1" class="text">Hello World</p>
```

---

## **2. CSS (Cascading Style Sheets)**

* **Purpose:** Styling HTML elements (color, font, layout).
* **Ways to use CSS:**

  1. **Inline:** `<p style="color:red">Text</p>`
  2. **Internal:** Inside `<style>` tag in `<head>`
  3. **External:** Link a `.css` file via `<link>`

### **Selectors and Examples**

| Selector | Example                      | Meaning                    |
| -------- | ---------------------------- | -------------------------- |
| `p`      | `p {color: blue;}`           | All `<p>` tags             |
| `.class` | `.text {font-size:16px;}`    | Elements with class="text" |
| `#id`    | `#para1 {font-weight:bold;}` | Element with id="para1"    |

**Example:**

```html
<p class="text" id="para1">Hello World</p>
<style>
  .text { color: green; font-size: 20px; }
</style>
```

---

## **3. JavaScript (JS)**

* **Purpose:** Add dynamic behavior to web pages (interaction, events, content changes).

### **Basics**

```html
<button onclick="sayHello()">Click Me</button>
<script>
  function sayHello() {
      alert("Hello World!");
  }
</script>
```

* **JS is often used to load dynamic content** (AJAX calls, user interaction).

### **Key Concepts for Scraping**

* HTML elements can be **static** → easy to scrape using BeautifulSoup.
* JS-generated content → may require **Selenium** or **requests + API** to get data.

---

## **4. HTML Structure and Web Scraping**

* When scraping, you usually extract content using **tags, classes, or ids**.
* Example with BeautifulSoup (Python):

```python
from bs4 import BeautifulSoup

html = """
<html>
  <body>
    <p class="text">Hello World</p>
    <a href="https://example.com">Link</a>
  </body>
</html>
"""

soup = BeautifulSoup(html, 'html.parser')

# Extract paragraph text
p_text = soup.find('p', class_='text').text
print(p_text)  # Hello World

# Extract link
link = soup.find('a')['href']
print(link)  # https://example.com
```

**Key takeaways:**

* **Tags:** `<p>`, `<a>`, `<div>` → identify content
* **Classes/IDs:** `.class` / `#id` → select content precisely
* **JS content:** Might need Selenium or parsing network requests

---

## **5. Summary**

| Technology | Purpose in Web Scraping                             |
| ---------- | --------------------------------------------------- |
| HTML       | Structure of web page (tags and attributes)         |
| CSS        | Styling → can help identify elements (classes, ids) |
| JavaScript | Dynamic content → may need Selenium to render       |

---
