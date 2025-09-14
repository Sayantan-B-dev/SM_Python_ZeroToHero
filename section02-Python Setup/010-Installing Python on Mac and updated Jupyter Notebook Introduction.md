# 010-Installing Python on Mac and updated Jupyter Notebook Introduction


### Installing Python on Mac

1. **Check if Python is Already Installed**

   * Open **Terminal** and type:

     ```
     python3 --version
     ```
   * If a version is displayed, Python 3 is already installed.

2. **Download Python**

   * Go to [python.org/downloads](https://www.python.org/downloads/).
   * Download the latest stable version for macOS.

3. **Run Installer**

   * Open the downloaded `.pkg` file and follow installation instructions.

4. **Verify Installation**

   * Open Terminal and type:

     ```
     python3 --version
     ```

---

### Installing Jupyter Notebook

**Option 1: Using Anaconda (Recommended)**

1. Download **Anaconda** for Mac: [anaconda.com/download](https://www.anaconda.com/download).
2. Install by opening the downloaded `.pkg` file.
3. Launch **Anaconda Navigator** → Click **Launch** under **Jupyter Notebook**.

**Option 2: Using pip**

1. Open Terminal.
2. Install Jupyter Notebook:

   ```
   pip3 install notebook
   ```
3. Start Jupyter Notebook:

   ```
   jupyter notebook
   ```
4. The notebook will open in your default browser.

---

### Introduction to Jupyter Notebook

* **Interactive Coding Environment** – Run Python code cell by cell.
* **Cells**:

  * **Code Cells** – Execute Python commands.
  * **Markdown Cells** – Write formatted text, notes, and explanations.
* **Immediate Output** – Results appear directly below the code.
* **File Format** – Saved as `.ipynb`.
* **Export Options** – Can export as `.html`, `.pdf`, or `.py` scripts.

---

### Basic Operations

* **Create New Notebook** → Click **New → Python 3**.
* **Run a Cell** → **Shift+Enter**.
* **Insert Cell**:

  * `Esc + A` → Above
  * `Esc + B` → Below
* **Delete Cell** → `Esc + D + D`
* **Change Cell Type**:

  * `M` → Markdown
  * `Y` → Code

---

**Advantages of Jupyter Notebook**

* Ideal for learning, prototyping, and experimenting.
* Widely used in **Data Science, AI, and Machine Learning**.
* Combines **code, output, and documentation** in one interactive environment.
