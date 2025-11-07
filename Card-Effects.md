# Card Effects — Catalogue

Rarity legend
- c = Common
- u = Uncommon
- r = Rare
- L = Legendary

Progress legend
- ✅ = Completed
- 🚧 = Work In Progress
- 📋 = To-Do
- ❌ = Not Started

Notes
- Each entry lists Name (rarity) — Positive / Negative, and a one-line behavior note.
- These entries were migrated from the earlier card_effects.md and lightly edited for clarity.

Common (c)
- Alchemy (c) 🚧  
  - Positive: Gain money equal to floor(hand value / 2) when standing.  
  - Negative: Lose money equal to number of cards in hand when you stand.

- Candle (c) 🚧  
  - Positive: Pick from 2 random card effects (choose one positive effect).  
  - Negative: Activate a random negative card effect in your hand.

- Chains (c) ❌  
  - Positive: Prevent the next negative effect from occurring until you stand.  
  - Negative: The next positive effect that would occur is nullified until you stand.

- Clubs (c) ❌  
  - Positive: Gain $2 for each club the dealer has when they stand.  
  - Negative: Discard this card.

- Diamonds (c) ❌  
  - Positive: Gain $2 for each diamond the dealer has when they stand.  
  - Negative: Discard this card.

- Hearts (c) ❌  
  - Positive: Gain $2 for each heart the dealer has when they stand.  
  - Negative: Discard this card.

- Industrial (c) ❌  
  - Positive: Pick 2 positive effects out of 4 (choose).  
  - Negative: Choose 1 of 4 negative effects and then randomly activate one from the remaining 3.

- Invaders (c) ❌  
  - Positive: Destroy 1 card in hand, gain $3.  
  - Negative: Duplicate the next card drawn, shuffle duplicate into deck.

- Plaid (c) ❌  
  - Positive: Gain $1 for each of the most-common suit across both hands.  
  - Negative: Discard this card.

- Polkadot (c) ❌  
  - Positive: Gain $4.  
  - Negative: Lose $2.

- Pyramids (c) ❌  
  - Positive: Gain $1 for each spade in play when dealer stands.  
  - Negative: Discard this card.

- Rainbows (c) ❌  
  - Positive: Gain $1 for each heart in play when dealer stands.  
  - Negative: Discard this card.

- Rhombus (c) ❌  
  - Positive: Gain $1 for each diamond in play when dealer stands.  
  - Negative: Discard this card.

- Roses (c) ❌  
  - Positive: Gain $1 for each club in play when dealer stands.  
  - Negative: Discard this card.

- Royal (c) ❌  
  - Positive: Gain $3 for each face card in play when dealer stands.  
  - Negative: Discard this card.

- Simple (c) ❌  
  - Positive: No effect.  
  - Negative: No effect.

- Skulls (c) ❌  
  - Positive: Destroy 1 card in your hand, then discard any card.  
  - Negative: Immediately stand.

- Snake (c) ❌  
  - Positive: Double the value of any chosen card; next round, your first card drawn has half score.  
  - Negative: Your next card receives +2 to value.

- Spades (c) ❌  
  - Positive: Gain $2 for each spade the dealer has when the dealer stands.  
  - Negative: Discard this card.

- Wheat (c) ❌  
  - Positive: Gain X where X = (number of Wheat drawn) * (number of decks destroyed); card is destroyed after.  
  - Negative: Reduce X by 1, destroy itself.

Uncommon (u)
- Crosses (u) 🚧  
  - Positive: Gain $1 for each playing card on table when dealer stands.  
  - Negative: Draw 1 playing card for each card already played.

- Eyes (u) 🚧  
  - Positive: See the next 3 cards (or backs), choose one to remain in the draw pile and discard the others.  
  - Negative: Draw a playing card face down (random).

- Honeycomb (u) ❌  
  - Positive: The next positive effect happens twice.  
  - Negative: The next negative effect happens twice.

- Houndstooth (u) ❌  
  - Positive: Mark a card; you may later check where it is in the deck.  
  - Negative: Destroy a random card.

- Interlinked (u) ❌  
  - Positive: Draw 1 card of your choice from deck.  
  - Negative: Draw a random negative-effect card.

- Moons (u) ❌  
  - Positive: Gain money equal to floor(sum of playing card values on board / 2) when dealer stands.  
  - Negative: Lose stored cards / reshuffle entire deck (implementation detail).

- Owl (u) ❌  
  - Positive: Reactivate a card's effect that has already fired.  
  - Negative: Activate a random dealer negative effect (applies to the player's hand).

- PraiseTheMoon (u) ❌  
  - Positive: Discard any 2 cards (player choice).  
  - Negative: Transform into the next negative effect drawn, then discard.

- PraiseTheSun (u) ❌  
  - Positive: Transform into the next positive effect.  
  - Negative: Discard 2 random cards.

- Space (u) ❌  
  - Positive: Increase your bet by 4 (immediately).  
  - Negative: Add 2 random cards to your deck, then destroy this card.

- Zzz (u) ❌  
  - Positive: The dealer immediately stands.  
  - Negative: (none explicit - consider adding one for balance)

Rare (r)
- Cobra (r) ❌  
  - Positive: Destroy 3 random cards in hand, then destroy itself.  
  - Negative: Triple the value of a chosen playing card (dangerous).

- Dark Hole (r) ❌  
  - Positive: Destroy any number of cards in hand (player chooses).  
  - Negative: Gain a random number of cards (3–6); card destroys itself.

- DNA (r) ❌  
  - Positive: Destroy all cards of a chosen suit.  
  - Negative: Create and shuffle 3 copies of the next drawn card; destroy self.

- Knots (r) ❌  
  - Positive: Combine the effects of 3 selected card effects; destroy 2 cards.  
  - Negative: Duplicate 2 random cards and shuffle duplicates into deck.

- Orb (r) ❌  
  - Positive: Convert all cards in hand: change their negative effects into positive effects.  
  - Negative: Create 2 negative-effect cards in the deck.

- Perspective (r) ❌  
  - Positive: Run the effects of the dealer's hand on your behalf.  
  - Negative: Next cards do nothing until you stand.

- Smoke (r) ❌  
  - Positive: Destroy 4 negative-effect cards in the deck; then destroy self.  
  - Negative: Destroy 2 random positive-effect cards in deck (prefer lower rarity first); destroy self.

- Specks (r) ❌  
  - Positive: Activate your first card N times where N = number of cards in your hand.  
  - Negative: Activate the effects of the dealer's cards.

- Swords (r) 🚧  
  - Positive: Swap hands with the dealer.  
  - Negative: Both players discard all cards and draw 2 new cards; no card effects activate.

- ToeBeans (r) 🚧  
  - Positive: While in your hand, see incoming card and card effect.  
  - Negative: Becomes the next card drawn, shuffle 2 copies into your deck and destroy itself.

Legendary (L)
- Aztec (L) ❌  
  - Positive: Double the required score (game-specific).  
  - Negative: Randomly add or subtract 0–2 to displayed score; hide score until you stand.

- Illusion (L) 🚧  
  - Positive: If you bust this round, make your hand blank (avoids loss?).  
  - Negative: Make your hand blank immediately, then stand.

- Labyrinth (L) ❌ (possible feature)  
  - Positive: Store 2 additional cards.  
  - Negative: Lose all stored cards on trigger.

- Libra (L) 📋  
  - Positive: Immediately Blackjack.  
  - Negative: Double bet, lose hand, destroy (use with caution).

- Morning Star (L) ❌  
  - Positive: Shuffle 52 random Aces into your deck, destroy.  
  - Negative: Shuffle 52 random 10/J/Q/K into your deck, destroy.
  
- Ornamental (L) ❌  
  - Positive: Gain money = (# cards missing from deck * # decks destroyed) * starting multiplier; destroy.  
  - Negative: Duplicate every card in your deck, flip effect of duplicate cards, destroy.

- SwordsBig (L) ❌  
  - Positive: Saves from death (one-time), destroy on use.  
  - Negative: Shuffle 52 "2" into deck, destroy.

- Triangle (L) ❌  
  - Positive: Triple next three positive effects.  
  - Negative: Set money to $3.

- YinYang (L) ❌  
  - Positive: Activate positive effects of every card in play twice (cannot activate YinYang).  
  - Negative: Then activate negative effects of each card in play (cannot activate YinYang).

Work In Progress
- Alchemy
- Candle
- Crosses
- Eyes
- ToeBeans
- Swords
- Illusion

To-Do
- Libra (needs exact text / balancing.