# 096-Player Class

## **1. Implementation of Player Class**

```python
class Player:
    def __init__(self, name):
        """
        Initialize a player with a name and empty card pile.
        """
        self.name = name
        self.all_cards = []  # List to hold Card objects

    def remove_one(self):
        """
        Remove and return the top card from the player's pile.
        Returns None if no cards are left.
        """
        if len(self.all_cards) == 0:
            return None
        return self.all_cards.pop(0)  # pop from front to simulate top of pile

    def add_cards(self, new_cards):
        """
        Add cards to the bottom of the player's pile.
        If new_cards is a list, extend the pile.
        If new_cards is a single card, append it.
        """
        if isinstance(new_cards, list):
            self.all_cards.extend(new_cards)
        else:
            self.all_cards.append(new_cards)

    def __str__(self):
        """
        Return a string showing the player's name and number of cards.
        """
        return f"Player {self.name} has {len(self.all_cards)} cards."
```

---

## **2. How to Use the Player Class**

```python
# Assuming Card class is imported
from card import Card

# Create player
player1 = Player("Alice")

# Add a single card
card1 = Card("Hearts", "Ace")
player1.add_cards(card1)
print(player1)  # Player Alice has 1 cards.

# Add multiple cards
card2 = Card("Spades", "10")
card3 = Card("Clubs", "7")
player1.add_cards([card2, card3])
print(player1)  # Player Alice has 3 cards.

# Remove top card
top_card = player1.remove_one()
print(f"{player1.name} played: {top_card}")
print(player1)  # Player Alice has 2 cards.
```

---

## **3. Features Implemented**

1. **`name`** attribute for player identification.
2. **`all_cards`** list holds all cards currently with the player.
3. **`remove_one()`** method removes the **top card** (front of list).
4. **`add_cards()`** method:

   * Adds **single card** using `append()`.
   * Adds **multiple cards** using `extend()`.
5. **`__str__()`** method shows player's name and number of cards for easy tracking.
6. Works seamlessly with **Card objects** for a card game.

---