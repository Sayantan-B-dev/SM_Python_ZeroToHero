# 097-Game Logic - Part One

## **1. Concept / Game Flow**

1. **Setup:**

   * Create `Deck`, shuffle it.
   * Create two `Player` objects.
   * Deal half of the deck to each player using a **for loop**.

2. **Main Game Loop:**

   * Run the game while **both players have cards** (`len(player.all_cards) > 0`).
   * Each player removes the **top card** (`remove_one()`).
   * Compare card values:

     * **Higher value wins** → winner gets both cards (use `add_cards()`).
     * **Equal value (war)** → handle war:

       * Each player puts **3 cards face-down** and 1 card face-up (if possible).
       * Compare the face-up cards.
       * Winner takes **all cards involved in war**.
       * Repeat if face-up cards are equal again.

3. **Ending the Game:**

   * Game ends when **one player has all the cards**.
   * Declare the winner.

---

## **2. Pseudocode**

```text
# Setup
deck = Deck()
deck.shuffle()

player1 = Player("Alice")
player2 = Player("Bob")

# Deal cards using for loop
for i in range(26):
    player1.add_cards(deck.pop_card())
    player2.add_cards(deck.pop_card())

# Main game loop
game_on = True

while game_on:
    if len(player1.all_cards) == 0:
        print("Bob wins the game!")
        game_on = False
        break
    if len(player2.all_cards) == 0:
        print("Alice wins the game!")
        game_on = False
        break

    # Each player plays a card
    player1_cards_in_play = [player1.remove_one()]
    player2_cards_in_play = [player2.remove_one()]

    at_war = True
    while at_war:
        # Compare top cards
        if player1_cards_in_play[-1] > player2_cards_in_play[-1]:
            # Player 1 wins this round
            player1.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
        elif player1_cards_in_play[-1] < player2_cards_in_play[-1]:
            # Player 2 wins this round
            player2.add_cards(player1_cards_in_play + player2_cards_in_play)
            at_war = False
        else:
            # War: both cards equal
            print("War!")
            # Check if players have enough cards
            if len(player1.all_cards) < 4:
                print("Alice cannot continue war. Bob wins!")
                game_on = False
                break
            elif len(player2.all_cards) < 4:
                print("Bob cannot continue war. Alice wins!")
                game_on = False
                break
            else:
                # Each player puts 3 face-down and 1 face-up
                for _ in range(3):
                    player1_cards_in_play.append(player1.remove_one())
                    player2_cards_in_play.append(player2.remove_one())
                # One more face-up card
                player1_cards_in_play.append(player1.remove_one())
                player2_cards_in_play.append(player2.remove_one())
```

---

## **3. Key Points**

1. **Dealing:** Use a `for` loop for first half and second half of deck → each player has 26 cards.
2. **Main loop:** Continue while both players have cards.
3. **Winner of round:** Adds **all cards in play** to bottom of their pile using `add_cards()`.
4. **War:**

   * Requires 4 cards per player if possible (3 face-down + 1 face-up).
   * If a player has **fewer than 4 cards**, they lose automatically.
5. **Repeat war** if face-up cards are equal again.
6. **Game ends** when one player has **all cards**.

---