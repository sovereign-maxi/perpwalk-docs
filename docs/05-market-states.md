# Market States

Each market sits in one state at a time, with the protocol driving every transition. Disputes are tracked separately; an open dispute leaves the state alone but blocks settlement until the federation reviews it.

- **Awaiting Deposit** — Market created. Awaiting the creator's escrow deposit to confirm on-chain. No trading.
- **Pending** — Deposit confirmed. Community is voting up or down on the proposal during the pending window. Sufficient downvotes forfeit the deposit and reject the market.
- **Rejected** — Wilson-score lower bound on the downvote proportion crossed the burn threshold. Creator's deposit is forfeited to the federation as venue revenue. Terminal state.
- **Active** — Pending window passed without rejection. AMM accepts buys and sells until the expiry date.
- **Expired** — Expiry date reached. Trading is frozen. Awaiting creator resolution (or scheduler auto-void if the creator no-shows past the grace window).
- **Resolving** — Creator submitted a resolution. Dispute window open. The federation reviews disputes and either acknowledges or reverses the outcome before settlement can proceed.
- **Settled** — Resolution final. Winning contracts redeemable for unit-size XMR; losing contracts redeem zero. Terminal state.
- **Voided** — Auto-voided by the scheduler (creator no-show past grace window), federation-decided undecidable, or operator-voided. All positions refund pro rata. Terminal state.
