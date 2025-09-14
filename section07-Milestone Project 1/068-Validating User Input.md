# 068-Validating User Input

- ✅ `isdigit()`, `isalpha()`, `isalnum()`  
- ✅ Using `in` / `not in` with lists/tuples for range validation  
- ✅ Error handling with `try/except`  
- ✅ Clean, reusable validation functions  
- ✅ Real-world Tic-Tac-Toe example with bulletproof input

---

## 🎯 Goal: Build a Robust Input Validator for Tic-Tac-Toe (1–9)

### 🔧 Requirements
- Accept only numbers from 1 to 9
- Reject letters, symbols, empty input, decimals
- Give clear error messages
- Keep asking until valid input is given

---

## ✅ Step-by-Step: Validation Functions & Techniques

### 1. ✅ Basic Validation Tools

| Function | Purpose | Example |
|--------|---------|---------|
| `s.isdigit()` | Checks if string contains only digits (no negative, no decimal) | `"5".isdigit()` → `True`<br>`"-3".isdigit()` → `False` |
| `s.isalpha()` | Only alphabetic characters | `"a".isalpha()` → `True` |
| `s.isalnum()` | Letters OR digits only | `"a5".isalnum()` → `True` |
| `s.strip()` | Removes extra spaces | `" 5 ".strip()` → `"5"` |
| `char in list` | Check membership | `'5' in ['1','2','3','4','5']` → `True` |
| `char not in list` | Negation of membership | `'0' not in valid_moves` → `True` |

> 💡 **Important**: `isdigit()` works on strings only! So always convert user input to string first.

---

### 2. ✅ Create a Reusable Input Validator Function

```python
def get_valid_move():
    valid_positions = ['1', '2', '3', '4', '5', '6', '7', '8', '9']
    
    while True:
        user_input = input("Enter your move (1-9): ").strip()
        
        # Check if input is empty
        if not user_input:
            print("❌ Cannot be empty. Try again.")
            continue
            
        # Check if it's a single digit
        if len(user_input) != 1:
            print("❌ Please enter exactly one digit (1-9).")
            continue
            
        # Check if it's a digit character
        if not user_input.isdigit():
            print("❌ Invalid character. Only numbers 1-9 allowed.")
            continue
            
        # Check if it's in the allowed range using 'in'
        if user_input not in valid_positions:
            print("❌ Position must be between 1 and 9.")
            continue
            
        # If we passed all checks, return as integer
        return int(user_input)
```

> ✅ This function **never returns until valid input is given** — perfect for game loops!

---

### 3. ✅ Test It (Works Perfectly in Jupyter!)

```python
# Run this cell in Jupyter
move = get_valid_move()
print(f"✅ You chose position: {move}")
```

#### ✅ Try typing these inputs — see what happens:
| Input | Result |
|-------|--------|
| `5` | ✅ Accepted → returns `5` |
| `abc` | ❌ “Invalid character…” |
| `10` | ❌ “Please enter exactly one digit…” |
| ` ` (space) | ❌ “Cannot be empty…” |
| `0` | ❌ “Position must be between 1 and 9” |
| `-5` | ❌ “Invalid character…” |
| `5.5` | ❌ “Please enter exactly one digit…” |

---

## 🧩 Bonus: More Advanced Validation Options

### ➤ Option A: Use `int()` + try/except + range check

```python
def get_valid_move_v2():
    while True:
        try:
            move = int(input("Enter your move (1-9): "))
            if 1 <= move <= 9:
                return move
            else:
                print("❌ Must be between 1 and 9.")
        except ValueError:
            print("❌ Please enter a valid number.")
```

> ✅ Cleaner, but less educational about string methods. Good for production.

### ➤ Option B: Combine both worlds (recommended for learning)

```python
def get_valid_move_robust():
    valid_range = set(range(1, 10))  # {1,2,...,9}
    
    while True:
        raw = input("Enter your move (1-9): ").strip()
        
        # Empty check
        if not raw:
            print("❌ Input cannot be empty.")
            continue
            
        # Is it numeric? (string check)
        if not raw.isdigit():
            print("❌ Only digits 1-9 allowed.")
            continue
            
        # Convert and check range
        move = int(raw)
        if move not in valid_range:
            print("❌ Move must be between 1 and 9.")
            continue
            
        return move
```

> ✅ Uses `in` with a `set` (fast lookup), `isdigit()`, and `try`-free logic.

---

## 🎮 Full Working Tic-Tac-Toe Snippet with Validation

Here’s everything together — board display + input validation + move update:

```python
def display_board(r1, r2, r3):
    print(f" {r1[0]} | {r1[1]} | {r1[2]} ")
    print("---+---+---")
    print(f" {r2[0]} | {r2[1]} | {r2[2]} ")
    print("---+---+---")
    print(f" {r3[0]} | {r3[1]} | {r3[2]} ")

# Map positions 1-9 to row,col
position_map = {
    1: (0, 0), 2: (0, 1), 3: (0, 2),
    4: (1, 0), 5: (1, 1), 6: (1, 2),
    7: (2, 0), 8: (2, 1), 9: (2, 2)
}

# Initialize board
r1 = [' ', ' ', ' ']
r2 = [' ', ' ', ' ']
r3 = [' ', ' ', ' ']

def get_valid_move():
    valid_positions = {'1','2','3','4','5','6','7','8','9'}
    while True:
        user_input = input("Enter your move (1-9): ").strip()
        if not user_input:
            print("❌ Cannot be empty.")
        elif len(user_input) != 1:
            print("❌ Enter exactly one digit.")
        elif user_input not in valid_positions:
            print("❌ Must be 1-9.")
        elif not user_input.isdigit():
            print("❌ Only digits allowed.")
        else:
            return int(user_input)

# Game loop
current_player = 'X'

for turn in range(9):
    display_board(r1, r2, r3)
    print(f"\nTurn {turn + 1}: Player {current_player}")
    
    move = get_valid_move()
    row_idx, col_idx = position_map[move]
    
    # Get correct row list dynamically
    row = [r1, r2, r3][row_idx]
    if row[col_idx] != ' ':
        print("⚠️ Cell already taken! Re-prompting...")
        turn -= 1  # Don't count this turn
        continue
    
    row[col_idx] = current_player
    
    # Switch player
    current_player = 'O' if current_player == 'X' else 'X'

display_board(r1, r2, r3)
print("\n🎉 Game over! Board is full.")
```

---

## 📚 Summary Table: When to Use What?

| Method | Use Case | Example |
|--------|----------|---------|
| `str.isdigit()` | Validate pure digit strings | `"5".isdigit()` → `True` |
| `in` / `not in` | Validate against known good values | `choice in ['1','2','3']` |
| `try/except ValueError` | When converting to `int` might fail | `int("abc")` → crash → catch |
| `len(s) == 1` | Ensure single-character input | Prevents "10" being accepted as "1" |
| `strip()` | Remove accidental spaces | `" 5 "` → `"5"` |
| `set()` for lookups | Faster than list for large sets | `{1,2,3,4,5}` vs `['1','2','3','4','5']` |

---

## 💡 Pro Tips for Jupyter Users

| Problem | Fix |
|--------|-----|
| Input box disappears | Restart kernel (`Kernel > Restart`) |
| Can’t click input box | Click directly below output — it’s there! |
| Typing doesn’t register | Make sure you’re in “Edit Mode” (cursor blinking in box) |
| Want to cancel? | Press `Interrupt` button (⏹️) in toolbar |

---

## ✅ Final Advice

> 🔐 **Always validate user input — never trust it.**

Even in simple games like Tic-Tac-Toe, bad input can break your program. By using:
- `isdigit()`  
- `in`/`not in`  
- `strip()`  
- `try/except`  
- Clear feedback  

…you make your code **professional, robust, and user-friendly**.

---