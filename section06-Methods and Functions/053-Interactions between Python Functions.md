# 053-Interactions between Python Functions


## 1. Breaking Down the Functions

### a) `shuffle_(my_list)`

```python
def shuffle_(my_list):
    shuffle(my_list)
    return my_list
```

* Uses Python’s `random.shuffle` to rearrange list items randomly.
* Returns the shuffled list.
* Purpose: **prepares the game board** by hiding `'o'` in a random position.

---

### b) `guess_()`

```python
def guess_():
    guess=''
    while guess not in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10']:
        guess=input("Pick a number between 1-10\n")
    return int(guess)
```

* Repeatedly asks the user for input until a valid guess (`1`–`10`) is entered.
* Converts the guess into an integer.
* Purpose: **ensures clean, validated user input**.

---

### c) `compare_(my_list, guess)`

```python
def compare_(my_list, guess):
    index_=my_list.index('o')
    if my_list[guess-1]=='o':
        print("corrrect")
        print(my_list)
    else:
        print(f"try again, its in {index_+1} position")
        print(my_list)
```

* Finds where `'o'` is hidden (`index_`).
* Compares the user’s guess with the actual position.
* If correct → congratulates the user.
* If wrong → tells the correct position.
* Purpose: **handles game logic and feedback**.

---

## 2. Combining the Functions

At the bottom:

```python
my_list=["","","o","","","","","","",""]
my_list=shuffle_(my_list)   # Step 1: shuffle
guess = guess_()            # Step 2: get user input
compare_(my_list, guess)    # Step 3: check and give result
```

* `shuffle_()` prepares the randomized board.
* `guess_()` gets valid input.
* `compare_()` checks guess against actual and reports result.

This shows how **small functions are combined to create a full working game**.

---

## 3. Why This Approach is Good

1. **Modularity** → Each function has a single, clear responsibility.

   * Shuffling is isolated.
   * Guessing is isolated.
   * Comparing is isolated.
2. **Reusability** → You can reuse `shuffle_()` and `guess_()` in other programs.
3. **Testing** → Easy to test each function separately:

   * Does `shuffle_()` really shuffle?
   * Does `guess_()` only accept valid input?
   * Does `compare_()` give the right feedback?
4. **Readability** → The “main program” is just three clean lines.

---

## 4. Possible Improvements

1. **Hide the list display**

   * Right now, after guessing, the list is printed. That reveals all positions, which may not be ideal. You might only want to show the result.

2. **Loop the game**

   * After a wrong guess, instead of ending, you can let the user guess again until they win.

3. **Use constants**

   * Instead of hardcoding `['1', '2', ..., '10']`, you can generate it dynamically.

4. **More flexibility**

   * Parameterize the size of the list (e.g., play with 5 slots, 20 slots, etc.).

---

## 5. Improved Version

Here’s a refined version with replay capability:

```python
from random import shuffle

def shuffle_(size=10):
    my_list = [""] * size
    my_list[0] = "o"
    shuffle(my_list)
    return my_list

def guess_(size):
    valid = [str(i) for i in range(1, size+1)]
    guess = ''
    while guess not in valid:
        guess = input(f"Pick a number between 1 and {size}: ")
    return int(guess)

def compare_(my_list, guess):
    index_ = my_list.index('o')
    if my_list[guess-1] == 'o':
        print("Correct! You found the o.")
        return True
    else:
        print(f"Wrong. The o was at position {index_+1}.")
        return False

# Main game
def play_game(size=10):
    my_list = shuffle_(size)
    while True:
        guess = guess_(size)
        if compare_(my_list, guess):
            break

play_game(10)
```

This version:

* Lets you keep guessing until you’re correct.
* Parameterizes the board size (`play_game(10)` → 10 slots, `play_game(5)` → 5 slots).
* Separates display from logic, making it clearer.

---

## Summary (53rd Concept)

* **Combining functions** creates structured, reusable, and testable code.
* In your example:

  * `shuffle_()` sets up the board.
  * `guess_()` handles validated input.
  * `compare_()` checks and reports results.
* Together, they form a mini guessing game.
* Modular design makes the code clean, flexible, and easier to maintain.

