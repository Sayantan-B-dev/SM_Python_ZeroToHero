# 005-Course FAQs

**2. How do I download the Notebooks?**

* Go to the GitHub page linked above.
* Click the **Download ZIP** button to download all `.ipynb` notebook files.
* Unzip the downloaded file.
* See the lecture *"Getting the Notebooks"* for a video walkthrough.

---

**3. How do I know what directory my Notebooks are being saved in?**

* In a Jupyter cell, type:

  ```python
  pwd
  ```
* Run with **Shift+Enter**.
* This prints your current working directory.

---

**4. How can I change where the Notebooks are being saved?**

* If using command line:

  * Navigate to the folder you want using:

    ```
    cd path_to_your_folder
    ```
  * Then start Jupyter Notebook from there.
* If using Anaconda Navigator:

  * Simply navigate to your desired folder before launching Jupyter.
* See the lecture *"Running Python Code"* for details.

---

**5. How do I open `.ipynb` files? What program should I use?**

* Install **Anaconda**.
* Open **Anaconda Navigator**, then launch **Jupyter Notebook**.
* Use the Jupyter interface to navigate to the folder where your `.ipynb` files are saved.
* Click the notebook file to open it in a new browser tab.
* Note: Double-clicking `.ipynb` files directly will not work.

---

**Opening `.ipynb` files via Command Line**

1. Open **Command Prompt** (Windows) or **Terminal** (Mac).
2. Type:

   ```
   pwd
   ```

   and press Enter → note the directory shown.
3. Save your `.ipynb` files (or their folder) in that directory.
4. In the terminal, type:

   ```
   jupyter notebook
   ```

   and press Enter.
5. A browser tab will open with Jupyter Notebook running.
6. Navigate to your file/folder and click the notebook you want.

✅ You should now have the notebook successfully open.
