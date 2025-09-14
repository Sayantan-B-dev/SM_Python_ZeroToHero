# 161-Interact Functionality with GUIs

# 🧩 ipywidgets Basics in Jupyter

### 1. **Imports**

```python
from ipywidgets import interact, interactive, fixed
import ipywidgets as widgets
from IPython.display import display
```

* `interact` → Quickly creates widgets for function arguments.
* `interactive` → Similar to `interact` but gives you more control.
* `fixed` → Used to **fix a function argument** at a specific value.
* `widgets` → Main module for creating custom widgets.
* `display()` → Explicitly shows widgets/outputs.

---

### 2. **interact()**

* Simplest way to bind a function to a widget.
* Example:

```python
def f(x):
    return x
interact(f, x=10)   # x is a slider
```

---

### 3. **Decorator Style**

```python
@interact(x=True, y=10)
def g(x, y):
    return (x, y)
```

* Lets you attach widgets directly to functions.

---

### 4. **Widget Abbreviations in Arguments**

`interact()` automatically creates widgets depending on argument values:

* `True/False` → Checkbox
* `integer` → Integer slider
* `float` → Float slider
* `string` → Textbox
* `list/tuple` → Dropdown menu
* `dict` → Dropdown (keys as labels, values as underlying values)

---

### 5. **Explicit Widget Example**

```python
widgets.IntSlider(min=0, max=100, step=5, value=20)
```

* `min` → lowest value
* `max` → highest value
* `step` → increment
* `value` → initial setting

---

### 6. **Dropdown Menus**

```python
interact(print, choice=['red', 'green', 'blue'])       # list
interact(print, choice=('apple', 'banana', 'cherry'))  # tuple
interact(print, choice={'A':1, 'B':2, 'C':3})          # dict
```

---

### 7. **interactive() with display()**

```python
w = interactive(f, x=10)
display(w)  # more control than interact()
```

---

### 8. **VBox and Layout**

* Used to **organize widgets vertically**.

```python
a = widgets.IntSlider()
b = widgets.IntSlider()
box = widgets.VBox(children=[a, b])
display(box)
```

* `children` → attribute holding all widgets inside the container.

---

✅ **Summary:**

* `interact` → quick auto-widgets.
* `interactive` + `display` → more control.
* Abbreviations → auto widget creation (bool → checkbox, list → dropdown, etc.).
* Widgets like `IntSlider`, `Dropdown`, etc. can be built manually.
* Layout with `VBox` and `children` to arrange widgets.

---