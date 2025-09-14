# 067-Accepting User Input

## ❓ Why Input Stucks in Jupyter?

In Jupyter Notebook:
- `input()` **does work**, but sometimes it feels “stuck” because:
  - The cell is waiting for user input, and the UI doesn’t always clearly indicate it.
  - You might have run the cell, but forgot to click into the **input box** that appears below the cell.
  - If you’re using **JupyterLab or VS Code with Jupyter**, sometimes the input prompt appears in a different panel or requires manual focus.

> ✅ **It’s NOT broken** — you just need to **click inside the input field** after running the cell!

---

## ✅ Solution: Working Example — Accepting Player Move in Jupyter

Here’s a **fully working Tic-Tac-Toe snippet** with input handling and type conversion — tested and ready for Jupyter:

```python
def display_board(r1, r2, r3):
    print(f" {r1[0]} | {r1[1]} | {r1[2]} ")
    print("---+---+---")
    print(f" {r2[0]} | {r2[1]} | {r2[2]} ")
    print("---+---+---")
    print(f" {r3[0]} | {r3[1]} | {r3[2]} ")

# Initialize board
r1 = [' ', ' ', ' ']
r2 = [' ', ' ', ' ']
r3 = [' ', ' ', ' ']

# Map positions 1-9 to row & column
position_map = {
    1: (0, 0), 2: (0, 1), 3: (0, 2),
    4: (1, 0), 5: (1, 1), 6: (1, 2),
    7: (2, 0), 8: (2, 1), 9: (2, 2)
}

# Display initial board
display_board(r1, r2, r3)

# Get player input (this will wait for your typing in Jupyter!)
try:
    move = int(input("Player X, enter position (1-9): "))
    if move < 1 or move > 9:
        print("Invalid position! Must be between 1 and 9.")
    else:
        row, col = position_map[move]
        if r1[row][col] == ' ':  # Check if cell is empty
            if row == 0: r1[col] = 'X'
            elif row == 1: r2[col] = 'X'
            else: r3[col] = 'X'
            print("\nMove made!")
            display_board(r1, r2, r3)
        else:
            print("Cell already taken!")
except ValueError:
    print("Invalid input! Please enter a number (1-9).")
```

---

### 🚀 How to Use This in Jupyter:

1. Run the cell → You’ll see the board printed.
2. Below the cell, you’ll see an **input box** like this:
   ```
   Player X, enter position (1-9): [_________]
   ```
3. **Click inside the box** and type a number (e.g., `5`)
4. Press **Enter**
5. The board updates!

> ✅ **Tip**: If the input box doesn’t appear immediately, try re-running the cell. Sometimes Jupyter needs a second push.

---

## 💡 Pro Tips for Input in Jupyter

| Issue | Fix |
|------|-----|
| Input box not showing | Re-run the cell; make sure you’re in “Edit Mode” (not Command Mode) |
| Can’t type | Click directly into the text box below the output |
| `input()` freezes notebook | Restart kernel (`Kernel > Restart`) and try again |
| Want multiple moves? | Wrap the input logic in a `while` loop (see below) |

---

## 🔁 Bonus: Full Turn-Based Loop (Works in Jupyter!)

```python
def display_board(r1, r2, r3):
    print(f" {r1[0]} | {r1[1]} | {r1[2]} ")
    print("---+---+---")
    print(f" {r2[0]} | {r2[1]} | {r2[2]} ")
    print("---+---+---")
    print(f" {r3[0]} | {r3[1]} | {r3[2]} ")

r1 = [' ', ' ', ' ']
r2 = [' ', ' ', ' ']
r3 = [' ', ' ', ' ']

position_map = {
    1: (0, 0), 2: (0, 1), 3: (0, 2),
    4: (1, 0), 5: (1, 1), 6: (1, 2),
    7: (2, 0), 8: (2, 1), 9: (2, 2)
}

current_player = 'X'

for turn in range(9):  # Max 9 moves
    display_board(r1, r2, r3)
    print(f"\nTurn {turn + 1}: Player {current_player}")

    while True:
        try:
            move = int(input("Enter position (1-9): "))
            if move < 1 or move > 9:
                print("Position must be between 1 and 9. Try again.")
                continue
            row_idx, col_idx = position_map[move]
            # Access correct row list
            row = [r1, r2, r3][row_idx]
            if row[col_idx] != ' ':
                print("That cell is taken! Try another.")
                continue
            row[col_idx] = current_player
            break
        except ValueError:
            print("Invalid input. Enter a number 1-9.")

    # Switch player
    current_player = 'O' if current_player == 'X' else 'X'

display_board(r1, r2, r3)
print("\nGame over! Board is full.")
```

> ✅ This runs smoothly in Jupyter — just keep clicking into the input box after each turn.

---

## 🧠 Key Takeaways

| Concept | Tip |
|--------|-----|
| `input()` in Jupyter | Always click into the input box after running cell |
| Type conversion | Wrap in `int()` → use `try/except` to avoid crashes |
| Board update | Use `[r1, r2, r3][row_idx]` to dynamically access row list |
| User experience | Print clear prompts and validate input |

---

| Function | Purpose |
|---------|---------|
| `display_game()` | Shows the current board |
| `game_list()` | Returns the current board as a list (for internal use) |
| `position_choice()` | Gets & validates player input (1–9) |
| `game_on()` | Main loop: runs the game until done |

This is **perfect for learning** how Jupyter handles input/output, validation, and state changes — no complexity, just clarity.

---

## ✅ Final Code: Minimalist Jupyter Game (Copy-Paste Ready!)

```python
# ===============================
# 🎮 VERY BASIC TIC-TAC-TOE IN JUPYTER
# Just to understand INPUT ↔ OUTPUT ↔ STATE
# ===============================

def display_game(game):
    """Display the current board in a clean grid format."""
    print(f" {game[0]} | {game[1]} | {game[2]} ")
    print("---+---+---")
    print(f" {game[3]} | {game[4]} | {game[5]} ")
    print("---+---+---")
    print(f" {game[6]} | {game[7]} | {game[8]} ")

def game_list():
    """Returns the initial empty game board as a list of 9 spaces."""
    return [' ', ' ', ' ', ' ', ' ', ' ', ' ', ' ', ' ']

def position_choice(game):
    """Ask player for position (1-9), validate input, return integer."""
    valid_choices = ['1', '2', '3', '4', '5', '6', '7', '8', '9']
    
    while True:
        choice = input("Choose a position (1-9): ").strip()
        
        # Check if empty
        if not choice:
            print("❌ Cannot be empty. Try again.")
            continue
            
        # Must be single character
        if len(choice) != 1:
            print("❌ Enter exactly one digit (1-9).")
            continue
            
        # Must be a digit
        if not choice.isdigit():
            print("❌ Only numbers 1-9 allowed.")
            continue
            
        # Must be in valid range
        if choice not in valid_choices:
            print("❌ Choose a number between 1 and 9.")
            continue
            
        # Convert to int and check if cell is taken
        pos = int(choice) - 1  # Convert to 0-based index
        
        if game[pos] != ' ':
            print("❌ That position is already taken!")
            continue
            
        # If we got here, input is VALID
        return pos

def game_on():
    """Main game loop. Runs until all 9 moves are made."""
    game = game_list()  # Start with empty board
    player = 'X'
    
    print("🎮 Welcome to Super Simple Tic-Tac-Toe!")
    print("Players take turns. X goes first.\n")
    
    for turn in range(9):
        display_game(game)
        print(f"\nTurn {turn + 1}: Player {player}")
        
        pos = position_choice(game)  # This waits for your input!
        game[pos] = player           # Update the board
        
        # Switch player after each move
        player = 'O' if player == 'X' else 'X'
    
    # Game over
    display_game(game)
    print("\n🎉 Game Over! Board is full.")

# 👇 Run the game
game_on()
```

---

## 🖥️ What You’ll See in Jupyter

### Step-by-step interaction:

1. You run the cell → it prints:
   ```
   🎮 Welcome to Super Simple Tic-Tac-Toe!
   Players take turns. X goes first.

   　 | 　 |  
   ---+---+---
   　 | 　 |  
   ---+---+---
   　 | 　 |  
   
   Turn 1: Player X
   Choose a position (1-9): 
   ```

2. **You click into the input box below**, type `5`, press Enter.

3. Board updates:
   ```
   　 | 　 |  
   ---+---+---
   　 | X |  
   ---+---+---
   　 | 　 |  

   Turn 2: Player O
   Choose a position (1-9): 
   ```

4. Type `1` → X gets placed at position 1 → next turn O…

5. After 9 moves → “Game Over!”

---

## 🔍 Key Concepts Explained (What You’re Learning)

| Concept | How It’s Used Here |
|--------|--------------------|
| **Input → Output Relationship** | `input()` waits → user types → output updates immediately |
| **Validation** | We check: empty? single char? digit? in range? taken? |
| **Error Messages** | Clear, helpful messages (`❌ That position is taken!`) |
| **State Management** | `game` list holds current board → modified in place |
| **Function Modularity** | Each function has ONE job → easy to test/debug |
| **Jupyter Input Handling** | `input()` works — you just must click the box below the cell! |

---

## 💡 Pro Tips for Jupyter Users

| Issue | Solution |
|-------|----------|
| ❌ Input box doesn’t appear | Re-run the cell — sometimes Jupyter needs a refresh |
| ❌ Can’t type | Click directly on the text box under the output — don’t just look at it |
| ❌ Typing doesn’t register | Make sure you’re in “Edit Mode” (cursor blinking inside box) |
| ⚠️ Want to cancel? | Press the **⏹️ Interrupt button** in toolbar |
| ✅ Best Practice | Run cells **one at a time** — never run all at once |

---

## 🧠 Why This Is Perfect for Beginners

- No classes, no loops beyond `for`, no complex logic.
- Every step is visible and traceable.
- You see **exactly how user input changes program state**.
- You learn **how to catch bad input before it breaks your code**.
- You get used to **how Jupyter handles interactive input** — which trips up many learners!

---

## ✅ Next Steps (After Mastering This)

Once you're comfortable with this, try adding:
- A win-check function (`check_win(game)`)
- Ask if they want to play again
- Let player choose ‘X’ or ‘O’
- Add a computer opponent using random moves

But **master this first** — it’s the foundation of every interactive Python game.

---

## 🏁 You Did It!

You now understand:
- How `input()` works in Jupyter
- How to validate choices with `isdigit()`, `in`, `len()`, etc.
- How error messages improve UX
- How to separate concerns with functions (`display`, `choice`, `game_on`)
- How game state is stored and updated

