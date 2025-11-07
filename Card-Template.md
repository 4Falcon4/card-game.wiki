Use this template when adding or editing card backs in the Card Effects catalogue. Copy the template into a new wiki page or append entries to the Card Effects page.

\-\-\-\
Name: <Card Name>  
Rarity: Common / Uncommon / Rare / Legendary  
Progress: ✅ / 🚧 / 📋 / ❌\
\-\-\-

Positive effect
- Description of the positive effect.
- When it triggers (On-Select / On-Confirm / On-Stand / Passive / On-Discard).

Negative effect
- Description of the negative effect.
- When it triggers.

Behavior notes
- Any interactions with split hands, doubles, insurance, or protection.
- Whether card is single-use or persistent while in hand.

Implementation notes (for devs)
- Pseudo-code or required state variables.
- Edge cases to watch and test cases.

Designer notes
- Rationale and balance considerations.

Changelog
- YYYY-MM-DD — created
- YYYY-MM-DD — wording changed: <note>

Example
---
Name: Alchemy  
Rarity: Common  
Progress: 🚧

Positive effect:
- Gain money equal to floor(hand value / 2) when you stand.

Negative effect:
- Lose money equal to the number of cards in hand when you stand.

Behavior notes:
- Positive and negative both apply at the moment of standing.
- Works per-hand (applies separately to split hands).