**Purpose**
This page defines canonical effect types, baseline engine assumptions, timing/priority rules, and safe-fallbacks for the implementation. Card entries should reference one of these canonical types.

Baseline engine assumptions (the default behavior)
- Standard draw behavior:
  - Only the Player’s draws trigger card-back effects by default.
  - When the player selects a facedown card from the draw pile, that card’s effect triggers (On-Select or On-Confirm depending on card wording).
  - The Dealer does not trigger card-back abilities by default. Dealer cards are plain under baseline rules.
- Dealer shuffle negative effects:
  - When the Dealer wins a hand, the Dealer’s cards are shuffled back into the deck. Those dealer cards keep their assigned backs and therefore can later appear in the draw pile for the player to select.
  - The negative effects most commonly occur when the player later picks such a card or when other effects reference that card. The act of shuffling dealer cards into the deck does not itself trigger their card-back effects under baseline rules.
- Reshuffle behavior:
  - Deck exhaustion generates a new shuffled deck as per game settings; the discard pile is retained per game design.
- Abilities override baseline:
  - Any ability text that explicitly says it changes timing (e.g., "Dealer cards trigger their abilities", "Shuffle dealer cards and immediately trigger their negative effect") overrides the baseline engine behavior. Always follow explicit card/ability text.

Canonical effect categories
- On-Select (Instant)
  - Trigger when a player selects that card from the draw pile (before or at confirm).
  - Typical uses: instant currency, immediate reveals, discard/transform operations.
- On-Confirm (Post-Selection)
  - Trigger after the player confirms selection; useful when selection decision must be committed before the effect resolves.
- Passive / While-In-Hand
  - Continuous effect active while the card remains in the player's hand.
  - Important: passive effects apply separately to split hands—attach behavior to the hand in which the card resides.
- On-Stand / On-Dealer-Stand
  - Trigger when the player stands or when the dealer completes drawing and stands.
  - Use this for tallying suits in play, paying per-card rewards, etc.
- On-Discard / On-Destroy
  - Trigger when the card leaves play due to discard, destroy, or other removal.
- Consumable / One-shot
  - Trigger once, then remove the card from the run.
- Meta / Persistent (Upgrades)
  - Permanent or persistent effects purchased via the Back Alley Shop. These persist across runs.

Timing & priority rules (deterministic resolution)
- When multiple effects trigger at the same time, resolve in this deterministic order unless card text specifies otherwise:
  1. Engine-mandated mandatory effects (e.g., dealer auto-draw resolution).
  2. On-Select / On-Confirm effects tied to newly drawn cards (resolve in the order cards were chosen by the player).
  3. Passive effects that change interpretation of other effects (e.g., card-counting UI hints). Passive modifiers are applied before triggered outcomes that depend on them.
  4. On-Stand / On-Dealer-Stand triggers (player’s triggers resolve before environment/dealer triggers unless specified).
  5. On-Discard / On-Destroy.
- If multiple triggers originate from cards controlled by the same controller, allow that controller to choose the resolution order (useful for strategy).

Split / Double specific rules
- Split hands:
  - Cards and their effects remain tied to the hand they are in. Effects that reference "current hand" apply only to that hand.
  - Bet allocation: the original bet is split between both hands (does not duplicate the wager). Each hand resolves independently and pays/loses separately.
- Double:
  - When a double is performed, the bet is increased for that specific hand and that hand receives exactly one card then stands.
  - Any card drawn for a double triggers On-Select/On-Confirm effects normally.

Dealer vs Player triggers
- Default: dealer does not trigger card-back effects.
- Abilities may temporarily or permanently change this (explicit text required). If an ability grants dealer-triggering, that ability determines whether triggers fire immediately when dealer cards are shuffled back in or only when later drawn by the player.

Conflict resolution & overrides
- Explicit card text overrides the canonical rule above. Example: if a card says "When dealer receives this card, immediately trigger its negative effect," follow the card text.
- If two abilities conflict (both set an opposing rule), use the most recent effect with higher explicit priority, or fallback to an explicitly defined priority number on the cards (designers should avoid ambiguous interactions).

Error handling & safe defaults
- If a card references missing state or causes an exception at runtime, engine should:
  1. Log the error with card ID and trigger context.
  2. Apply a safe fallback — prefer doing nothing rather than crashing. Flag the card/entry as "bug: needs fix".
  3. Report and add an item to the Changelog or issue tracker.

Developer guidance
- Map every card to one of the canonical categories above. If a card needs a new timing category, update this page first.
- Keep effect code small and pure (clear trigger -> effect -> cleanup).
- Add automated tests for:
  - Draw and On-Select effects
  - Dealer shuffle behavior (dealer cards shuffled → later picked by player)
  - Split/double interactions
  - Abilities that change triggers (e.g., “dealer triggers”)  

Example canonical entry (for implementers)
- Name: On-Select: GainCashHalfHandOnStand
  - Trigger: On-Stand
  - Effect: When player stands, gain floor(current hand value / 2) credits.
  - Notes: Applies to each hand separately (split applies independently). If the card is in the split hand, effect applies when split hand stands.