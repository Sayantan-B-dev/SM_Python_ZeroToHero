# 013-Getting the Notebooks and the Course Material


### 1. **Understand the Notebook Interface**

* Notebook is **cell-based**: Code cells vs Markdown cells.
* Output appears directly below the cell.
* Notebooks save as `.ipynb` files, not `.py`.

---

### 2. **Kernel Management**

* **Kernel** executes your code.
* Restarting the kernel clears all variables and imports.
* Use **Restart & Run All** to ensure your notebook runs from scratch.

---

### 3. **Command vs Edit Mode**

* **Command Mode (Esc)** → Navigate, insert/delete cells, change cell types.
* **Edit Mode (Enter)** → Write code or Markdown in a cell.

---

### 4. **Use Markdown for Documentation**

* Markdown cells help you document, explain, or format notes.
* Supports headings, lists, images, links, LaTeX math formulas.

---

### 5. **Keyboard Shortcuts**

* **Shift+Enter** → Run cell, move to next
* **Ctrl+Enter** → Run cell, stay in cell
* **Alt+Enter** → Run cell, insert below
* **Esc + A/B** → Insert cell above/below
* **Esc + D+D** → Delete cell
* **M/Y** → Markdown / Code cell toggle
* **H** → Show all shortcuts

---

### 6. **Magic Commands**

* `%time`, `%timeit` → Measure execution time
* `%matplotlib inline` → Show plots inside notebook
* `%ls`, `%pwd` → OS / directory commands
* `!` prefix → Run shell commands (e.g., `!pip install package`)

---

### 7. **Variable and Output Inspection**

* Typing a variable alone prints its value.
* `_`, `__`, `___` → Last, second-last, third-last outputs.
* `_i`, `_ii` → Last, second-last inputs.

---

### 8. **Saving & Exporting**

* Save frequently: **Ctrl+S**.
* Export notebooks via **File → Download as** → `.ipynb`, `.html`, `.pdf`, or `.py`.

---

### 9. **Be Mindful of Execution Order**

* Cells can run out of order; variables might retain old values.
* Always restart the kernel and run all cells to verify code correctness.

---

### 10. **Best Practices**

* Keep one task or idea per cell for clarity.
* Comment code heavily in Markdown and code cells.
* Organize notebooks logically: setup, functions, main code, results.

