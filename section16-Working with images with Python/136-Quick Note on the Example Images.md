# 136-Quick Note on the Example Images

# 🎨 Understanding Colors in Pillow

## 🔹 1. Color Modes in Pillow

Pillow represents images in different **modes**:

| Mode   | Meaning                       | Example Use              |
| ------ | ----------------------------- | ------------------------ |
| `1`    | 1-bit pixels, black and white | Pure B/W icons           |
| `L`    | 8-bit grayscale (0–255)       | Black & white photos     |
| `RGB`  | Red, Green, Blue (24-bit)     | Standard color images    |
| `RGBA` | RGB + Alpha (0–255)           | Images with transparency |
| `CMYK` | Cyan, Magenta, Yellow, Black  | Printing                 |
| `P`    | Palette-based                 | GIF images               |

👉 Always check mode:

```python
img.mode
```

Convert mode if needed:

```python
img = img.convert("RGBA")
```

---

## 🔹 2. Color Representations

Colors are tuples or names:

* **Tuple (RGB/RGBA)**

  ```python
  (255, 0, 0)       # Red
  (0, 255, 0, 128)  # Semi-transparent green
  ```

* **Color names** (web-like)

  ```python
  "red", "blue", "white", "black"
  ```

* **Hex strings**

  ```python
  "#FF0000"   # Red
  "#00FF00"   # Green
  ```

---

## 🔹 3. Drawing with Colors

```python
from PIL import Image, ImageDraw

img = Image.new("RGB", (200, 200), "white")
draw = ImageDraw.Draw(img)

# Red rectangle
draw.rectangle((50, 50, 150, 150), fill="red", outline="black")

# Semi-transparent blue ellipse
draw.ellipse((60, 60, 140, 140), fill=(0, 0, 255, 128))

img.save("shapes.png")
```

---

## 🔹 4. Transparency (Alpha Channel)

Alpha = transparency level (0–255).

```python
img = Image.new("RGBA", (200, 200), (255, 0, 0, 128))  # semi-transparent red
img.save("transparent.png")
```

👉 Use `.putalpha()` to change transparency:

```python
img = Image.open("logo.png").convert("RGBA")
img.putalpha(180)  # Make semi-transparent
```

---

## 🔹 5. Color Manipulation

### Grayscale

```python
gray = img.convert("L")
```

### Split Channels

```python
r, g, b = img.split()
```

### Merge Channels

```python
from PIL import Image
merged = Image.merge("RGB", (r, g, b))
```

### Enhance Colors

```python
from PIL import ImageEnhance

enhancer = ImageEnhance.Color(img)
enhanced = enhancer.enhance(2.0)  # 2x saturation
enhanced.save("vivid.png")
```

---

## 🔹 6. Blending Colors

Blend two images with transparency:

```python
from PIL import Image

img1 = Image.open("a.jpg").convert("RGBA")
img2 = Image.open("b.jpg").convert("RGBA")

blended = Image.blend(img1, img2, alpha=0.5)  # 50-50 mix
blended.save("blended.png")
```

---

## 🔹 7. Pixel-Level Color Access

Get or set a pixel:

```python
pixel = img.getpixel((10, 10))  # e.g., (R, G, B)
img.putpixel((10, 10), (255, 0, 0))  # Set pixel to red
```

👉 Useful for filters, effects, or color-based operations.

---

## 🔹 8. Color Transformations

### Invert Colors

```python
from PIL import ImageOps
inverted = ImageOps.invert(img.convert("RGB"))
```

### Apply Tint (Sepia-like effect)

```python
sepia = ImageOps.colorize(img.convert("L"), "#704214", "#C0A080")
```

---

## 🔹 9. Palettes & Quantization

* Reduce colors (useful for GIFs or optimization):

```python
img = img.convert("P", palette=Image.ADAPTIVE, colors=16)
```

---

# ✅ Summary

* **Modes** (`RGB`, `RGBA`, `L`, etc.) define how colors are stored.
* **Colors** can be represented as tuples, names, or hex codes.
* **Transparency** (alpha channel) makes overlays possible.
* You can **draw**, **blend**, **invert**, and **enhance** colors.
* **Pixel-level access** allows building custom filters.

---