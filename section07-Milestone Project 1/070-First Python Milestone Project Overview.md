# 070-First Python Milestone Project Overview

## 🧭 PART 1: GAME FLOWCHART (Visual Logic)

```
START
  │
  ▼
Initialize empty board (list of 9 spaces)
  │
  ▼
Display board (print formatted grid)
  │
  ▼
WHILE game is still running:
  │
  ├── Ask Player X for move (1-9)
  │      │
  │      └── Validate input: digit? 1-9? spot empty?
  │             │
  │             └── If invalid → show error → ask again
  │
  ├── Place 'X' on board at chosen position
  │
  ├── Display updated board
  │
  ├── Check if X won → if YES → "X WINS!" → break
  │
  ├── Check if board is full → if YES → "IT'S A TIE!" → break
  │
  ├── Ask Player O for move (same validation!)
  │
  ├── Place 'O' on board
  │
  ├── Display updated board
  │
  ├── Check if O won → if YES → "O WINS!" → break
  │
  └── Check if board is full → if YES → "IT'S A TIE!" → break
  │
▼
Ask: "Do you want to play again? (y/n)"
  │
  └── If 'y' → restart game
  └── If 'n' → "Thanks for playing!" → END
```

> 💡 This is your **roadmap**. Every function you write should serve one of these steps.

---

## 📦 PART 2: FUNCTION DESIGN & PURPOSES

| Function | Purpose | Input | Output |
|--------|---------|-------|--------|
| `display_board(board)` | Print the board in 3x3 grid format | List of 9 elements | Prints formatted board |
| `player_input()` | Get valid player move (1–9), validate it | None | Returns integer (1–9) |
| `place_marker(board, marker, position)` | Put 'X' or 'O' on board at position | board, marker ('X'/'O'), position (int) | Modifies board in-place |
| `win_check(board, mark)` | Check if a player has won | board, mark ('X' or 'O') | Returns `True`/`False` |
| `full_board_check(board)` | Is the board completely filled? | board | Returns `True` if full, else `False` |
| `replay()` | Ask if players want to play again | None | Returns `True` if yes, `False` if no |
| `tic_tac_toe()` | Main game loop — calls all above functions | None | Runs entire game |

> ✅ Each function does **ONE thing well** — that’s clean code!

---

## 📜 PART 3: PSEUDO-CODE (Step-by-Step Plan)

```plaintext
BEGIN TicTacToe Game

    WHILE True:  # Outer loop for replaying
        Initialize board = [' '] * 9
        Set current_player = 'X'

        WHILE True:  # Inner loop for one game
            DISPLAY BOARD

            GET VALID MOVE from current_player using player_input()
            PLACE MARKER on board at that position

            IF win_check(board, current_player):
                DISPLAY BOARD
                PRINT f"{current_player} WINS!"
                BREAK

            IF full_board_check(board):
                DISPLAY BOARD
                PRINT "IT'S A TIE!"
                BREAK

            SWITCH PLAYER (X ↔ O)

        END WHILE

        IF replay() == False:
            PRINT "Thanks for playing!"
            BREAK

    END WHILE

END
```

> ✅ This pseudo-code is your **blueprint**. Write each line as a real Python function.

---

## 🔢 PART 4: ALGORITHM DETAILS (How It Works)

### 1. **Board Representation**
Use a **list of 9 strings**:
```python
board = [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' ', ' ']
```
Map positions like a numpad:

```
 7 | 8 | 9
---+---+---
 4 | 5 | 6
---+---+---
 1 | 2 | 3
```

> ⚠️ Important: In code, index 0 = position 1, index 1 = position 2, ..., index 8 = position 9  
> So when user types `5`, use index `4`.

### 2. **Win Conditions (8 possible ways)**
Check these combinations for same marker:

```python
# Rows
[0,1,2], [3,4,5], [6,7,8]
# Columns
[0,3,6], [1,4,7], [2,5,8]
# Diagonals
[0,4,8], [2,4,6]
```

Example check:
```python
if board[0] == board[1] == board[2] == marker:
    return True
```

### 3. **Input Validation Rules**
For `player_input()`:
- Must be a string of digits (`isdigit()`)
- Must be exactly 1 character long
- Must be between `'1'` and `'9'`
- Position must be empty (`board[pos-1] == ' '`)

### 4. **Game Loop Logic**
- Use `while not win and not tie:` → keep asking for moves.
- Alternate players with: `current_player = 'O' if current_player == 'X' else 'X'`

---

## 🛠️ PART 5: FULL PYTHON IMPLEMENTATION (Copy-Paste Ready for Jupyter)

```python
from IPython.display import clear_output

# =============================
# 🎮 TIC TAC TOE — COMPLETE SOLUTION
# =============================

def display_board(board):
    clear_output()  # Clears previous output in Jupyter
    print(f" {board[6]} | {board[7]} | {board[8]} ")
    print("---+---+---")
    print(f" {board[3]} | {board[4]} | {board[5]} ")
    print("---+---+---")
    print(f" {board[0]} | {board[1]} | {board[2]} ")

def player_input():
    while True:
        choice = input("Choose a position (1-9): ").strip()
        if not choice.isdigit():
            print("❌ Please enter a number.")
        elif len(choice) != 1:
            print("❌ Enter only one digit.")
        elif choice not in '123456789':
            print("❌ Choose a number between 1 and 9.")
        else:
            pos = int(choice) - 1  # Convert to 0-based index
            if board[pos] != ' ':
                print("❌ That position is taken!")
            else:
                return pos

def place_marker(board, marker, position):
    board[position] = marker

def win_check(board, mark):
    # All winning combinations
    return (
        (board[6] == board[7] == board[8] == mark) or  # top
        (board[3] == board[4] == board[5] == mark) or  # middle
        (board[0] == board[1] == board[2] == mark) or  # bottom
        (board[6] == board[3] == board[0] == mark) or  # left
        (board[7] == board[4] == board[1] == mark) or  # center
        (board[8] == board[5] == board[2] == mark) or  # right
        (board[6] == board[4] == board[2] == mark) or  # diag1
        (board[8] == board[4] == board[0] == mark)     # diag2
    )

def full_board_check(board):
    return ' ' not in board

def replay():
    while True:
        answer = input("\nPlay again? (y/n): ").lower().strip()
        if answer in ['y', 'yes']:
            return True
        elif answer in ['n', 'no']:
            return False
        else:
            print("Please type 'y' or 'n'.")

def tic_tac_toe():
    print("Welcome to Tic Tac Toe!")
    
    while True:
        # Reset board
        board = [' '] * 9
        current_player = 'X'
        game_on = True
        
        while game_on:
            display_board(board)
            print(f"\nPlayer {current_player}'s turn")
            
            position = player_input()
            place_marker(board, current_player, position)
            
            if win_check(board, current_player):
                display_board(board)
                print(f"\n🎉 {current_player} WINS!")
                game_on = False
            elif full_board_check(board):
                display_board(board)
                print("\n🤝 It's a tie!")
                game_on = False
            else:
                current_player = 'O' if current_player == 'X' else 'X'
        
        if not replay():
            print("\n👋 Thanks for playing!")
            break

# 👇 RUN THE GAME
tic_tac_toe()
```

---

## ✅ KEY HINTS FROM YOUR INSTRUCTIONS — ALL COVERED

| Your Hint | How We Did It |
|----------|----------------|
| “Store markers in a list” | ✅ `board = [' '] * 9` |
| “Print actual board, not just list” | ✅ `display_board()` uses formatting |
| “Use `clear_output()`” | ✅ Imported and used inside `display_board()` |
| “Take input with `input()`” | ✅ `player_input()` handles it safely |
| “Validate input” | ✅ Checks `isdigit()`, length, range, empty cell |
| “Check win with row/column/diagonal” | ✅ 8 conditions in `win_check()` |
| “Check tie with full board” | ✅ `full_board_check()` |
| “Use while loop” | ✅ Two nested `while` loops: replay + game |
| “Use boolean flags” | ✅ `game_on = True/False` |
| “Ask to replay” | ✅ `replay()` function returns `True/False` |

---

## 🧪 TESTING TIPS FOR JUPYTER

| Action | Tip |
|-------|-----|
| Run cell and nothing happens | Click the **input box below** after `input()` appears |
| Can’t see board updates | Make sure `clear_output()` is called before printing new board |
| Error: `NameError: name 'clear_output' is not defined` | Add this at top: `from IPython.display import clear_output` |
| Want to reset everything | Go to `Kernel > Restart & Clear Output` |

---

## 💡 BONUS: EXTENSIONS (After You Finish!)

Once your game works perfectly, try adding:
- 🤖 **Computer AI** (random move)
- 🏆 **Score tracker** across multiple games
- 🎨 **Colorful output** with `colorama` (advanced)
- 📱 **GUI version** with `tkinter` (next project!)

---
