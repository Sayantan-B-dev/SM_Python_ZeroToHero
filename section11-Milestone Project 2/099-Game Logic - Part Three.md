# 099-Game Logic - Part Three

---

## **Implementation**

```python
# Assuming Card, Deck, Player classes are imported
from card import Card
from deck import Deck
from player import Player

# Initialize deck and players
deck = Deck()
deck.shuffle()
player1 = Player("Alice")
player2 = Player("Bob")

# Distribute cards evenly
for _ in range(26):
    player1.add_cards(deck.pop_card())
    player2.add_cards(deck.pop_card())

# Game loop
game_on = True
round_counter = 0

while game_on:
    round_counter += 1
    print(f"\nRound {round_counter}")

    # Check if any player has no cards
    if len(player1.all_cards) == 0:
        print("Bob wins the game!")
        game_on = False
        break
    elif len(player2.all_cards) == 0:
        print("Alice wins the game!")
        game_on = False
        break

    # Each player plays one card
    player1_cards_in_play = [player1.remove_one()]
    player2_cards_in_play = [player2.remove_one()]

    at_war = True
    while at_war:
        # Compare last cards in play
        if player1_cards_in_play[-1] > player2_cards_in_play[-1]:
            # P1 wins this round
            player1.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
            print("Alice wins this round.")
        elif player1_cards_in_play[-1] < player2_cards_in_play[-1]:
            # P2 wins this round
            player2.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
            print("Bob wins this round.")
        else:
            # War condition
            print("War!")
            # Check if players have at least 5 cards
            if len(player1.all_cards) < 5:
                print("Alice does not have enough cards for war. Bob wins the game!")
                game_on = False
                break
            elif len(player2.all_cards) < 5:
                print("Bob does not have enough cards for war. Alice wins the game!")
                game_on = False
                break
            else:
                # Each player draws 5 cards (4 face-down + 1 face-up)
                for _ in range(5):
                    player1_cards_in_play.append(player1.remove_one())
                    player2_cards_in_play.append(player2.remove_one())
                # The loop repeats, comparing the new last cards
```

---

## **Explanation of Logic**

1. **Three conditions** inside `while at_war`:

   * **P1 > P2:** P1 takes all cards (`player1.add_cards()`), `at_war = False`
   * **P2 > P1:** P2 takes all cards (`player2.add_cards()`), `at_war = False`
   * **P1 = P2:** War triggered, `at_war = True`

2. **War handling:**

   * Each player draws 5 cards: 4 face-down + 1 face-up
   * Last card (`[-1]`) of each player’s temporary list is compared in the next loop iteration
   * If a player has fewer than 5 cards → they lose immediately

3. **Round repeats:**

   * If after war the last cards are equal again → the loop continues until one player wins the war.

---