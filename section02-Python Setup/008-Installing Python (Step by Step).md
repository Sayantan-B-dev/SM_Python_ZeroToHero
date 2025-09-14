# 008-Installing Python (Step by Step)


### Installing Jupyter Notebook

**Option 1: Install via Anaconda (Recommended)**

1. Download **Anaconda**: [anaconda.com/download](https://www.anaconda.com/download).
2. Run the installer and follow the steps (choose “Add to PATH” if available).
3. Once installed, open **Anaconda Navigator**.
4. From Navigator, click **Launch** under *Jupyter Notebook*.

**Option 2: Install via pip**

1. Make sure Python and pip are installed (`python --version`, `pip --version`).
2. Install Jupyter using:

   ```
   pip install notebook
   ```
3. Start Jupyter by running:

   ```
   jupyter notebook
   ```

---

### Starting Jupyter Notebook

* Open **Anaconda Navigator** → Launch Jupyter Notebook, OR
* Open **Command Prompt/Terminal** → type:

  ```
  jupyter notebook
  ```
* Your default browser will open Jupyter’s interface at `http://localhost:8888/tree`.

---

### Working with Jupyter Notebook

**1. Create a New Notebook**

* In the browser interface, click **New → Python 3 (ipykernel)**.
* This opens a new `.ipynb` file.

**2. Structure**

* Jupyter has **cells**:

  * **Code Cells** → For Python code execution.
  * **Markdown Cells** → For formatted text, notes, and explanations.

**3. Running Code**

* Write Python code in a cell.
* Press **Shift+Enter** to run the cell.
* Output appears just below the cell.

**4. Useful Commands**

* `Esc + A` → Insert a cell above.
* `Esc + B` → Insert a cell below.
* `Esc + D + D` → Delete a cell.
* `M` → Change a cell to Markdown.
* `Y` → Change a cell to Code.

**5. Saving Work**

* Save with **Ctrl+S** or the Save button.
* Files are saved with `.ipynb` extension.

**6. Exporting Notebooks**

* Go to **File → Download as** → Export to HTML, PDF, or `.py` script.

**7. Extensions (Optional)**

* Install Jupyter extensions for features like table of contents, variable inspector, etc.:

  ```
  pip install jupyter_contrib_nbextensions
  ```

---

### Advantages of Jupyter Notebook

* Interactive coding and immediate output.
* Easy visualization of data (charts, graphs).
* Supports Markdown for documentation.
* Widely used in **Data Science, AI, and ML** workflows.
