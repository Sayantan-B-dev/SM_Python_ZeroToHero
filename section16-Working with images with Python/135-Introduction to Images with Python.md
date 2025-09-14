# 135-Introduction to Images with Python

## 🔹 1. Installation

```bash
pip install pillow
```

Pillow is the modern maintained version of the original **PIL (Python Imaging Library)**.

---

## 🔹 2. Opening and Saving Images

```python
from PIL import Image

# Open an image
img = Image.open("example.jpg")

# Show image (opens in default viewer)
img.show()

# Save as PNG
img.save("output.png")

# Save with different quality
img.save("compressed.jpg", quality=50)
```

👉 Useful for format conversions (e.g., JPG → PNG).

---

## 🔹 3. Cropping / Grabbing a Section

```python
# (left, upper, right, lower) pixel coordinates
cropped = img.crop((100, 100, 400, 400))
cropped.save("cropped.png")
```

👉 Great for grabbing sections or thumbnails.

---

## 🔹 4. Resizing and Rotating

```python
# Resize
resized = img.resize((200, 200))
resized.save("resized.png")

# Rotate (90 degrees clockwise)
rotated = img.rotate(90, expand=True)
rotated.save("rotated.png")
```

---

## 🔹 5. Overlapping Images (Pasting)

```python
# Open background and overlay images
background = Image.open("bg.jpg")
overlay = Image.open("logo.png")

# Paste overlay at (x, y)
background.paste(overlay, (50, 50))  
background.save("overlap.jpg")
```

👉 If `overlay` has transparency, add `mask=overlay` in paste:

```python
background.paste(overlay, (50, 50), mask=overlay)
```

---

## 🔹 6. Transparency & Alpha Channel

```python
# Ensure RGBA mode (A = Alpha channel for transparency)
img = img.convert("RGBA")

# Make 50% transparent
transparent = img.copy()
transparent.putalpha(128)  # 0 = fully transparent, 255 = opaque
transparent.save("transparent.png")
```

👉 You can create watermarks or faded overlays this way.

---

## 🔹 7. Drawing on Images (Text, Shapes)

```python
from PIL import ImageDraw, ImageFont

img = Image.open("example.jpg")
draw = ImageDraw.Draw(img)

# Draw rectangle
draw.rectangle((50, 50, 200, 200), outline="red", width=5)

# Add text
font = ImageFont.load_default()
draw.text((60, 60), "Hello!", font=font, fill="white")

img.save("annotated.jpg")
```

---

## 🔹 8. Putting It All Together (Mini Example)

```python
from PIL import Image

# Load background and overlay
bg = Image.open("bg.jpg").convert("RGBA")
overlay = Image.open("logo.png").convert("RGBA")

# Resize overlay
overlay = overlay.resize((100, 100))

# Paste with transparency
bg.paste(overlay, (50, 50), mask=overlay)

# Save final image
bg.save("final.png")
```

---