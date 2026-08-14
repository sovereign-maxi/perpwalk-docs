# Market Lifecycle

A market moves through four phases from proposal to settlement. Each transition is protocol-driven; the operator never makes a content call on individual markets.

1. **Proposal & pending window** — Creator submits question, resolution criterion, resolution date, category, and listing deposit. Once the deposit confirms, the market enters the **pending** state. The community votes up or down during the pending window. A Wilson-score lower bound on the downvote proportion above the burn threshold rejects the market and forfeits the deposit to the federation. Otherwise the scheduler activates the market when the window expires.

2. **Active trading** — The creator's deposit seeds initial pool reserves symmetrically. The AMM accepts trades, with prices updating under the constant-product rule, until the expiry date freezes trading.

3. **Creator resolution & dispute** — Creator submits YES or NO, transitioning the market to the **resolving** state. Anyone can stake to dispute. The federation reviews disputed markets and either acknowledges the creator's outcome or reverses it. Settlement is blocked until disputes are resolved.

4. **Settlement** — Winning contracts pay `unit_size` XMR each. Losing contracts pay zero. Voided markets refund pro rata at the AMM-implied price at invalidation, less fees.

See [Market States](./05-market-states.md) for the full state set and terminal conditions, [Listing & Moderation](./06-listing-and-moderation.md) for the burn-decision math, and [Resolution & Disputes](./07-resolution-and-disputes.md) for the dispute and slashing rules.
