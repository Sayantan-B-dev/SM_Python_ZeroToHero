# 093-Introduction to Milestone Project 2 Section Warmup


## **1. Overview of War Card Game**

* **Players:** 2
* **Deck:** Standard 52 cards (13 ranks × 4 suits)
* **Objective:** Win all the cards.
* **Gameplay:**

  1. Shuffle the deck and split it evenly between the two players.
  2. Each player reveals the **top card** of their pile.
  3. The player with the **higher rank card** takes both cards and adds them to the bottom of their pile.
  4. If cards are equal, **war occurs**:

     * Each player puts 3 cards face-down and 1 card face-up.
     * Compare the face-up cards. Winner takes all the cards.
  5. Repeat until one player has all the cards.

---

## **2. Classes and Functions Plan**

| Component      | Responsibility                                                |
| -------------- | ------------------------------------------------------------- |
| `Card`         | Represents a single card with rank and suit                   |
| `Deck`         | Represents a deck of 52 cards, shuffling, and dealing         |
| `Player`       | Represents a player with a pile of cards                      |
| `Game`         | Handles the game flow, rounds, wars, and winner determination |
| `play_round()` | Compares top cards and handles regular round                  |
| `handle_war()` | Handles the tie scenario where war occurs                     |
| `start_game()` | Starts the game loop until a winner emerges                   |

---

## **3. Data Structures**

* **Card:** Tuple or class (`rank`, `suit`)
* **Player's pile:** `list` (cards at top: `pile[0]`, add won cards at bottom: `pile.append()`)
* **Deck:** List of all 52 cards

---

## **4. Game Flow Diagram**

```
           ┌───────────────┐
           │   Start Game  │
           └───────┬───────┘
                   │
           ┌───────▼───────┐
           │ Shuffle Deck & │
           │  Deal Cards    │
           └───────┬───────┘
                   │
           ┌───────▼───────┐
           │ Each Player    │
           │  Plays Top Card│
           └───────┬───────┘
                   │
           ┌───────▼──────────┐
           │ Compare Cards     │
           └───────┬──────────┘
           ┌────────┴─────────┐
           │                  │
      Card Higher?         Cards Equal?
           │                  │
 ┌─────────▼─────────┐ ┌───────▼─────────┐
 │ Winner takes cards│ │    WAR!         │
 │ Add to bottom     │ │ Each player     │
 └─────────┬─────────┘ │ puts 3 face-down│
           │           │ and 1 face-up   │
           │           └───────┬─────────┘
           │                   │
           └─────────┐         │
                     ▼         ▼
               Next Round   Compare face-up cards
                     │         │
                     └─────────┘
                     │
              Check if Player has all cards?
                     │
           ┌─────────▼─────────┐
           │ Winner Declared!  │
           └───────────────────┘
```

---

## **5. Pseudocode Plan**

```text
1. Create Card class (rank, suit)
2. Create Deck class
    - Generate 52 cards
    - Shuffle deck
    - Deal 26 cards to each player
3. Create Player class
    - Name
    - Pile of cards
    - Draw top card
    - Add cards to bottom
4. Create Game class
    - play_round():
        - Each player draws top card
        - Compare ranks
        - Winner adds cards to bottom
        - If tie, call handle_war()
    - handle_war():
        - Each player puts 3 cards face-down, 1 face-up
        - Compare face-up cards
        - Winner adds all war cards
        - Repeat if tie
    - start_game():
        - Loop rounds until one player has all cards
5. Run Game
    - Initialize deck, players, and start_game()
```

---

## **6. Next Steps**

Once the plan is clear, the next step is to write the **Python code**, using:

* Classes (`Card`, `Deck`, `Player`, `Game`)
* Loops and conditionals for rounds
* Lists to manage player piles
* `random.shuffle()` for shuffling deck

---