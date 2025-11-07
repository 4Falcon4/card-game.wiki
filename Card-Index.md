This index explains how abilities are organized in the wiki and the recommended workflow for adding or editing cards and effects. It’s a short navigation hub pointing to the authoritative rule references and the card catalogue.

Pages
- [[Effect Reference]] — Canonical timing, triggers, precedence, and engine assumptions (the authoritative rules implementers should follow).
- [[Card Backs & Rarities]] — Data model for card backs: name, rarity, positive/negative, how they appear in the UI.
- [[Card Effects]] — Catalogue of card-back designs (grouped by rarity). For long or complex cards, individual card pages may be created.
- [[Card Template]] — Template for adding or editing card entries.

Recommended workflow
1. Author drafts or updates a card entry using the Card Template.
2. Link to the relevant canonical rules in [[Effect Reference]] (e.g., “On-Select / On-Stand”) so implementers know expected timing.
3. Mark progress status (✅/🚧/📋/❌) and add implementation notes and tests if applicable.
4. If card is complex (legendary, WIP, or implementation-sensitive), create a per-card page and link it from Card Effects.

Maintenance notes
- Effect Reference is authoritative: card wording must map to one of the canonical effect types there. If a card requires a new effect type, add it to Effect Reference first.
- Keep one canonical Card Effects catalogue for quick browsing; split out pages for complex cards as needed.