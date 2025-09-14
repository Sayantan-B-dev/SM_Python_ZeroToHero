# 103-Solution Walkthrough - Functions for Game Play

## **1. Function: Taking Bets**

```python
def take_bet(chips):
    """
    Ask the player for a bet and validate it.
    Bet must be less than or equal to total chips.
    """
    while True:
        try:
            bet = int(input(f"How many chips would you like to bet? (You have {chips.total}): "))
            if bet > chips.total:
                print(f"Sorry, you cannot bet more than your total chips ({chips.total})")
            elif bet <= 0:
                print("Bet must be greater than 0")
            else:
                chips.bet = bet
                break
        except ValueError:
            print("Please enter a valid integer")
```

**Features:**

* Uses `while True` to continuously prompt until a **valid bet** is entered.
* Ensures **bet ≤ total chips** and **positive**.
* Stores bet in `chips.bet`.

---

## **2. Function: Hit / Stand**

```python
def hit(deck, hand):
    """
    Add a card from the deck to the player's hand.
    """
    hand.add_card(deck.deal_one())

def hit_or_stand(deck, hand):
    """
    Ask the player to Hit or Stand.
    Returns True if player hits, False if stand.
    """
    while True:
        choice = input("Do you want to Hit or Stand? Enter 'h' or 's': ").lower()
        if choice == 'h':
            hit(deck, hand)
            return True
        elif choice == 's':
            print("Player stands. Dealer's turn.")
            return False
        else:
            print("Please enter 'h' or 's'")
```

**Features:**

* `hit()` adds a card from the deck to the hand.
* `hit_or_stand()` prompts the player and returns a **boolean**.

---

## **3. Function: Display Cards**

```python
def show_some(player_hand, dealer_hand):
    """
    Show all player cards and only one dealer card (hide the first).
    """
    print("\nDealer's Hand:")
    print(" <hidden card>")
    print(f" {dealer_hand.cards[1]}")  # Second card visible

    print("\nPlayer's Hand:", *player_hand.cards, sep="\n ")
    print("Player's Total:", player_hand.value)


def show_all(player_hand, dealer_hand):
    """
    Show all cards for both player and dealer.
    """
    print("\nDealer's Hand:", *dealer_hand.cards, sep="\n ")
    print("Dealer's Total:", dealer_hand.value)

    print("\nPlayer's Hand:", *player_hand.cards, sep="\n ")
    print("Player's Total:", player_hand.value)
```

**Notes:**

* The `*list` trick expands a list in `print()` so each item prints nicely.
* `show_some()` hides **dealer’s first card** (`zeroth position`).
* `show_all()` reveals all cards and totals.

---

## **4. End-of-Game Scenario Functions**

```python
def player_busts(chips):
    print("Player busts!")
    chips.lose_bet()

def player_wins(chips):
    print("Player wins!")
    chips.win_bet()

def dealer_busts(chips):
    print("Dealer busts! Player wins!")
    chips.win_bet()

def dealer_wins(chips):
    print("Dealer wins!")
    chips.lose_bet()
```

**Features:**

* Handles all possible end-of-game outcomes: busts and wins.
* Updates **chips** accordingly.

---

## **5. Example Usage (Integration)**

```python
# Assuming deck, player_hand, dealer_hand, player_chips are created
take_bet(player_chips)
hit_or_stand(deck, player_hand)
show_some(player_hand, dealer_hand)

# After player stands or busts
show_all(player_hand, dealer_hand)

# Example scenario
if player_hand.value > 21:
    player_busts(player_chips)
elif dealer_hand.value > 21:
    dealer_busts(player_chips)
elif player_hand.value > dealer_hand.value:
    player_wins(player_chips)
else:
    dealer_wins(player_chips)
```

---

✅ **Summary of Functions Added:**

1. `take_bet(chips)` – validate and set player bet.
2. `hit(deck, hand)` – add a card to a hand.
3. `hit_or_stand(deck, hand)` – player chooses action.
4. `show_some(player_hand, dealer_hand)` – reveal some cards.
5. `show_all(player_hand, dealer_hand)` – reveal all cards.
6. `player_busts`, `player_wins`, `dealer_busts`, `dealer_wins` – handle end-of-game outcomes.

---