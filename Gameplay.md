# Gameplay

Overview
This is a single‑player roguelike blackjack game: you (the Player) face the Dealer in repeated runs. Each run consists of many blackjack hands (turns). You earn chips, buy upgrades at the Back Alley Shop between runs, and attempt to survive/take advantage of meta-progression.

Card deck & card backs
- Base deck: standard 52‑card deck (single or multiple decks depending on difficulty).
- Card back abilities: each physical card back is assigned an ability. A card back ability has:
  - Design (name / theme)
  - A positive ability (benefit when the card is drawn/used)
  - A negative ability (tradeoff / drawback)
  - Rarity (Common / Uncommon / Rare / etc.)
- Visual rarity: a card's border (board) visually corresponds to the card back rarity so players can judge risk/reward at a glance.
- Card backs affect gameplay because the player chooses which facedown cards from the draw pile to take based on the back. The back determines special effects or modifiers when that card is selected.

Draw pile, selection & replacement rules
- The draw pile is presented to the player as a set of facedown cards (the "draw pile UI"). Base draw pile size: 3 cards (configurable).
- When you are required to draw (start of round: pick initial two cards, or on Hit), you select which card(s) you want to take from the current draw pile by inspecting the backs and choosing accordingly.
- After making selections you must confirm your choice. Once confirmed:
  - The selected cards are removed from the draw pile and added to the player's hand.
  - The draw pile is immediately refilled by replacing the selected cards from the deck (if the deck has cards remaining).
- Deck reshuffle: when the deck is depleted, a new deck is generated (shuffled) and play continues. The discard pile is kept for reference and not lost between reshuffles.

Betting & deal flow (UI flow)
1. Player presses the Deal button.
2. Player is prompted to place a bet and must confirm the bet amount.
3. After bet confirmation, the player selects 2 cards from the draw pile (choosing by card backs) as their starting hand.
4. The Dealer receives their starting cards according to Dealer rules (one or both may be visible depending on rules).
5. Player actions occur (Hit/Stand/Double/Split — see below).
6. When the player stands (or busts), the Dealer resolves according to dealer AI rules and the hand outcome is resolved (win/lose/push).
7. Turn counter increments and end-of-turn effects are processed (including protection checks every 3 turns).

Hand actions & rules
- Hit
  - Player chooses "Hit" and selects 1 card from the draw pile (confirm selection). If the player's total exceeds 21, the player busts and the hand resolves as a loss unless other effects/abilities intervene.
- Stand
  - Player ends their action; control passes to Dealer to resolve their draws according to dealer rules.
- Double (Double Down)
  - Player doubles the original bet (wager is increased by the original bet amount).
  - Player selects exactly 1 card from the draw pile and then must stand immediately.
  - The doubled bet is at risk for that hand only as usual.
- Split
  - If the player's first two cards are a pair (or meet split rules), the player may Split into two separate hands: Split hand and Main hand.
  - Betting when splitting:
    - The original bet amount is split across the two hands (bet is not changed overall; it is effectively divided between the two hands).
    - Each hand is resolved separately and pays/loses independently.
    - Example: if the Split hand busts but the Main hand wins, the player receives payout for the Main hand even though the Split hand lost.
  - Split play flow:
    1. After choosing to Split, the player must select 1 card for the new Split hand from the draw pile (confirm selection).
    2. Play proceeds on the Split hand until stand or bust.
    3. After the Split hand resolves, the player plays the Main hand normally.
  - Double on split hands: rules for doubling on split hands follow the general Double rules and any game-specific limitations.

Payouts & currency flow
- Standard blackjack payouts apply unless modified by upgrades (e.g., naturals paying 3:2).
- Chips earned during a run are tracked during the run.
- When a run ends because the player is thrown out (failed protection payment) the player is routed to the Back Alley Shop and their earned chips are available there.
- Note (current WIP): the Back Alley Shop currently does not always credit the correct amount of chips earned — this is a known issue tracked for fixing.

Protection / Casino Pressure
- Every 3 turns the Player must pay a protection fee to avoid being thrown out of the casino.
  - First payment: 500 credits
  - Each subsequent payment: increases by 250 credits (500, 750, 1000, ...)
- If the Player cannot or chooses not to pay when due, they are thrown out and sent to the Back Alley Shop (end of run).
- Protection can be modified by permanent upgrades (discounts, interval increases, etc.). Upgrade text always overrides the base rule.

Deck / discard behavior and persistence
- The discard pile keeps played and used cards for reference.
- When the deck runs out, a new deck is generated/shuffled automatically. Discarded cards do not vanish but are not necessarily reshuffled back until the deck generation logic dictates.
- Card back assignments persist for the duration of the run and across the deck cycles unless an upgrade or event changes them.

Player control & decision-making
- The draw-pile selection mechanic lets players exercise choice when drawing by choosing backs; this creates strategic tradeoffs between risk and reward.
- Card back rarities and abilities inform those decisions (e.g., a rare back may have a stronger positive but also a harsher negative).
- The split mechanic lets a player manage two simultaneous bets/hands; because the bet is split rather than duplicated, players must weigh potential reward vs. risk consumption.

Tips
- Always account for upcoming protection payments in your bankroll planning (every 3 turns).
- Use card back rarity/ability information to take calculated risks when choosing draws.
- Splitting can allow recovery even if one hand busts, since hands resolve independently.
- Consider how temporary items and permanent upgrades interact with draw selection and protection costs.

Known issues / WIP
- Back Alley Shop currently may not credit the correct chips earned at run end — shop flow and accounting are being fixed (WIP).
- UI: confirmation steps (selecting and confirming draw choice) are important to prevent accidental picks — ensure you confirm before committing selections.

If you'd like, I can:
- Add a small visual diagram for the Deal flow and Split resolution,
- Draft a dedicated "Card Backs & Rarities" page with every current back listed (design, positive/negative ability, rarity), or
- Push this updated Gameplay page to the wiki for you.