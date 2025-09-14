# 137-Working with Images with Python

# 🖼️ Pillow (PIL) — Essential Image Processing Guide
---

## 🔹 1. Import & Opening Images

```python
from PIL import Image

# Open an image
img = Image.open("my_photo.jpg")

# Display (in Jupyter or system viewer)
img.show()
```

⚠️ In **Jupyter Notebook**, frequent `.show()` calls can max out the browser’s **data rate / memory usage** (images are re-encoded each time).
👉 Better option inside Jupyter:

```python
from IPython.display import display
display(img)   # More efficient
```

---

## 🔹 2. Metadata

```python
print(img.filename)            # Full file path
print(img.format_description)  # e.g. "JPEG (Joint Photographic Experts Group)"
print(img.size)                # (width, height)
print(img.mode)                # e.g. "RGB", "RGBA", "L"
```

---

## 🔹 3. Cropping

```python
# Crop: (left, top, right, bottom)
cropped = img.crop((100, 100, 400, 400))
cropped.show()
```

⚠️ These are **corner coordinates**, not `(x, y, width, height)`.

* `(left, top)` = starting pixel position
* `(right, bottom)` = end pixel (non-inclusive)

---

## 🔹 4. Saving Crops / Modified Images

```python
# Save as new file
cropped.save("cropped_photo.png")

# Paste crop into another image
background = Image.new("RGB", (500, 500), "white")
background.paste(im=cropped, box=(0, 0))
background.save("pasted.png")
```

👉 `paste()` is **permanent** on that image object in memory.

---

## 🔹 5. Resizing

```python
resized = img.resize((200, 300))  # (width, height)
resized.show()
```

---

## 🔹 6. Rotating

```python
rotated = img.rotate(90, expand=True)  # expand keeps full canvas
rotated.show()
```

---

## 🔹 7. Transparency

### Adding Alpha Channel

```python
rgba = img.convert("RGBA")
rgba.putalpha(128)  # 0=fully transparent, 255=opaque
rgba.save("semi_transparent.png")
```

### Pasting with Transparency

```python
blue = Image.new("RGBA", (300, 300), "blue")
red = Image.new("RGBA", (100, 100), "red")

# Paste red over blue with transparency mask
blue.paste(im=red, box=(50, 50), mask=red)
blue.save("overlay.png")
```

---

## 🔹 8. Saving Images

```python
img.save("output.jpg")      # Overwrites if file exists
img.save("output.png")      # Converts format
img.save("/full/path/file.png")  # Full path
```

👉 Always **choose a new filename** if you don’t want to overwrite.

---

## 🔹 9. Permanent vs Temporary Changes

* Pillow methods like `.crop()`, `.resize()`, `.rotate()` return **new images** (non-destructive).
* Methods like `.paste()` or `.putalpha()` modify the image **in place**.

Example:

```python
cropped = img.crop((50, 50, 150, 150))   # creates new object
img.paste(cropped, (0, 0))               # modifies original
```

---

# ✅ Summary Workflow

1. **Open** → `Image.open()`
2. **Inspect** → `.filename`, `.format_description`, `.size`, `.mode`
3. **Edit** → `.crop()`, `.resize()`, `.rotate()`, `.putalpha()`
4. **Combine** → `.paste(im, box, mask=...)`
5. **Save** → `.save("file.png")` (⚠ overwrites if same name)

---