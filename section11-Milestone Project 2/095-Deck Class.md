# 095-Deck Class

## **1. Implementation of Deck Class**

```python
import random
from card import Card  # assuming Card class is in card.py

class Deck:
    def __init__(self):
        """Initialize a standard 52-card deck."""
        self.suits = ["Hearts", "Diamonds", "Clubs", "Spades"]
        self.ranks = ["2", "3", "4", "5", "6", "7", "8", "9", "10",
                      "Jack", "Queen", "King", "Ace"]
        self.cards = []  # List to hold Card objects

        # Create 52 cards using nested loops
        for suit in self.suits:
            for rank in self.ranks:
                self.cards.append(Card(suit, rank))

    def shuffle(self):
        """Shuffle the deck in-place."""
        random.shuffle(self.cards)

    def pop_card(self):
        """
        Remove and return the top card from the deck.
        Returns None if the deck is empty.
        """
        if len(self.cards) == 0:
            return None
        return self.cards.pop()  # pop from end of list

    def __len__(self):
        """Return the number of cards left in the deck."""
        return len(self.cards)
```

---

## **2. How to Use the Deck Class**

```python
# Create a new deck
deck = Deck()

# Check deck size
print(f"Deck size: {len(deck)}")  # Output: 52

# Shuffle the deck
deck.shuffle()

# Pop a card from the deck
top_card = deck.pop_card()
print(f"Top card: {top_card}")  # Uses Card.__str__, e.g., "7 of Hearts"

# Deck size after popping
print(f"Deck size after popping: {len(deck)}")  # Output: 51
```

---

## **3. Features Implemented**

1. **Deck of 52 cards** created using **nested for-loops** over suits and ranks.
2. **`shuffle()` method** shuffles the cards **in-place** using `random.shuffle()` (no return needed).
3. **`pop_card()` method** returns a single top card from the deck.
4. **`__len__` method** allows checking how many cards remain.

---