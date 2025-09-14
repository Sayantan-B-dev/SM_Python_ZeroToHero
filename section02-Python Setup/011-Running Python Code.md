# 011-Running Python Code


### Running Python Code in Jupyter Notebook

1. **Creating a Notebook**

   * Click **New → Python 3**.
   * A new `.ipynb` file opens with an empty cell.

2. **Writing & Running Code**

   * Type Python code in a **code cell**.
   * Press **Shift+Enter** → Runs the cell and moves to the next.
   * Press **Ctrl+Enter** → Runs the cell but stays in the same cell.
   * Press **Alt+Enter** → Runs the cell and inserts a new cell below.

3. **Markdown Cells (Notes & Documentation)**

   * Switch a cell to Markdown: `M` (in **Command mode**).
   * Switch back to code: `Y`.
   * Markdown supports: headings (`#`), lists, links, images, LaTeX for math formulas.

---

### Hidden / Useful Features

* **Variable Inspection**

  * Type a variable name in a cell and run → prints its value.
* **Magic Commands**

  * Special commands starting with `%` or `%%` for powerful features:

    * `%time` → Time execution of a single line.
    * `%timeit` → Measures average execution time.
    * `%ls` → List directory contents.
    * `%pwd` → Print current working directory.
    * `%matplotlib inline` → Show plots inside the notebook.
* **Running Shell Commands**

  * Prefix commands with `!` to run OS commands:

    ```
    !ls      # List files (Mac/Linux)
    !dir     # List files (Windows)
    !pip install package_name  # Install Python package
    ```
* **Auto-completion / Introspection**

  * Press **Tab** after typing a variable, function, or module → shows possible completions.
  * Press **Shift+Tab** over a function → shows its documentation / signature.
* **Cell Output Options**

  * `_` → Last output.
  * `__` → Second last output.
  * `___` → Third last output.
  * `_i` → Last input code.
  * `_ii` → Second last input code.

---

### Keyboard Shortcuts

**Command Mode (press Esc to activate)**

* `A` → Insert cell above
* `B` → Insert cell below
* `X` → Cut cell
* `C` → Copy cell
* `V` → Paste cell below
* `Shift+V` → Paste cell above
* `D + D` → Delete cell
* `Z` → Undo delete
* `M` → Convert cell to Markdown
* `Y` → Convert cell to Code
* `H` → Show all shortcuts
* `L` → Toggle line numbers in cells
* `0 + 0` → Restart kernel

**Edit Mode (press Enter to activate a cell)**

* `Ctrl+Enter` → Run cell, stay in cell
* `Shift+Enter` → Run cell, move to next
* `Alt+Enter` → Run cell, insert below
* `Tab` → Autocomplete / indent
* `Shift+Tab` → Tooltip / function signature
* `Ctrl+/` → Comment / uncomment line
* `Esc` → Switch to Command mode

---

### Other Useful Tips

* **Kernel Management**

  * **Restart Kernel** → Clears all variables (`Kernel → Restart`).
  * **Restart & Run All** → Useful for running entire notebook from scratch.

* **Notebook Navigation**

  * Click **Cell → Run All** → Runs entire notebook.
  * Use **Find & Replace** (`Ctrl+F` or `Cmd+F`) for quick edits.

* **Output Management**

  * Collapse/expand outputs: `View → Cell Toolbar → None/Collapse`
  * Clear output: `Cell → Current Output → Clear`

* **Exporting Notebooks**

  * File → Download as → `.ipynb`, `.html`, `.pdf`, `.py`

* **Magic for Debugging**

  * `%debug` → Opens post-mortem debugger after an error.
  * `%pdb on` → Automatically enters debugger on errors.


