# 138-Python Image Exercises - Overview

# 1) Types of image puzzles

* **Tile / jigsaw-style (grid pieces)** — slice an image into N×M square/rect pieces, shuffle, and reassemble.
* **Sliding puzzle (15-puzzle)** — N×N grid with one empty slot; tiles slide into the empty space. Requires special attention to solvability when shuffling.
* **Jigsaw irregular edges** — realistic jigsaw with tabs and insets (advanced; needs vector masks).
* **Spot-the-difference / cut-and-reposition** — crop regions and swap them.

Below I give code and techniques for the two most common: **grid tile puzzle** and **sliding puzzle**.

---

# 2) Utilities: slice image into grid pieces (Pillow)

Saves pieces to disk and optionally returns them in memory.

```python
from PIL import Image
from pathlib import Path
import random

def slice_image_to_grid(img_path, out_dir, rows=3, cols=3, pad=0, keep_alpha=False):
    """
    Slices image into rows x cols pieces.
    - pad: pixels of extra overlap removed from saved edges (optional)
    - keep_alpha: convert to RGBA to preserve transparency if present
    Returns: list of (piece_image, (row, col), filename)
    """
    out_dir = Path(out_dir)
    out_dir.mkdir(parents=True, exist_ok=True)

    img = Image.open(img_path)
    if keep_alpha:
        img = img.convert("RGBA")
    else:
        img = img.convert("RGB")

    W, H = img.size
    piece_w = W // cols
    piece_h = H // rows

    pieces = []
    for r in range(rows):
        for c in range(cols):
            left = c * piece_w
            upper = r * piece_h
            # for last column/row include remainder pixels to avoid tiny border gaps
            right = left + piece_w if c < cols - 1 else W
            lower = upper + piece_h if r < rows - 1 else H

            # apply pad cropping inside piece if requested
            l2, u2 = left + pad, upper + pad
            r2, lo2 = right - pad, lower - pad
            piece = img.crop((l2, u2, r2, lo2))
            filename = out_dir / f"piece_r{r}_c{c}.png"
            piece.save(filename)
            pieces.append((piece, (r, c), str(filename)))
    return pieces

# Example usage
# pieces = slice_image_to_grid("photo.jpg", "pieces_folder", rows=4, cols=4)
```

**Notes**

* Keeps exact grid alignment by integer division; if image size not divisible, last row/col get the remainder.
* `pad` can be used to create visual gaps or to remove edges so pieces look separate.

---

# 3) Create shuffled layout (for printing or a collage preview)

Create a single image that shows pieces shuffled (visual scramble).

```python
def create_shuffled_collage(pieces, out_path, rows, cols, thumb_size=None, margin=5):
    """
    pieces: list of (PIL.Image, (orig_r, orig_c), filename)
    Creates a collage with the pieces shuffled.
    thumb_size: (w,h) to resize each tile for preview
    """
    imgs = [p[0] for p in pieces]
    random.shuffle(imgs)

    if thumb_size:
        imgs = [im.resize(thumb_size, Image.LANCZOS) for im in imgs]
        w, h = thumb_size
    else:
        w, h = imgs[0].size

    canvas_w = cols * w + (cols + 1) * margin
    canvas_h = rows * h + (rows + 1) * margin
    canvas = Image.new("RGBA", (canvas_w, canvas_h), (255,255,255,255))
    index = 0
    for r in range(rows):
        for c in range(cols):
            x = margin + c * (w + margin)
            y = margin + r * (h + margin)
            canvas.paste(imgs[index], (x,y))
            index += 1

    canvas.save(out_path)
    return out_path

# Example usage
# create_shuffled_collage(pieces, "shuffled_preview.png", rows=4, cols=4, thumb_size=(120,120))
```

---

# 4) Sliding puzzle: generate board and ensure solvability

For sliding puzzles you must shuffle into a solvable permutation. Below is code for a classic N×N sliding puzzle (one empty tile).

```python
import math

def is_solvable(sequence, size):
    """
    sequence: list of ints representing tile numbers; 0 == blank
    size: N (grid is NxN)
    Classic rule for NxN sliding puzzle:
    - If N is odd: number of inversions must be even.
    - If N is even: puzzle is solvable if:
        (blank_row_from_bottom is even and inversions odd) or
        (blank_row_from_bottom is odd and inversions even)
    blank_row_from_bottom: counting starting at 1.
    """
    seq = [x for x in sequence if x != 0]
    inversions = 0
    for i in range(len(seq)):
        for j in range(i+1, len(seq)):
            if seq[i] > seq[j]:
                inversions += 1

    if size % 2 == 1:
        return inversions % 2 == 0
    else:
        # find blank row from bottom
        idx = sequence.index(0)
        row_from_top = idx // size  # 0-based
        blank_row_from_bottom = size - row_from_top
        if blank_row_from_bottom % 2 == 0:
            return inversions % 2 == 1
        else:
            return inversions % 2 == 0

def generate_solvable_shuffle(n):
    """Generate a solvable shuffled sequence for an n x n sliding puzzle."""
    tiles = list(range(n*n))
    while True:
        random.shuffle(tiles)
        if is_solvable(tiles, n) and tiles.index(0) != n*n - 1:
            return tiles

# Example: generate a solvable 4x4 layout
# board = generate_solvable_shuffle(4)
```

**Important**: In some slide-puzzle variants the solved state has blank in last square — generator above avoids trivial solved or unsolvable.

---

# 5) Build a minimal playable sliding puzzle in Tkinter

This script slices an image, builds buttons with tile images, and allows sliding by clicking adjacent tiles.

```python
import tkinter as tk
from PIL import Image, ImageTk

def build_sliding_puzzle(root, image_path, n=4, tile_display_size=150):
    img = Image.open(image_path).convert("RGBA")
    W, H = img.size
    piece_w = W // n
    piece_h = H // n

    # create tiles (last tile is blank)
    tiles = []
    for r in range(n):
        for c in range(n):
            left = c * piece_w
            upper = r * piece_h
            right = left + piece_w if c < n-1 else W
            lower = upper + piece_h if r < n-1 else H
            tile = img.crop((left, upper, right, lower))
            tiles.append(tile)

    # Resize tiles for display
    tiles_display = [t.resize((tile_display_size, tile_display_size), Image.LANCZOS) for t in tiles]
    tk_tiles = [ImageTk.PhotoImage(t) for t in tiles_display]

    # starting state (solvable shuffle)
    indices = list(range(n*n))
    # keep blank as index n*n-1 in solved; shuffle into solvable state
    while True:
        random.shuffle(indices)
        if is_solvable(indices, n) and indices.index(n*n-1) != n*n-1:
            break

    frame = tk.Frame(root)
    frame.pack()
    buttons = [None] * (n*n)

    def swap(i, j):
        indices[i], indices[j] = indices[j], indices[i]
        buttons[i]['image'] = tk_tiles[indices[i]]
        buttons[j]['image'] = tk_tiles[indices[j]]

    def on_click(i):
        r, c = divmod(i, n)
        neighbors = []
        if r > 0: neighbors.append(i - n)
        if r < n-1: neighbors.append(i + n)
        if c > 0: neighbors.append(i - 1)
        if c < n-1: neighbors.append(i + 1)
        blank_idx = indices.index(n*n - 1)
        if blank_idx in neighbors:
            swap(i, blank_idx)
            # check solved
            if indices == list(range(n*n)):
                print("Solved!")

    # create buttons
    for i in range(n*n):
        btn = tk.Button(frame, image=tk_tiles[indices[i]], command=lambda i=i: on_click(i))
        btn.grid(row=i//n, column=i%n)
        buttons[i] = btn

    return frame

if __name__ == "__main__":
    root = tk.Tk()
    root.title("Sliding Puzzle")
    build_sliding_puzzle(root, "photo.jpg", n=3, tile_display_size=120)
    root.mainloop()
```

**Notes**

* This is minimal — enhancements: keyboard controls, move counter, timer, animation, smoother resizing.
* `ImageTk.PhotoImage` objects must be referenced (we keep them in `tk_tiles`) or Tkinter will garbage-collect them.

---

# 6) Extra features & enhancements

* **Number overlay**: add tile numbers to pieces for easier solving/testing (draw text with `ImageDraw`).
* **Piece rotation**: optionally rotate pieces to increase difficulty.
* **Irregular jigsaw**: create tab masks — use PNG alpha masks for each piece and composite them (advanced).
* **Snap-to-grid**: when building drag-and-drop UI (e.g., with PyQt or a web UI), implement snapping and rotation correction.
* **Export**: produce a zip of pieces or a PDF template for printing.
* **Batch generation**: use multiprocessing to slice many images faster.
* **Memory efficiency in Jupyter**: avoid `Image.show()`; use `display()` or save to file and display thumbnails. Use thumbnails when previewing large images.

---

# 7) Tips for Jupyter / data rate limit issues

* Use `IPython.display.display()` instead of repeated `.show()`.
* Use `.thumbnail()` to create smaller previews rather than full-size images.

  ```python
  img_copy = img.copy()
  img_copy.thumbnail((400,400))
  display(img_copy)
  ```
* Do not render many images at once — show a single collage preview (see `create_shuffled_collage`) instead.
* Save intermediate images to disk rather than keeping many large PIL objects in memory.

---

# 8) Troubleshooting & common questions

* **Pieces misaligned**: ensure integer division logic or compute piece sizes from floats and round carefully; include remainders in last row/col.
* **Transparency lost**: call `convert("RGBA")` before operations and use `mask=tile` in `paste`.
* **Tkinter images blank**: keep references to `PhotoImage` objects (store as list or attribute).
* **Shuffled sliding puzzle unsolvable**: use `is_solvable()` function above.

---