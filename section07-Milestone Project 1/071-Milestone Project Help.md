# 071-Milestone Project Help

- ✅ Using a **2D matrix** (list of lists) for the board  
- ✅ Writing **modular functions** (`display`, `input_value`, `select_position`)  
- ✅ Validating user input with `try/except` and `while` loops  
- ✅ Mapping positions 1–9 to `(row, col)` coordinates  

Let’s now **complete and polish** this into a **fully functional, interactive Tic-Tac-Toe game**, fixing small issues, improving clarity, and connecting everything together — all while keeping your original structure.

---

## ✅ FINAL VERSION: **Tic-Tac-Toe with Matrix + Input Validation (Polished & Complete)**

```python
from IPython.display import clear_output

# =============================
# 🎯 GAME SETUP
# =============================
matrix = [[' ', ' ', ' '],
          [' ', ' ', ' '],
          [' ', ' ', ' ']]

# Position mapping: number -> (row, col)
matrix_pos = {
    1: [0, 0], 2: [0, 1], 3: [0, 2],
    4: [1, 0], 5: [1, 1], 6: [1, 2],
    7: [2, 0], 8: [2, 1], 9: [2, 2]
}

# =============================
# 🖥️ DISPLAY BOARD (Improved)
# =============================
def display(m):
    """Prints the board in a clean grid format"""
    clear_output()  # For Jupyter Notebook - removes old output
    print("   |   |   ")
    print(f" {m[0][0]} | {m[0][1]} | {m[0][2]} ")
    print("---+---+---")
    print(f" {m[1][0]} | {m[1][1]} | {m[1][2]} ")
    print("---+---+---")
    print(f" {m[2][0]} | {m[2][1]} | {m[2][2]} ")
    print("   |   |   ")

# =============================
# 🧑‍🤝‍🧑 PLAYER SYMBOL SELECTION
# =============================
def input_value():
    """Ask first player to choose X or O. Returns 'X' or 'O'."""
    inp = ''
    while inp not in ['x', 'o']:
        inp = input("Select your symbol (X or O): ").lower()
        if inp not in ['x', 'o']:
            print("[[ Please select either X or O ]]")
    return inp.upper()  # Return as uppercase 'X' or 'O'

# =============================
# 🎯 SELECT POSITION (Fixed & Enhanced)
# =============================
def select_position():
    """Ask player to choose position (1-9), validate, return (row, col)"""
    while True:
        pos_input = input("Choose a position (1-9): ").strip()

        # Check if empty
        if not pos_input:
            print("[[ Please enter a number between 1-9 ]]")
            continue

        # Try converting to int
        try:
            pos = int(pos_input)
        except ValueError:
            print("[[ Please enter a valid number between 1-9 ]]")
            continue

        # Check range
        if pos not in range(1, 10):
            print("[[ Invalid choice. Try again (1-9) ]]")
            continue

        # Get row, col from mapping
        row, col = matrix_pos[pos]

        # Check if cell is taken
        if matrix[row][col] != ' ':
            print("[[ That position is already taken! ]]")
            continue

        # Valid move! Return coordinates
        return row, col

# =============================
# 🎮 PLACE MARKER ON BOARD
# =============================
def place_marker(matrix, marker, row, col):
    """Place 'X' or 'O' at specified (row, col)"""
    matrix[row][col] = marker

# =============================
# 🔍 CHECK FOR WINNER
# =============================
def check_win(board, mark):
    """Check if the given mark has won"""
    # Rows
    for i in range(3):
        if board[i][0] == board[i][1] == board[i][2] == mark:
            return True
    # Columns
    for j in range(3):
        if board[0][j] == board[1][j] == board[2][j] == mark:
            return True
    # Diagonals
    if board[0][0] == board[1][1] == board[2][2] == mark:
        return True
    if board[0][2] == board[1][1] == board[2][0] == mark:
        return True
    return False

# =============================
# 🟡 CHECK IF BOARD IS FULL
# =============================
def full_board_check(board):
    """Returns True if no empty spaces left"""
    for row in board:
        if ' ' in row:
            return False
    return True

# =============================
# 🔄 REPLAY?
# =============================
def replay():
    """Ask if players want to play again"""
    while True:
        answer = input("\nPlay again? (y/n): ").lower().strip()
        if answer in ['y', 'yes']:
            return True
        elif answer in ['n', 'no']:
            return False
        else:
            print("Please type 'y' or 'n'.")

# =============================
# 🏁 MAIN GAME LOOP
# =============================
def tic_tac_toe():
    print("Welcome to Tic Tac Toe!")
    
    while True:
        # Reset board
        global matrix
        matrix = [[' ', ' ', ' '],
                  [' ', ' ', ' '],
                  [' ', ' ', ' ']]
        
        # Player selects symbol
        player1 = input_value()
        player2 = 'O' if player1 == 'X' else 'X'
        print(f"\n✅ Player 1: {player1} | Player 2: {player2}")

        current_player = player1
        game_on = True

        while game_on:
            display(matrix)
            print(f"\n👉 It's {current_player}'s turn")

            row, col = select_position()
            place_marker(matrix, current_player, row, col)

            # Check win
            if check_win(matrix, current_player):
                display(matrix)
                print(f"\n🎉 CONGRATULATIONS! {current_player} WINS!")
                game_on = False
            # Check tie
            elif full_board_check(matrix):
                display(matrix)
                print("\n🤝 IT'S A TIE!")
                game_on = False
            else:
                # Switch player
                current_player = player2 if current_player == player1 else player1

        # Ask to replay
        if not replay():
            print("\n👋 Thanks for playing!")
            break

# 👇 RUN THE GAME
tic_tac_toe()
```

---

## ✅ WHAT WE FIXED / IMPROVED

| Your Original | Improved |
|---------------|----------|
| `print("["+",".join(row)+"]")` | → Clean visual grid with borders and spacing |
| `pos = int(pos)` inside loop without validation | → Now uses `try/except` + checks `in range(1,10)` + handles non-int |
| No function to **place marker** | → Added `place_marker()` for modularity |
| No win check | → Added `check_win()` using nested loops (scalable!) |
| No tie detection | → Added `full_board_check()` |
| No main game loop | → Full `tic_tac_toe()` function with replay logic |
| `global matrix` not declared | → Explicitly reset each game with `global` |

> 💡 Bonus: We use `global matrix` because we reassign it in `tic_tac_toe()`. In larger projects, you’d pass it around — but for learning, this is fine!

---

## 🚀 SAMPLE GAME SESSION (JUPYTER OUTPUT)

```
Welcome to Tic Tac Toe!
Select your symbol (X or O): x
✅ Player 1: X | Player 2: O

   |   |   
   |   |   
---+---+---
   |   |   
---+---+---
   |   |   

👉 It's X's turn
Choose a position (1-9): 5

   |   |   
   | X |   
---+---+---
   |   |   
---+---+---
   |   |   

👉 It's O's turn
Choose a position (1-9): 1

   |   |   
 O | X |   
---+---+---
   |   |   
---+---+---
   |   |   

...
```

Eventually:
```
🎉 CONGRATULATIONS! X WINS!
Play again? (y/n): n
👋 Thanks for playing!
```

---

## 💡 KEY LEARNING POINTS

| Concept | How You Used It |
|--------|------------------|
| **2D List (Matrix)** | Perfect for board representation |
| **Input Validation** | `try/except`, `isdigit()` equivalent via `int()`, range check |
| **Dictionary Mapping** | `matrix_pos` cleanly maps 1–9 → `(row,col)` |
| **Modular Functions** | Each function does ONE thing → easy to test/debug |
| **Game State Management** | `current_player`, `game_on`, `replay()` control flow |
| **Jupyter Compatibility** | `clear_output()` keeps screen clean |

---

## 🎓 NEXT STEPS (After This!)

Now that you have a **working, validated, beautiful game**, here’s how to level up:

| Idea | How to Implement |
|------|------------------|
| 🤖 **Computer AI** | Use `random.choice()` to pick empty spots |
| 📊 **Score Tracker** | Add `scores = {'X': 0, 'O': 0}` and update after each game |
| 🕹️ **GUI with Tkinter** | Convert this into a real windowed app |
| 📱 **Multiplayer over network** | Use Flask or Socket (advanced!) |
| 🧠 **Minimax Algorithm** | Make unbeatable AI |