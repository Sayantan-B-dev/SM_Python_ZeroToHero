# 102-Solution Walkthrough - Hand and Chip Classes

## **1. Hand Class**

The `Hand` class represents the **player’s or dealer’s hand** and communicates with the deck to **add cards** and **adjust for Ace values**.

```python
class Hand:
    def __init__(self):
        self.cards = []      # List of Card objects
        self.value = 0       # Total value of hand
        self.aces = 0        # Number of aces in hand

    def add_card(self, card):
        """
        Add a card from the deck to the hand.
        Adjusts value and counts aces.
        """
        self.cards.append(card)
        self.value += card.value
        if card.rank == "Ace":
            self.aces += 1
        self.adjust_for_ace()

    def adjust_for_ace(self):
        """
        If total value > 21 and there is an Ace, count Ace as 1 instead of 11.
        """
        while self.value > 21 and self.aces:
            self.value -= 10  # Reduce Ace from 11 to 1
            self.aces -= 1
```

**Features:**

* `add_card(card)` adds a card from the deck.
* Automatically adjusts Ace values to **prevent busting**.
* `value` holds the **current total** of the hand.
* Works for both **player and dealer**.

---

## **2. Chips Class**

The `Chips` class handles **betting**, including default starting chips, winning, and losing bets.

```python
class Chips:
    def __init__(self, total=100):
        """
        Initialize chips with default total.
        """
        self.total = total
        self.bet = 0

    def win_bet(self):
        """
        Player wins the bet: add bet amount to total chips.
        """
        self.total += self.bet

    def lose_bet(self):
        """
        Player loses the bet: subtract bet amount from total chips.
        """
        self.total -= self.bet
```

**Features:**

* Default total = 100 chips (can be changed).
* `win_bet()` and `lose_bet()` adjust chips accordingly.
* `self.bet` holds the current round bet.

---

## **3. Example Usage**

```python
from card import Card
from deck import Deck

# Create deck and hand
deck = Deck()
deck.shuffle()
player_hand = Hand()
dealer_hand = Hand()

# Deal initial cards
player_hand.add_card(deck.deal_one())
player_hand.add_card(deck.deal_one())

dealer_hand.add_card(deck.deal_one())
dealer_hand.add_card(deck.deal_one())

print("Player cards:")
for card in player_hand.cards:
    print(card)
print("Total value:", player_hand.value)

print("\nDealer cards:")
for card in dealer_hand.cards:
    print(card)
print("Total value:", dealer_hand.value)

# Chips example
player_chips = Chips()
player_chips.bet = 20
player_chips.win_bet()
print("Player total chips after win:", player_chips.total)
player_chips.lose_bet()
print("Player total chips after loss:", player_chips.total)
```

**Sample Output:**

```
Player cards:
7 of Hearts
Ace of Spades
Total value: 18

Dealer cards:
10 of Diamonds
5 of Clubs
Total value: 15

Player total chips after win: 120
Player total chips after loss: 100
```

---

## **4. Next Steps**

With **Deck, Card, Hand, and Chips** implemented, you can now:

1. Implement **player’s turn** (Hit or Stand).
2. Implement **dealer’s turn** (Hit until 17+).
3. Compare hands and decide **winner**.
4. Update **chips based on outcome**.
5. Optionally, loop for **multiple rounds**.

---