# 098-Game Logic - Part Two

## **1. Implementation**

```python
# Assuming Card, Deck, Player classes are already defined and imported
from card import Card
from deck import Deck
from player import Player

# 1. Initialize deck and shuffle
deck = Deck()
deck.shuffle()

# 2. Initialize players
player1 = Player("Alice")
player2 = Player("Bob")

# 3. Distribute cards using a for loop
for _ in range(26):
    player1.add_cards(deck.pop_card())
    player2.add_cards(deck.pop_card())

# 4. Game loop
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

    # 5. Each player plays one card (pop)
    player1_cards_in_play = [player1.remove_one()]
    player2_cards_in_play = [player2.remove_one()]

    at_war = True
    while at_war:
        # Compare top cards
        if player1_cards_in_play[-1] > player2_cards_in_play[-1]:
            # Player 1 wins this round
            player1.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
            print(f"Alice wins this round.")
        elif player1_cards_in_play[-1] < player2_cards_in_play[-1]:
            # Player 2 wins this round
            player2.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
            print(f"Bob wins this round.")
        else:
            # War scenario
            print("War!")
            # Check if players have enough cards
            if len(player1.all_cards) < 4:
                print("Alice cannot continue war. Bob wins the game!")
                game_on = False
                break
            elif len(player2.all_cards) < 4:
                print("Bob cannot continue war. Alice wins the game!")
                game_on = False
                break
            else:
                # Each player puts 3 face-down cards and 1 face-up card
                for _ in range(3):
                    player1_cards_in_play.append(player1.remove_one())
                    player2_cards_in_play.append(player2.remove_one())
                # Add one more face-up card for comparison
                player1_cards_in_play.append(player1.remove_one())
                player2_cards_in_play.append(player2.remove_one())
```

---

## **2. Features Implemented**

1. **Distribution Loop:** `for _ in range(26)` → each player gets half of the deck using `add_cards()`.
2. **Game Loop:** `while game_on:` continues until a player has no cards.
3. **Round Counter:** `round_counter` keeps track of the number of rounds.
4. **Check Empty Player:** Before each round, if `len(player.all_cards) == 0`, the other player wins.
5. **Cards in Play:** Temporary lists (`player1_cards_in_play`, `player2_cards_in_play`) hold the cards being played for the current round or war.
6. **War Handling:** Compares the last card in each temporary list; adds extra cards if there’s a tie.

---