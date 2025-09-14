# 130-Python Web Scraping - Grabbing an Image

## **1. Importing Required Libraries**

```python
import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin
```

* `requests` → To **send HTTP requests** and get content.
* `BeautifulSoup` → To **parse HTML**.
* `urljoin` → To **create full URLs** from relative paths.

---

## **2. Setting Headers**

```python
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}
```

* Websites may **block automated requests**.
* A **User-Agent** makes your request appear as a browser.

---

## **3. Sending a Request and Parsing HTML**

```python
res2 = requests.get("https://en.wikipedia.org/wiki/Jonas_Salk", headers=headers)
soup = BeautifulSoup(res2.text, 'lxml')
```

* `requests.get()` → Fetches HTML of the Wikipedia page.
* `BeautifulSoup(html, 'lxml')` → Parses HTML for easy navigation.

---

## **4. Selecting Image Elements**

```python
images = soup.select('.mw-file-element')
```

* `.mw-file-element` → Current class for images on Wikipedia.
* Returns a **list of all image elements**.

---

## **5. Extracting Image URLs**

```python
srcs = []
for image in images:
    src = image.get('src')  # Get the 'src' attribute
    if src:
        src = urljoin("https:", src)  # Convert relative URL to full URL
    srcs.append(src)
```

* `image.get('src')` → Gets the **image source URL**.
* Wikipedia often uses URLs starting with `//`, which is relative to protocol.
* `urljoin("https:", src)` → Converts `//upload.wikimedia.org/...` → `https://upload.wikimedia.org/...`
* All URLs are stored in the list `srcs`.

---

## **6. Downloading the First Image**

```python
img_res = requests.get(srcs[0], headers=headers)
```

* `srcs[0]` → First image URL in the list.
* `requests.get(..., headers=headers)` → Fetches **image content in binary**.

---

## **7. Saving the Image**

```python
f = open('E://first_img.jpeg', 'wb')
f.write(img_res.content)
f.close()
```

* `'wb'` → Write in **binary mode**, required for images.
* `img_res.content` → Contains the **binary image data**.
* Saves the image locally at `E://first_img.jpeg`.

---

## **8. Optional Improvements**

1. Use a **with statement** to automatically close the file:

```python
with open('E://first_img.jpeg', 'wb') as f:
    f.write(img_res.content)
```

2. Loop through **all images** to save multiple images:

```python
for i, src in enumerate(srcs[:5]):  # first 5 images
    img_res = requests.get(src, headers=headers)
    with open(f'E://img_{i}.jpeg', 'wb') as f:
        f.write(img_res.content)
```

3. Handle exceptions for **broken links**:

```python
try:
    img_res = requests.get(src, headers=headers)
    img_res.raise_for_status()
except requests.exceptions.RequestException as e:
    print("Failed to download:", src, e)
```

---

## **9. Summary of Key Points**

| Step           | Method / Function                    | Purpose                          |
| -------------- | ------------------------------------ | -------------------------------- |
| Select images  | `soup.select('.mw-file-element')`    | Get all image elements           |
| Get image src  | `image.get('src')`                   | Extract image URL                |
| Full URL       | `urljoin("https:", src)`             | Convert relative URL to absolute |
| Download image | `requests.get(url, headers=headers)` | Fetch image content              |
| Save image     | `open(..., 'wb')` + `f.write(...)`   | Write image to local file        |

---