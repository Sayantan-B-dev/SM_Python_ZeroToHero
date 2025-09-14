# 164-Widget Styling and Layouts

# 🎨 Widget Styles and Layout in ipywidgets

### 1. **Layout Object (`.layout`)**

Every widget has a `.layout` property that controls its **size, spacing, and positioning**.

Example:

```python
import ipywidgets as widgets
from IPython.display import display

btn = widgets.Button(description="Click Me")
btn.layout.width = '200px'
btn.layout.height = '80px'
btn.layout.margin = '10px 20px 10px 20px'  # top right bottom left
display(btn)
```

**Common layout attributes:**

* `width`, `height`
* `margin`, `padding`
* `border`
* `flex`, `align_items`, `justify_content`

---

### 2. **Widget Styles (`.style`)**

Some widgets support `.style` to control **colors and fonts**.

Example with **Button**:

```python
btn = widgets.Button(description="Styled Button")
btn.style.button_color = 'lightgreen'
btn.style.font_weight = 'bold'
btn.style.font_size = '20px'
display(btn)
```

---

### 3. **Styling Buttons (Predefined)**

* ipywidgets supports **Bootstrap-like styles**:

  * `primary`, `success`, `info`, `warning`, `danger`

Example:

```python
btn = widgets.Button(description="Danger", button_style='danger')
display(btn)
```

---

### 4. **Making Widgets “Big”**

You can enlarge with `.layout` or `.style`:

```python
big_btn = widgets.Button(
    description="BIG",
    layout=widgets.Layout(width='300px', height='100px')
)
display(big_btn)
```

---

### 5. **Combine Layout + Style**

```python
btn = widgets.Button(
    description="Custom",
    button_style='success',
    layout=widgets.Layout(width='250px', height='80px', border='solid 2px black')
)
btn.style.font_size = '18px'
display(btn)
```

---

✅ **Summary:**

* `.layout` → controls **size, margins, borders, positioning**.
* `.style` → controls **colors, fonts, appearance** (widget-dependent).
* Buttons can use **predefined Bootstrap styles** (`primary`, `success`, etc.).
* Combine both for full customization.

---