# 104-Solutions Walkthrough - Final Gameplay Script

## **1. Full Main Game Logic**

```python
import random
from card import Card
from deck import Deck
from hand import Hand
from chips import Chips
from functions import take_bet, hit_or_stand, show_some, show_all
from functions import player_busts, player_wins, dealer_busts, dealer_wins

# Main Game Loop
while True:
    print("\nWelcome to BlackJack!")

    # 1. Create & shuffle new deck
    deck = Deck()
    deck.shuffle()

    # 2. Create player and dealer hands, deal 2 cards each
    player_hand = Hand()
    dealer_hand = Hand()

    player_hand.add_card(deck.deal_one())
    player_hand.add_card(deck.deal_one())

    dealer_hand.add_card(deck.deal_one())
    dealer_hand.add_card(deck.deal_one())

    # 3. Set up player chips
    player_chips = Chips()

    # 4. Take player's bet
    take_bet(player_chips)

    # 5. Show some cards
    show_some(player_hand, dealer_hand)

    playing = True
    while playing:
        # 6. Player hits or stands
        if hit_or_stand(deck, player_hand):
            show_some(player_hand, dealer_hand)

        # 7. Check if player busts
        if player_hand.value > 21:
            player_busts(player_chips)
            playing = False
            break
        else:
            # Player stands, proceed to dealer turn
            if not hit_or_stand(deck, player_hand):
                playing = False

    # 8. Dealer's turn
    if player_hand.value <= 21:
        while dealer_hand.value < 17:
            hit(deck, dealer_hand)

        # 9. Show all cards
        show_all(player_hand, dealer_hand)

        # 10. Determine winner
        if dealer_hand.value > 21:
            dealer_busts(player_chips)
        elif dealer_hand.value > player_hand.value:
            dealer_wins(player_chips)
        elif dealer_hand.value < player_hand.value:
            player_wins(player_chips)
        else:
            print("Push! It's a tie.")

    # 11. Display player chip total
    print(f"\nPlayer total chips: {player_chips.total}")

    # 12. Ask to play again
    new_game = input("\nDo you want to play another hand? Enter 'y' or 'n': ").lower()
    if new_game != 'y':
        print("Thanks for playing BlackJack!")
        break
```

---

## **2. Key Features Implemented**

1. **New deck each game** → shuffled.
2. **New hands** for player and dealer → 2 cards dealt.
3. **Player chips** initialized.
4. **Bet input validated**.
5. **Player turn loop:**

   * Hit or Stand
   * Check for bust (>21)
6. **Dealer turn:**

   * Hits until hand value ≥17
7. **Show cards:**

   * `show_some()` during play
   * `show_all()` after dealer turn
8. **Winner determination:**

   * Player bust → dealer wins
   * Dealer bust → player wins
   * Compare hand values for winner or push
9. **Loop for multiple rounds** with chip tracking.

---

✅ **Next Steps / Optional Enhancements:**

* Add **BlackJack detection** (Ace + 10 on initial deal).
* Implement **betting system**: allow multiple rounds and tracking chips across games.
* Add **colored output** for cards and messages.
* Save **player statistics**: wins, losses, busts, pushes.