# 158-Quick Note if your Widgets do not load

# ⚡ What to Do if Widgets Don’t Load in Jupyter Notebook

Widgets in Jupyter (like sliders, buttons, interactive plots) sometimes don’t appear or work properly. This usually happens because of missing/old packages or how Jupyter is launched.

---

### 1. **Upgrade ipywidgets**

* **Why?**
  Widgets rely on the `ipywidgets` package. If it’s outdated, Jupyter can’t render them properly.
* **How?**
  Run this in your terminal/command prompt:

  ```bash
  pip install -U ipywidgets
  ```

  * `-U` means *upgrade to the latest version*.
  * This ensures compatibility with the current Jupyter Notebook/Lab.

---

### 2. **Start Jupyter via Anaconda Navigator**

* **Why?**
  Sometimes when you run `jupyter notebook` from the command line, it uses a different Python environment where widgets aren’t installed.
* **Solution**

  * Open **Anaconda Navigator**.
  * Select your environment.
  * Launch **Jupyter Notebook** from there.
  * This way, it automatically uses the correct environment with all widget extensions enabled.

---

### 3. **Enable Notebook/Lab Extensions (if needed)**

* **For Jupyter Notebook (classic):**

  ```bash
  jupyter nbextension enable --py widgetsnbextension
  ```
* **For JupyterLab:**
  Since JupyterLab 3+, most extensions install automatically, but if they don’t, reinstall with:

  ```bash
  pip install jupyterlab_widgets
  ```

---

### 4. **Restart Jupyter**

* After making changes, close Jupyter completely.
* Then relaunch (via Navigator or terminal) to apply updates.

---

✅ **Summary:**
If widgets don’t load →

1. Upgrade `ipywidgets`.
2. Launch via Anaconda Navigator (to avoid wrong environments).
3. Enable notebook/lab extensions if still broken.

---