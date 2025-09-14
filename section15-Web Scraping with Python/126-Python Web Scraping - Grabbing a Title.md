# 126-Python Web Scraping - Grabbing a Title

## **1. Import Required Libraries**

```python
import requests
from bs4 import BeautifulSoup
```

---

## **2. Fetch a Web Page Using `requests`**

```python
url = 'https://www.example.com'
response = requests.get(url)

# Check status
if response.status_code == 200:
    html_content = response.text
else:
    print("Failed to retrieve the webpage")
```

* `requests.get(url)` → sends HTTP GET request.
* `response.text` → contains HTML content of the page.

---

## **3. Parse HTML with BeautifulSoup**

```python
soup = BeautifulSoup(html_content, 'lxml')
```

* `html.parser` → Python built-in parser (slower)
* `lxml` → faster, recommended for large pages
* `html5lib` → very lenient parser

---

## **4. Selecting Elements**

### **a) By Tag Name**

```python
# Find first <h1> tag
h1_tag = soup.find('h1')
print(h1_tag.text)  # Extract text
```

* `.find()` → first occurrence
* `.find_all()` → all occurrences

```python
all_paragraphs = soup.find_all('p')
for p in all_paragraphs:
    print(p.text)
```

---

### **b) By Class Name**

```python
# Example: <p class="content">
paragraph = soup.find('p', class_='content')
print(paragraph.text)
```

* For multiple elements:

```python
paragraphs = soup.find_all('p', class_='content')
for p in paragraphs:
    print(p.text)
```

---

### **c) By ID**

```python
# Example: <div id="main">
main_div = soup.find('div', id='main')
print(main_div.text)
```

---

### **d) Using CSS Selectors**

```python
# Select elements using CSS selectors
links = soup.select('a')  # all <a> tags
for link in links:
    print(link.get('href'))  # get href attribute
```

* `soup.select('.class_name')` → select by class
* `soup.select('#id_name')` → select by id

---

## **5. Getting Attributes**

```python
link_tag = soup.find('a')
print(link_tag['href'])  # access href attribute
print(link_tag.get('title'))  # access optional attribute safely
```

---

## **6. Complete Example**

```python
import requests
from bs4 import BeautifulSoup

url = 'https://www.example.com'
response = requests.get(url)

soup = BeautifulSoup(response.text, 'lxml')

# Extract page title
print("Page Title:", soup.title.text)

# Extract all paragraph texts
for p in soup.find_all('p'):
    print(p.text)

# Extract all links
for a in soup.find_all('a'):
    print(a.get('href'))
```

---

### **Key Points**

1. **`.text`** → get text inside HTML tag.
2. **`.find()`** → first element, **`.find_all()`** → list of elements.
3. **`.get('attribute')`** → get attribute safely.
4. Use **`lxml` parser** for better performance.
5. Combine **class/id selectors or CSS selectors** for precise scraping.

---