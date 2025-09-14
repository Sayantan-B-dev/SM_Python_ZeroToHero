# 165-Example of what a Widget can do!

## 0) Quick setup (what you may need)

```bash
# useful installs (run in your environment)
pip install ipywidgets ipympl matplotlib numpy scipy
# for classic notebook:
jupyter nbextension enable --py widgetsnbextension
# for JupyterLab you may need appropriate lab manager extension (depends on version)
```

In notebooks, prefer the interactive matplotlib widget backend for best interplay with ipywidgets:

```python
%matplotlib widget   # (requires ipympl)
```

If you cannot use `%matplotlib widget`, `%matplotlib inline` still works but plots will be static images and updates recreate the figure.

---

## 1) Core patterns & concepts

* **Basic imports**

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import cnames            # color names dict
from ipywidgets import interact, interactive, interactive_output, widgets
from IPython.display import display, clear_output, HTML
from scipy.integrate import solve_ivp           # for ODE/IVP solving
from mpl_toolkits.mplot3d import Axes3D         # for 3D plotting (registers proj.)
import matplotlib.animation as animation
```

* **Two quick ways to combine widgets + plotting**

  * `interact` / `interactive` — quickest. `interact(func, arg1=..., arg2=...)` auto-creates widgets and calls `func` when changed.
  * `interactive_output` / `Output()` — more control: create widgets separately, and direct plot/output to an `Output()` area so you can manage clearing, multiple outputs, layout, etc.

* **Widget linkage & sync**

  * `widgets.jslink((w1,'value'), (w2,'value'))` — JS-side sync (instant).
  * `widgets.link((w1,'value'), (w2,'value'))` — Python-side link.
  * `link.unlink()` to remove.

* **Callbacks**

  * Use `.observe(handler, names='value')` to run code when a widget changes. The `handler(change)` receives a dict with keys: `'owner','new','old','name','type'`.

* **Layout & styling**

  * `.layout` controls geometry: `Layout(width='300px', height='40px', margin='4px')`.
  * `.style` (widget-dependent) controls visual properties: e.g. `btn.style.button_color = 'lightgreen'`.
  * `HBox`, `VBox` let you compose widgets.

* **Output management**

  * Wrap plotting code in an `Output()` widget and `with out:` + `clear_output(wait=True)` to avoid stacking many figures.
  * Use `plt.close(fig)` after creating animations to avoid duplicate displays.

---

## 2) Example A — Interactive sine wave (simple, uses `interact`)

Use `%matplotlib widget` for live interactive figures.

```python
# Example A: interactive sine with color dropdown (works nicely with %matplotlib widget)
%matplotlib widget
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interactive
from matplotlib.colors import cnames

def plot_sine(freq=1.0, amp=1.0, phase=0.0, color='tab:blue'):
    x = np.linspace(0, 2*np.pi, 600)
    y = amp * np.sin(freq * x + phase)
    fig, ax = plt.subplots()
    ax.plot(x, y, color=color)
    ax.set_ylim(-2*amp, 2*amp)
    ax.set_title(f'sin(freq={freq:.2f}, amp={amp:.2f}, phase={phase:.2f})')
    plt.show()

# Use a reasonable subset of cnames to keep dropdown small
colors = sorted(list(cnames.keys()))[:20]  # pick first 20 color names for convenience

interactive(plot_sine,
            freq=(0.1, 6.0, 0.1),
            amp=(0.1, 2.0, 0.1),
            phase=(0.0, 2*np.pi, 0.1),
            color=colors)
```

**Notes**

* `interact` recreates the figure each change — for simple plots this is fine.
* If flicker is an issue, use `Output()` and `clear_output(wait=True)` (see next example).

---

## 3) Example B — Output widget + `.observe` (more control + less flicker)

Use `Output()` to control where plots go and avoid duplicate figures.

```python
%matplotlib widget
from ipywidgets import FloatSlider, Dropdown, VBox, HBox, Output
from IPython.display import display, clear_output
import matplotlib.pyplot as plt
import numpy as np

freq_slider = FloatSlider(min=0.1, max=6.0, step=0.1, value=1.0, description='freq')
amp_slider = FloatSlider(min=0.1, max=2.0, step=0.1, value=1.0, description='amp')
color_dd = Dropdown(options=['blue','red','green','orange'], value='blue', description='color')
out = Output()

def update_plot(change=None):
    with out:
        clear_output(wait=True)
        fig, ax = plt.subplots()
        x = np.linspace(0, 2*np.pi, 600)
        ax.plot(x, amp_slider.value * np.sin(freq_slider.value * x), color=color_dd.value)
        ax.set_ylim(-2*amp_slider.value, 2*amp_slider.value)
        plt.show()

# attach observers
for w in (freq_slider, amp_slider, color_dd):
    w.observe(update_plot, names='value')

update_plot()  # initial draw
display(VBox([HBox([freq_slider, amp_slider, color_dd]), out]))
```

---

## 4) Example C — Linking widgets (`jslink`) and `keys()` / `close()`

```python
import ipywidgets as widgets
from IPython.display import display

s = widgets.FloatSlider(min=0, max=10, value=1.0, description='slider')
t = widgets.FloatText(value=1.0, description='text')

# quick inspect available properties
print(s.keys())   # shows keys/trait names like 'value', 'min', 'max', 'description' etc.

link = widgets.jslink((s, 'value'), (t, 'value'))  # instant two-way sync
display(s, t)

# To unlink later
# link.unlink()

# To remove widget display programmatically
# s.close()
# t.close()
```

---

## 5) Example D — SciPy: ODE solve (damped harmonic oscillator) + widgets

This example shows how to control solver parameters interactively.

```python
%matplotlib widget
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from ipywidgets import interact

def damped_oscillator(m=1.0, c=0.2, k=1.0):
    def f(t, y):
        x, v = y
        return [v, -(c/m)*v - (k/m)*x]
    t_eval = np.linspace(0, 40, 1500)
    sol = solve_ivp(f, (0, 40), [1.0, 0.0], t_eval=t_eval)
    fig, ax = plt.subplots()
    ax.plot(sol.t, sol.y[0])
    ax.set_xlabel('time')
    ax.set_title(f'm={m}, c={c}, k={k}')
    plt.show()

interact(damped_oscillator,
         m=(0.1, 3.0, 0.1),
         c=(0.0, 2.0, 0.05),
         k=(0.1, 5.0, 0.1))
```

**Notes**

* `solve_ivp` is modern and flexible; `odeint` is another common option.
* Solve on `t_eval` grid and plot `sol.y[0]` (position) or `sol.y[1]` (velocity).

---

## 6) Example E — 3D surface with `Axes3D` and a slider

```python
%matplotlib widget
from mpl_toolkits.mplot3d import Axes3D   # registers 3D projection
from ipywidgets import interactive
import numpy as np
import matplotlib.pyplot as plt

def gaussian_surface(sigma=1.0):
    X = np.linspace(-3, 3, 120)
    Y = np.linspace(-3, 3, 120)
    X, Y = np.meshgrid(X, Y)
    Z = np.exp(-(X**2 + Y**2) / (2 * sigma**2))
    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    surf = ax.plot_surface(X, Y, Z, cmap='viridis', rstride=3, cstride=3, linewidth=0, antialiased=True)
    ax.set_zlim(0, 1)
    plt.show()

interactive(gaussian_surface, sigma=(0.2, 2.0, 0.1))
```

---

## 7) Example F — Animation + widget control (FuncAnimation)

A simple animated sine wave; convert animation to JS/HTML for notebook display.

```python
%matplotlib inline   # animations often embed as HTML, can also work with widget backend
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import animation
from IPython.display import HTML
from ipywidgets import interact

def animated_sine(freq=1.0):
    fig, ax = plt.subplots()
    x = np.linspace(0, 2*np.pi, 400)
    ln, = ax.plot([], [], lw=2)
    ax.set_xlim(0, 2*np.pi)
    ax.set_ylim(-1.5, 1.5)

    def init():
        ln.set_data([], [])
        return (ln,)

    def update(frame):
        ln.set_data(x, np.sin(freq * x + 2*np.pi*frame/100))
        return (ln,)

    ani = animation.FuncAnimation(fig, update, frames=100, init_func=init, blit=True, interval=30)
    plt.close(fig)
    return HTML(ani.to_jshtml())   # to_jshtml() embeds as JS animation in many notebook setups

interact(animated_sine, freq=(0.5, 5.0, 0.1))
```

**Caveats for animation**

* `to_jshtml()` is convenient but depends on your notebook frontend.
* `ani.to_html5_video()` works but may require `ffmpeg` installed.
* Animations are heavier; use them sparingly in responsive UIs.

---

## 8) Example G — Build a small custom composite widget (class)

Encapsulate widgets + output + observers in a class for reuse.

```python
from ipywidgets import FloatSlider, Dropdown, VBox, HBox, Output
from IPython.display import display, clear_output
import matplotlib.pyplot as plt
import numpy as np

class SineWidget:
    def __init__(self):
        self.freq = FloatSlider(min=0.1, max=6.0, step=0.1, value=1.0, description='freq')
        self.amp  = FloatSlider(min=0.1, max=2.0, step=0.1, value=1.0, description='amp')
        self.color = Dropdown(options=['blue','green','red','orange'], value='blue', description='color')
        self.out = Output()
        # wire up observers
        for w in (self.freq, self.amp, self.color):
            w.observe(self._update, names='value')
        self.ui = VBox([HBox([self.freq, self.amp, self.color]), self.out])
        self._update(None)   # initial draw

    def _update(self, change):
        with self.out:
            clear_output(wait=True)
            x = np.linspace(0, 2*np.pi, 400)
            y = self.amp.value * np.sin(self.freq.value * x)
            fig, ax = plt.subplots()
            ax.plot(x, y, color=self.color.value)
            ax.set_ylim(-2*self.amp.value, 2*self.amp.value)
            plt.show()

    def display(self):
        display(self.ui)

# usage:
sw = SineWidget()
sw.display()
```

This pattern is how you create **custom interactive components** that are easy to reuse and embed in larger UIs.

---

## 9) Short cheat-sheet (common widgets & use)

* `IntSlider`, `FloatSlider` — numeric ranges
* `IntText`, `FloatText` — typed numeric input
* `Dropdown`, `RadioButtons`, `ToggleButtons` — categorical selection
* `Checkbox` — boolean
* `Button` + `.on_click(handler)` — actions
* `Output()` — capture print/plot output area
* `VBox/HBox` — layout composition
* `.observe(fn, names='value')` — react to changes
* `.jslink` / `.link` — connect widgets together

---

## 10) Best practices / tips

* Use `Output()` + `clear_output(wait=True)` for clean, flicker-minimized updates.
* Call `plt.close(fig)` after animations or when returning HTML to prevent duplicate displays.
* Use `jslink` when you want immediate front-end sync (no round-trip to Python).
* Avoid heavy computations on every tiny slider change — down-sample updates or add a "Run" button for expensive tasks.
* If you see widgets not loading: ensure `ipywidgets` and `ipympl` are installed and notebook extensions enabled.
* Use `widget.keys()` or `dir(widget)` to discover traits.
* When constructing complicated UIs, encapsulate logic in a small class (like `SineWidget`) — makes re-use and testing easier.

---

## 11) Final notes

* Combining `ipywidgets` with `NumPy`, `SciPy`, and `Matplotlib` gives you powerful, interactive exploratory tools — from simple parameter tuning to interactive ODE solvers and 3D visualizations.
* If you want, I can:

  * convert any one of these examples into a full, runnable Jupyter notebook file for you to download, or
  * produce a **compact cheat-sheet PDF** with the code snippets, or
  * show how to integrate these ideas into a small dashboard (layout + multiple plots + synchronized widgets).

