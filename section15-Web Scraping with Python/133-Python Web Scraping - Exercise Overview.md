# 133-Python Web Scraping - Exercise Overview

## **1. Import Libraries**

```python
import requests
from bs4 import BeautifulSoup
import csv
import time
from urllib.parse import urljoin
```

---

## **2. Setup Base URL and Headers**

```python
base_url = "https://quotes.toscrape.com/page/1/"
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}
```

---

## **3. Create CSV File**

```python
with open("quotes.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["Quote", "Author", "Tags"])
```

---

## **4. Function to Scrape Quotes from a Single Page**

```python
def scrape_quotes_page(url):
    response = requests.get(url, headers=headers)
    soup = BeautifulSoup(response.text, "lxml")
    
    quotes_data = []
    
    quotes = soup.select("div.quote")  # Each quote block
    for quote in quotes:
        text = quote.find("span", class_="text").get_text()
        author = quote.find("small", class_="author").get_text()
        tags = [tag.get_text() for tag in quote.select("div.tags a.tag")]
        
        quotes_data.append([text, author, ", ".join(tags)])
        
    return quotes_data
```

---

## **5. Function to Loop Through All Pages**

```python
def scrape_all_quotes():
    page_num = 1
    while True:
        url = f"https://quotes.toscrape.com/page/{page_num}/"
        response = requests.get(url, headers=headers)
        
        if response.status_code != 200:
            break  # No more pages
        
        page_data = scrape_quotes_page(url)
        
        # Save to CSV
        with open("quotes.csv", "a", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerows(page_data)
        
        print(f"Page {page_num} scraped, {len(page_data)} quotes")
        page_num += 1
        time.sleep(1)  # polite delay
```

---

## **6. Run the Scraper**

```python
scrape_all_quotes()
print("All quotes scraped successfully!")
```

---

## **7. Optional: Scraping Author Details**

* Each quote has a link to author page (`<a href="/author/...">`).
* You can fetch it using:

```python
author_link = quote.find("a")["href"]
author_url = urljoin("https://quotes.toscrape.com", author_link)
author_page = requests.get(author_url, headers=headers)
author_soup = BeautifulSoup(author_page.text, 'lxml')
dob = author_soup.find("span", class_="author-born-date").text
bio = author_soup.find("div", class_="author-description").text.strip()
```

* This allows **detailed author info scraping**.

---

## **8. Notes and Best Practices**

1. **Pagination**: Stop when response status code is not 200 or “No quotes found”.
2. **Polite scraping**: Always add delays (`time.sleep(1)`) to avoid overloading server.
3. **CSS selectors**:

   * `div.quote` → Each quote container
   * `span.text` → Quote text
   * `small.author` → Author name
   * `div.tags a.tag` → Tags of the quote
4. **Saving data**: CSV works well for text-based data.
5. **Relative URLs**: Use `urljoin` to make full URLs for author pages.

---

This example **practices everything**: requests, BeautifulSoup, CSS selectors, pagination, loops, CSV storage, relative URLs, optional nested scraping.

---