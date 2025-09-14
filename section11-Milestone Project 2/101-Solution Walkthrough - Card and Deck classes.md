# 101-Solution Walkthrough - Card and Deck classes

## **1. Card Class**

```python
class Card:
    def __init__(self, suit, rank):
        """
        Initialize a card with suit and rank.
        Value will be determined for BlackJack:
        - Number cards: face value
        - Jack, Queen, King: 10
        - Ace: 11 (can be counted as 1 later)
        """
        self.suit = suit
        self.rank = rank

        if rank in ["Jack", "Queen", "King"]:
            self.value = 10
        elif rank == "Ace":
            self.value = 11
        else:
            self.value = int(rank)

    def __str__(self):
        return f"{self.rank} of {self.suit}"
```

**Features:**

* `suit` and `rank` are assigned in `__init__`.
* `value` is automatically assigned according to **BlackJack rules**.
* `__str__` returns a readable string (e.g., `"Ace of Spades"`).

---

## **2. Deck Class Using Card**

```python
import random

class Deck:
    def __init__(self):
        """Initialize a standard 52-card deck."""
        self.suits = ["Hearts", "Diamonds", "Clubs", "Spades"]
        self.ranks = ["2", "3", "4", "5", "6", "7", "8", "9", "10",
                      "Jack", "Queen", "King", "Ace"]
        self.all_cards = []

        # Create 52 Card objects using nested loops
        for suit in self.suits:
            for rank in self.ranks:
                self.all_cards.append(Card(suit, rank))

    def shuffle(self):
        """Shuffle the deck in-place."""
        random.shuffle(self.all_cards)

    def deal_one(self):
        """Remove and return one card from the top of the deck."""
        return self.all_cards.pop() if len(self.all_cards) > 0 else None

    def __len__(self):
        """Return the number of cards left in the deck."""
        return len(self.all_cards)
```

**Features:**

* Uses the **Card class** to create **52 cards** with correct values.
* `shuffle()` shuffles the deck in-place.
* `deal_one()` pops the **top card** from the deck.
* `__len__()` allows checking how many cards remain in the deck.

---

## **3. Example Usage**

```python
# Create and shuffle deck
deck = Deck()
deck.shuffle()

# Deal 2 cards for player
player_cards = [deck.deal_one(), deck.deal_one()]

print("Player cards:")
for card in player_cards:
    print(card, "-", card.value)

print(f"Cards left in deck: {len(deck)}")
```

**Sample Output:**

```
Player cards:
7 of Hearts - 7
Ace of Spades - 11
Cards left in deck: 50
```

---

✅ **Next Step for BlackJack Game:**

* Implement **Player and Dealer classes** holding hands of cards.
* Write a function to **calculate hand value**, handling **Ace as 1 or 11**.
* Implement **game loop**: deal cards, allow player hits/stands, dealer hits ≥17, determine winner.

---