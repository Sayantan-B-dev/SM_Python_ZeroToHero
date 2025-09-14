# 100-Milestone Project 2 Overview

---

## **1. Objective**

* Create a **BlackJack game** in Python where a **player plays against the dealer** (computer).
* Implement **all standard BlackJack rules**, card values, and winning conditions.

---

## **2. Card Values**

| Card      | Value                                               |
| --------- | --------------------------------------------------- |
| 2–10      | Face value (2–10)                                   |
| Jack (J)  | 10                                                  |
| Queen (Q) | 10                                                  |
| King (K)  | 10                                                  |
| Ace (A)   | 1 or 11 (depending on which is better for the hand) |

---

## **3. Basic Rules**

1. The **player and dealer** are each dealt **two cards** initially.

   * Player cards: visible
   * Dealer cards: **one visible, one hidden**

2. Player actions:

   * **Hit:** Take another card
   * **Stand:** Stop taking cards

3. Dealer rules:

   * Must **hit until total ≥ 17**
   * If dealer total > 21 → dealer busts, player wins

4. **Winning conditions:**

   * Player total > dealer total → player wins
   * Player total < dealer total → dealer wins
   * Equal totals → tie (push)
   * Total > 21 → bust → automatic loss

5. **BlackJack (Natural 21):**

   * Ace + 10-value card on initial deal → automatic win (unless dealer also has BlackJack)

---

## **4. Ace Handling**

* Ace can be **1 or 11** depending on which keeps the hand ≤ 21.
* Example:

  * Hand: \[Ace, 7] → total = 18 (Ace counts as 11)
  * Hand: \[Ace, 9, 8] → total = 18 (Ace counts as 1 to prevent bust)

---

## **5. Suggested Classes & Structure**

| Class / Function         | Responsibility                                                           |
| ------------------------ | ------------------------------------------------------------------------ |
| `Card`                   | Represent a single card (suit, rank, value)                              |
| `Deck`                   | Create and shuffle 52 cards, deal cards                                  |
| `Player`                 | Hold player's cards, calculate hand total                                |
| `Dealer`                 | Similar to Player but follows dealer rules                               |
| `BlackJackGame`          | Main game loop, player choices (hit/stand), dealer moves, declare winner |
| `calculate_hand_value()` | Compute total value of hand, account for Ace as 1 or 11                  |
| `display_hands()`        | Show player cards and dealer cards (one hidden)                          |
| `player_turn()`          | Handle hitting or standing                                               |
| `dealer_turn()`          | Dealer hits until total ≥ 17                                             |
| `check_winner()`         | Compare totals and decide the winner                                     |

---

## **6. Gameplay Flow**

1. Create and shuffle deck
2. Deal 2 cards to **player** and **dealer**
3. Show player cards and **one dealer card**
4. **Player’s turn:** Hit or Stand
5. **Dealer’s turn:** Hit until total ≥ 17
6. Determine winner
7. Ask if player wants to **play again**

---

## **7. Optional Features**

* **Betting system:** Player can bet chips
* **Multiple rounds:** Track wins/losses
* **Replay option:** Restart the game without exiting program
* **Colored output:** Different colors for player/dealer cards

---

## **8. Next Steps**

1. Implement **Card and Deck classes** (like your previous card projects).
2. Implement **Player and Dealer classes** with hand total calculation.
3. Handle **Ace logic** correctly.
4. Implement the **game loop** with player decisions and dealer rules.
5. Display results and allow replay.

---