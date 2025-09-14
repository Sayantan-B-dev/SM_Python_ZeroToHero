# 009-Installing Python on Windows and updated Jupyter Notebook Introduction


### Installing Python on Windows

1. **Download Python**

   * Go to [python.org/downloads](https://www.python.org/downloads/).
   * Choose the latest stable version for Windows.

2. **Run Installer**

   * Check **“Add Python to PATH”** at the bottom.
   * Click **Install Now**.

3. **Verify Installation**

   * Open **Command Prompt** and type:

     ```
     python --version
     ```
   * It should display the installed Python version.

---

### Installing Jupyter Notebook

**Option 1: Using Anaconda (Recommended for Beginners)**

1. Download **Anaconda**: [anaconda.com/download](https://www.anaconda.com/download).
2. Install and launch **Anaconda Navigator**.
3. Click **Launch** under **Jupyter Notebook**.

**Option 2: Using pip**

1. Open Command Prompt.
2. Install Jupyter:

   ```
   pip install notebook
   ```
3. Start Jupyter Notebook:

   ```
   jupyter notebook
   ```
4. Jupyter will open in your default browser.

---

### Introduction to Jupyter Notebook

* **Interactive Environment** – Run Python code cell by cell.
* **Cells** – Two main types:

  * **Code Cells**: Execute Python code.
  * **Markdown Cells**: Add formatted text, notes, or instructions.
* **Immediate Output** – See results below each cell instantly.
* **Saving Work** – Files are saved as `.ipynb`.
* **Export Options** – Export notebooks as `.html`, `.pdf`, or Python scripts (`.py`).

---

### Basic Operations in Jupyter Notebook

* **Create a New Notebook:** Click **New → Python 3**.
* **Run a Cell:** Press **Shift+Enter**.
* **Insert Cell Above/Below:**

  * `Esc + A` → Above
  * `Esc + B` → Below
* **Delete Cell:** `Esc + D + D`
* **Change Cell Type:**

  * `M` → Markdown
  * `Y` → Code

---

**Jupyter Notebook Advantages**

* Great for learning, experimentation, and data visualization.
* Widely used in **Data Science, Machine Learning, and AI**.
* Combines code, output, and documentation in one interactive file.
