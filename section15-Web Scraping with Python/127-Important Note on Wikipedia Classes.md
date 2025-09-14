# 127-Important Note on Wikipedia Classes


## **1. Changes in Wikipedia’s Table of Contents Classes**

* **Old class:** `.toctext`
* **New class:** `.vector-toc-text`

This affects any scraping code that uses `soup.select(".toctext")` or `soup.find_all(class_="toctext")`.

---

## **2. Updated Example**

### **Old Code (no longer works)**

```python
for item in soup.select(".toctext"):
    print(item.text)
```

### **New Code (works with updated Wikipedia)**

```python
for item in soup.select(".vector-toc-text"):
    print(item.text)
```

* `.select()` → CSS selector
* `.text` → extracts the visible text inside the element

---

## **3. Notes for Web Scraping Wikipedia**

1. Wikipedia often **updates its HTML/CSS layout**, so class names may change.
2. Always **inspect the page** using browser developer tools to find current classes or ids.
3. Use **robust selectors** when possible:

   * Prefer `id`s if stable
   * Avoid relying solely on classes that may change
4. Example: Scraping Table of Contents reliably:

```python
toc_items = soup.select("#toc .vector-toc-text")  # #toc is the TOC div
for item in toc_items:
    print(item.text)
```

* `#toc` → id of the TOC container
* `.vector-toc-text` → text of each TOC entry

---

## **4. Takeaway**

* Always **update CSS selectors** when Wikipedia changes layout.
* Inspect elements using **right-click → Inspect** in your browser.
* Use **combination of ids and classes** for more stable scraping.

---