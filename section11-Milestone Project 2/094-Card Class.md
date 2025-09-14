# 094-Card Class

## **1. Implementation**

```python
class Card:
    # Predefined dictionary for rank values
    rank_values = {
        "2": 2,
        "3": 3,
        "4": 4,
        "5": 5,
        "6": 6,
        "7": 7,
        "8": 8,
        "9": 9,
        "10": 10,
        "Jack": 11,
        "Queen": 12,
        "King": 13,
        "Ace": 14
    }

    def __init__(self, suit, rank):
        """
        Initialize a card with suit, rank, and value.
        Value is determined from the rank_values dictionary.
        """
        self.suit = suit
        self.rank = rank
        self.value = self.rank_values[rank]

    def __str__(self):
        """
        Return a human-readable string representation of the card.
        Example: "Ace of Spades"
        """
        return f"{self.rank} of {self.suit}"

    # Optional: Compare cards by value
    def __lt__(self, other):
        return self.value < other.value

    def __le__(self, other):
        return self.value <= other.value

    def __eq__(self, other):
        return self.value == other.value

    def __ne__(self, other):
        return self.value != other.value

    def __gt__(self, other):
        return self.value > other.value

    def __ge__(self, other):
        return self.value >= other.value
```

---

## **2. How to Use the Card Class**

```python
# Create two cards
card1 = Card("Hearts", "Ace")
card2 = Card("Spades", "10")

# Print the cards (uses __str__)
print(card1)  # Output: Ace of Hearts
print(card2)  # Output: 10 of Spades

# Compare card values
if card1 > card2:
    print(f"{card1} is higher than {card2}")
elif card1 < card2:
    print(f"{card2} is higher than {card1}")
else:
    print(f"{card1} and {card2} are equal in value")
```

**Output Example:**

```
Ace of Hearts
10 of Spades
Ace of Hearts is higher than 10 of Spades
```

---

## **3. Features Implemented**

1. `suit` and `rank` are assigned in `__init__`.
2. `value` is automatically assigned using a **rank-to-value dictionary**.
3. `__str__` provides a human-readable card name.
4. Comparison operators (`>`, `<`, `==`, etc.) allow **direct card value comparison**.

---