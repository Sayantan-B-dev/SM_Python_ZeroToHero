# 162-GUI Widget Basics

# 🧩 ipywidgets (Detailed Guide)

### 1. **Import**

```python
import ipywidgets as widgets
from IPython.display import display
```

---

### 2. **Basic Widgets**

* **IntSlider**

```python
slider = widgets.IntSlider(min=0, max=100, step=1, value=20)
display(slider)
```

* Properties: `min`, `max`, `step`, `value`, `description`, `orientation` (“horizontal”/“vertical”).

* **FloatSlider**

```python
fslider = widgets.FloatSlider(min=0, max=1, step=0.01, value=0.5)
display(fslider)
```

* **FloatText**

```python
ftext = widgets.FloatText(value=0.5, description='Enter:')
display(ftext)
```

---

### 3. **Close a Widget**

```python
slider.close()
```

* Removes it from the output area.

---

### 4. **Widget Properties**

* Every widget has attributes you can inspect/change.

```python
slider.value        # current value
slider.max          # maximum
slider.min          # minimum
```

---

### 5. **Explore All Attributes/Methods**

```python
slider.keys        # dictionary-like access
slider.keys()      # returns all property names
```

This shows all attributes you can set or observe.

---

### 6. **Linking Widgets**

* You can **link two widgets** so that changing one updates the other.

```python
a = widgets.FloatSlider()
b = widgets.FloatText()
widgets.jslink((a, 'value'), (b, 'value'))
display(a, b)
```

* `jslink` → JavaScript-side link (instant sync).
* `link` → Python-side link (slightly slower).

---

### 7. **Unlinking Widgets**

```python
link = widgets.jslink((a, 'value'), (b, 'value'))
link.unlink()
```

* Breaks the connection between them.

---

✅ **Summary:**

* `IntSlider`, `FloatSlider`, `FloatText` → common input widgets.
* `display(widget)` → show it.
* `widget.close()` → remove it.
* `widget.keys()` → see all attributes/functions.
* **Linking:** `widgets.jslink((w1, 'value'), (w2, 'value'))`.
* **Unlinking:** `.unlink()` on the link object.

---