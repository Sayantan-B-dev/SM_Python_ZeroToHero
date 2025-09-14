# 163-List of Possible Widgets

# 🧩 Exploring All ipywidgets Types

### 1. **Import**

```python
import ipywidgets as widgets
```

---

### 2. **List All Widget Types**

* You can check **all available widget classes** using:

```python
for item in widgets.Widget.widget_types.items():
    print(item)
```

* This will print a dictionary of all widget **type names → widget classes**.
* You’ll see things like `IntSlider`, `FloatSlider`, `Dropdown`, `Checkbox`, `Text`, `Textarea`, `Button`, `Play`, etc.

---

### 3. **Why Useful?**

* Good for **exploring what widgets exist** without memorizing everything.
* Helps discover less common widgets (e.g., `BoundedIntText`, `ToggleButton`, `SelectionSlider`).

---

### 4. **Learn More**

* Watching the **course video** or checking **Jupyter Notebook examples** will give a practical demo.
* Documentation also lists widget types:
  🔗 [ipywidgets Widget List](https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20List.html)

---

✅ **Summary:**

* Use `widgets.Widget.widget_types.items()` to see all available widget classes.
* Covers sliders, text inputs, dropdowns, buttons, checkboxes, and more.
* For deeper understanding → check the course notebook + docs + video.
