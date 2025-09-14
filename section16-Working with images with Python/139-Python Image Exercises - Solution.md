# 139-Python Image Exercises - Solution

1. **Resize the base image**
2. **Make a mask (shaped like text/word)**
3. **Apply transparency with `putalpha()`**
4. **Paste the masked image onto another background**

Here’s how to do each step with Pillow:

---

# 🖼️ Challenge Workflow (Resizing + Masking with Word Text + Transparency)

---

## 🔹 1. Open and Resize Image

```python
from PIL import Image, ImageDraw, ImageFont

# Open image
img = Image.open("photo.jpg").convert("RGBA")

# Resize (width=400, height=300)
resized = img.resize((400, 300))
```

---

## 🔹 2. Create a Mask with Word/Text

A mask is a **grayscale image** where:

* **White (255)** = fully visible
* **Black (0)** = fully transparent

```python
# Create a blank mask (same size as resized)
mask = Image.new("L", resized.size, 0)  # L = grayscale

draw = ImageDraw.Draw(mask)
font = ImageFont.truetype("arial.ttf", 120)  # Choose font & size

# Draw text in white
draw.text((50, 100), "HELLO", font=font, fill=255)

mask.save("mask.png")   # optional preview
```

---

## 🔹 3. Apply Transparency to Image using Mask

```python
# Apply mask as alpha channel
resized.putalpha(mask)

resized.save("masked_text.png")
```

👉 At this point, your image will only show through the **letters “HELLO”**, rest is transparent.

---

## 🔹 4. Paste onto Another Background

```python
# Create a background
bg = Image.new("RGBA", resized.size, "white")

# Paste the masked image onto background
bg.paste(resized, (0, 0), resized)

bg.save("final.png")
bg.show()
```

---

# ✅ Takeaways

* **Resizing** ensures consistent dimension before masking.
* **Masking** uses a grayscale “cutout” (white = visible, black = hidden).
* **`putalpha()`** applies transparency based on mask.
* **`paste(..., mask=...)`** allows overlaying with transparency.

---