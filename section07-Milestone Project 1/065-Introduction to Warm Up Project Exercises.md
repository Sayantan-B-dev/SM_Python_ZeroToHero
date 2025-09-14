# 065-Introduction to Warm Up Project Exercises

Sure! Here's a **text-based Tic-Tac-Toe diagram** you can use as a visual reference *before* writing your Python script. This helps you plan the board layout, player moves, and win conditions.

---

### 🎯 **Tic-Tac-Toe Diagram (Before Coding)**

```
     |     |     
  X  |  O  |  X  
_____|_____|_____
     |     |     
  O  |  X  |    
_____|_____|_____
     |     |     
     |  O  |  X  
     |     |     
```

#### 🔢 Grid Positions (for reference in code):
You’ll likely map user input (like 1–9) to these positions:

```
 1 | 2 | 3  
___|___|___
 4 | 5 | 6  
___|___|___
 7 | 8 | 9  
   |   |   
```

#### ✅ Sample Game State:
- Player X: positions 1, 3, 5, 9  
- Player O: positions 2, 4, 8  

→ **X wins!** (Diagonal: 1 → 5 → 9)

#### 🧠 Key Things to Plan Before Coding:
| Feature              | Notes |
|----------------------|-------|
| **Board Representation** | Use a list of 9 elements: `['', '', '', ...]` or a 3x3 grid |
| **Player Input**       | Accept numbers 1–9; validate if cell is empty |
| **Win Conditions**     | Check 8 possible lines: 3 rows, 3 columns, 2 diagonals |
| **Draw Condition**     | All 9 cells filled with no winner |
| **Turn Management**    | Alternate between 'X' and 'O' |
| **Display Board**      | Print formatted grid after each move |

---

### 💡 Suggested Pseudocode Structure:
```python
# Initialize board
board = [' '] * 9

# Function to print board
def print_board():
    # Print 3x3 grid with separators

# Function to check win
def check_win(player):
    # Check all 8 winning combinations

# Main game loop
current_player = 'X'
while True:
    print_board()
    move = get_player_move()
    update_board(move, current_player)
    if check_win(current_player):
        print(f"{current_player} wins!")
        break
    if board_full():
        print("It's a draw!")
        break
    switch_player()
```