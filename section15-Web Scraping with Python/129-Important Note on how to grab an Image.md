# 129-Important Note on how to grab an Image

## **1. Background**

* Previously, images on Wikipedia were accessed using the class `.thumbimage`.
* Wikipedia **updated its HTML/CSS layout**, so that class no longer works.
* The new class for images is:

```
.mw-file-element
```

* This class is **used for the `<img>` element wrapper** that contains the actual image.

---

## **2. Fetching a Wikipedia Page**

```python
import requests
from bs4 import BeautifulSoup

url = "https://en.wikipedia.org/wiki/Computer"
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}

response = requests.get(url, headers=headers)
soup = BeautifulSoup(response.text, 'lxml')
```

* `requests.get()` fetches the HTML content.
* `BeautifulSoup()` parses the HTML for scraping.

---

## **3. Selecting Image Elements**

```python
# Grab all images with the updated class
image_info = soup.select(".mw-file-element")
```

* `.select(".mw-file-element")` → Finds **all elements with class `mw-file-element`**.
* Returns a **list of Tag objects**, because there are usually **multiple images** on a Wikipedia page.

---

## **4. Selecting the Correct Image**

```python
# Example: choose the 2nd image
computer = image_info[1]  # index 1 for the second image
```

* Lists in Python are **zero-indexed**.
* `image_info[0]` → first image, `image_info[1]` → second, and so on.
* Inspect the page using browser developer tools (`F12`) to confirm **which index corresponds to the desired image**.

---

## **5. Extracting Image URL**

* Wikipedia images are usually inside `<img>` tag as the `src` attribute.

```python
# Get the <img> tag inside the wrapper
img_tag = computer.find('img')

# Get the image URL
img_url = img_tag['src']
print(img_url)
```

* The URL might be **relative**, starting with `//upload.wikimedia.org/...`.
* To make it a full URL:

```python
full_url = "https:" + img_url
print(full_url)
```

---

## **6. Downloading the Image**

```python
img_data = requests.get(full_url).content

# Save to local file
with open("computer_image.jpg", "wb") as f:
    f.write(img_data)
```

* `requests.get(full_url).content` → Fetches the **binary image data**.
* `"wb"` → Write in **binary mode**.

---

## **7. Important Notes**

1. **Multiple images:** `.mw-file-element` appears many times. Always **check the correct index**.
2. **Inspect the page:** Right-click → Inspect → find the image you want → check its **position in HTML**.
3. **Full URL:** Always prepend `https:` if URL starts with `//`.
4. **Alt text:** You can also grab the alt text:

```python
alt_text = img_tag.get('alt')
print(alt_text)
```

5. **Dynamic content:** Some images might be **lazy-loaded**, in which case the actual URL could be in `data-src` instead of `src`.

---

## **8. Complete Example**

```python
import requests
from bs4 import BeautifulSoup

url = "https://en.wikipedia.org/wiki/Computer"
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36"
}

res = requests.get(url, headers=headers)
soup = BeautifulSoup(res.text, 'lxml')

# Grab all image elements
image_info = soup.select(".mw-file-element")

# Select the second image
computer = image_info[1]

# Get <img> tag
img_tag = computer.find('img')

# Complete URL
img_url = "https:" + img_tag['src']

# Download image
img_data = requests.get(img_url).content
with open("computer_image.jpg", "wb") as f:
    f.write(img_data)

print("Image saved successfully!")
```

---

## **9. Summary**

| Step                  | Method/Function                               |
| --------------------- | --------------------------------------------- |
| Fetch page            | `requests.get()`                              |
| Parse HTML            | `BeautifulSoup(html, 'lxml')`                 |
| Select image elements | `soup.select(".mw-file-element")`             |
| Choose specific image | `image_info[index]`                           |
| Get `<img>` tag       | `.find('img')`                                |
| Extract URL           | `img_tag['src']`                              |
| Download & save image | `requests.get(url).content + open(..., "wb")` |

---