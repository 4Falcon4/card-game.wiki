# Rules

Core blackjack rules (base)
- The game follows blackjack fundamentals unless overridden by a card/upgrade:
  - Player aims to get a hand total closer to 21 than the Dealer without exceeding 21.
  - Standard actions available: Hit, Stand, Double Down (if allowed), Split (if allowed).
  - Dealer follows a fixed rule set (e.g., hit until 17 or higher), possibility to be changed from difficulty.

Roguelike & meta rules
- Turn definition: a single blackjack hand.
- Protection mechanic: every 3 turns the Player must pay protection to avoid being thrown out. (First payment = 500; each next payment +250.)
- When thrown out, the run ends; the Player is routed to the Back Alley Shop where they may spend earned currency on upgrades that persist into subsequent runs.
- Permadeath-style runs: run resets the current-run state (bankroll, temporary items), but purchased permanent upgrades remain.

Deck and card interactions
- Deck composition follows the blackjack implementation (one or multiple standard 52-card decks).
- Abilities, items, and upgrades may add special card effects or keywords — see [[Abilities]] for definitions and rulings.

Chips, bets, and payout
- Chips are used to place bets, pay protection, and purchase items/upgrades.
- Standard blackjack payouts apply unless modified by upgrades: e.g., 3:2 for naturals, 1:1 for standard wins, etc.