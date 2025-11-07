Overview
Card backs encode gameplay effects. The player chooses cards from a draw pile by inspecting backs. Each back includes a positive effect, a negative effect, and a rarity. Backs are persistent across deck reshuffles within a run unless an ability explicitly reassigns them.

Card back model
- Name — design/theme (e.g., Alchemy)
- Rarity — Common / Uncommon / Rare / Legendary
- Positive effect — described using canonical effect categories (see [[Effect Reference]])
- Negative effect — described using canonical effect categories
- Trigger timing — On-Select, On-Confirm, On-Stand, Passive, On-Discard
- Single-use? — whether the card destroys itself after triggering

Important gameplay notes
- Player draw triggers:
  - Only when the player draws/selects a card does its On-Select/On-Confirm effect fire (baseline).
  - Draw-pile selection: the base draw pile is N cards (default 3). Player inspects backs and selects which to take.
- Dealer shuffle negative source:
  - When the Dealer wins a hand, Dealer cards are shuffled back into the deck. These cards may later appear in the draw pile and be selected by the player — this is a common route for negative effects to show up in the player’s available choices.
  - The act of shuffling dealer cards does not trigger abilities by default; their effects trigger only if and when the player draws them, unless an ability explicitly says otherwise.
- UI rules:
  - Draw-pile shows only backs. Provide tooltips or an inspect view for full positive/negative summary before selection.
  - Require explicit Confirm after selection to avoid misclicks.

Rarity & balancing notes
- Visual rarity: card border/board corresponds to rarity to help player decision making.
- Rarity expectations:
  - Common: small positive or small negative — frequently seen.
  - Uncommon: stronger effect/tradeoff.
  - Rare: strong effect, significant tradeoff or constrained single use.
  - Legendary: game-changing effects, usually single-use with strong tradeoffs.

Design patterns
- Tradeoffs: every powerful positive should have a meaningful negative or cost.
- Predictable vs surprising: reserve "surprising" mass shifts (e.g., deck-wide rewrites) for high rarity cards.
- Edge cases: avoid negative effects that break game state (e.g., referencing nonexistent variables). Use defensive checks.

Recommendation
- Keep Card Effects catalogue concise; for any card whose behavior is more than one paragraph or that requires code notes/tests, create a per-card page that links back to the canonical rule(s) it uses.