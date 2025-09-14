# 132-Python Web Scraping - Book Examples Part Two

## **1. Import Libraries**

```python
import requests
from bs4 import BeautifulSoup
import csv
from urllib.parse import urljoin
import time
```

---

## **2. Setup Base URL and Headers**

```python
base_url = "http://books.toscrape.com/catalogue/page-1.html"
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}
```

---

## **3. Create CSV to Store Data**

```python
with open("books.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["Title", "Price", "Availability", "Rating", "Image_URL"])
```

---

## **4. Function to Extract Book Info from a Page**

```python
def scrape_books(url):
    response = requests.get(url, headers=headers)
    soup = BeautifulSoup(response.text, 'lxml')
    
    books = soup.select("article.product_pod")  # Each book card
    
    data = []
    for book in books:
        # Title
        title = book.h3.a['title']
        
        # Price
        price = book.select_one(".price_color").text
        
        # Availability
        availability = book.select_one(".availability").text.strip()
        
        # Rating
        rating_class = book.p['class']
        rating = rating_class[1]  # e.g., "One", "Two", "Three", etc.
        
        # Image URL
        img_tag = book.find("img")
        img_url = urljoin("http://books.toscrape.com/", img_tag['src'])
        
        data.append([title, price, availability, rating, img_url])
        
    return data
```

---

## **5. Function to Loop Through All Pages**

```python
def scrape_all_pages():
    page_num = 1
    while True:
        url = f"http://books.toscrape.com/catalogue/page-{page_num}.html"
        response = requests.get(url, headers=headers)
        if response.status_code != 200:
            break  # No more pages
        
        books_data = scrape_books(url)
        
        # Write to CSV
        with open("books.csv", "a", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerows(books_data)
        
        print(f"Page {page_num} done, {len(books_data)} books scraped")
        page_num += 1
        time.sleep(1)  # polite delay
```

---

## **6. Run the Scraper**

```python
scrape_all_pages()
print("Scraping completed!")
```

---

## **7. Optional: Download Book Images**

```python
import os

os.makedirs("book_images", exist_ok=True)

with open("books.csv", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for i, row in enumerate(reader):
        img_url = row['Image_URL']
        img_res = requests.get(img_url, headers=headers)
        with open(f"book_images/book_{i+1}.jpg", "wb") as img_file:
            img_file.write(img_res.content)
```

---

## **8. Key Notes**

1. **Pagination**: Increment page number until a non-200 response is received.
2. **Selecting elements**:

   * `article.product_pod` → Each book card
   * `.price_color` → Book price
   * `.availability` → Stock info
   * `p[class]` → Rating stored in class name
3. **Images**: Use `urljoin()` to convert relative URLs to full URLs.
4. **Politeness**: `time.sleep(1)` avoids overloading the server.
5. **Saving**: CSV for text data, separate folder for images.

---

This puts **all the concepts together**: requests, BeautifulSoup, CSS selectors, relative URLs, looping, pagination, downloading images, CSV storage, and polite scraping.

---