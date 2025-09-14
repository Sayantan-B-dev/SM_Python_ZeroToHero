# 066-Displaying Information

### ✅ Your Original Code (with minor formatting fix):

```python
def display(r1, r2, r3):
    print(r1)
    print(r2)
    print(r3)

r1 = [' ', ' ', ' ']
r2 = [' ', ' ', ' ']
r3 = [' ', ' ', ' ']

display(r1, r2, r3)
print("-" * 10)  # Separator for clarity

r2[1] = 'X'
display(r1, r2, r3)
```

#### 🔍 Output:
```
[' ', ' ', ' ']
[' ', ' ', ' ']
[' ', ' ', ' ']
----------
[' ', ' ', ' ']
[' ', 'X', ' ']
[' ', ' ', ' ']
```

> ✅ This works! But the output isn’t very “Tic-Tac-Toe-like” yet — it shows Python lists. Let’s improve the display!

---

### 🎯 Improved Version: Pretty-Printed Board (Like Real Tic-Tac-Toe!)

Replace the `display()` function with this version to show a grid that looks like a real game board:

```python
def display(r1, r2, r3):
    print(f" {r1[0]} | {r1[1]} | {r1[2]} ")
    print("---+---+---")
    print(f" {r2[0]} | {r2[1]} | {r2[2]} ")
    print("---+---+---")
    print(f" {r3[0]} | {r3[1]} | {r3[2]} ")

# Initialize empty board
r1 = [' ', ' ', ' ']
r2 = [' ', ' ', ' ']
r3 = [' ', ' ', ' ']

display(r1, r2, r3)
print("---------")  # Visual separator

# Make a move
r2[1] = 'X'
display(r1, r2, r3)
```

#### 🖥️ Output:
```
   |   |   
---+---+---
   | X |   
---+---+---
   |   |   
---------
```

> 💡 Now it looks like an actual Tic-Tac-Toe board! Much more intuitive for players.

---

### 🧠 Why This Matters

| Feature | Benefit |
|--------|---------|
| **Formatted output** | Makes the game visually recognizable |
| **Separator lines** | Helps users distinguish rows and columns |
| **Clear structure** | Easy to extend later with player input, win checks, etc. |

---

### 🔜 Next Steps (What You Can Add Next):

1. **Accept user input** (e.g., ask for position 1–9)
2. Map positions to `[r1[0], r1[1], ..., r3[2]]` like:
   ```
   1 | 2 | 3
   4 | 5 | 6
   7 | 8 | 9
   ```
3. Add turn-based logic (`'X'` and `'O'` alternating)
4. Check for wins (rows, columns, diagonals)
5. Loop until game ends

---

### 💡 Bonus: Position Mapping Example

```python
position_map = {
    1: (0, 0), 2: (0, 1), 3: (0, 2),
    4: (1, 0), 5: (1, 1), 6: (1, 2),
    7: (2, 0), 8: (2, 1), 9: (2, 2)
}
```

Then you can do:
```python
row, col = position_map[5]  # → (1,1) → r2[1]
r2[1] = 'X'
```

---