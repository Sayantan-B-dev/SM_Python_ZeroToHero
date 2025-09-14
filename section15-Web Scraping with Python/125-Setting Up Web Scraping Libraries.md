# 125-Setting Up Web Scraping Libraries

## **1. What is pip?**

* `pip` is the **Python package installer**.
* Allows you to **install, upgrade, and uninstall Python libraries**.
* Comes pre-installed with Python ≥ 3.4.

---

## **2. Basic pip Commands**

| Command                              | Purpose                 |
| ------------------------------------ | ----------------------- |
| `pip install package_name`           | Install a package       |
| `pip install --upgrade package_name` | Upgrade package         |
| `pip uninstall package_name`         | Remove a package        |
| `pip list`                           | List installed packages |
| `pip show package_name`              | Show package details    |

---

## **3. Installing Packages for Web Scraping**

* **Requests** → To send HTTP requests and get webpage content.
* **BeautifulSoup4 (bs4)** → To parse HTML content.
* **lxml** → High-performance HTML/XML parser.

### **Install via pip**

```bash
pip install requests
pip install beautifulsoup4
pip install lxml
```

> Note: For `bs4`, the actual package name is `beautifulsoup4`.

---

## **4. Using Anaconda Prompt**

1. Open **Anaconda Prompt** (Windows) or terminal (Mac/Linux).
2. Activate your environment (if using virtual environment):

```bash
conda activate myenv
```

3. Install packages using pip:

```bash
pip install requests beautifulsoup4 lxml
```

4. Verify installation:

```bash
pip list
```

You should see:

```
beautifulsoup4   4.x.x
lxml             4.x.x
requests         2.x.x
```

---

## **5. Optional: Using conda instead of pip**

* If you prefer conda packages:

```bash
conda install requests
conda install beautifulsoup4
conda install lxml
```

---

## **6. Quick Python Test**

```python
import requests
from bs4 import BeautifulSoup

url = 'https://www.example.com'
response = requests.get(url)
soup = BeautifulSoup(response.text, 'lxml')
print(soup.title.text)
```

* If no errors occur, packages are installed correctly.

---