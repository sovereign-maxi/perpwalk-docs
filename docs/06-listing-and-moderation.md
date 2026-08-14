# Listing & Moderation

Listing is community-gated. Anyone with a balance can propose a market. The community votes up or down during the pending window, and sufficient downvote consensus rejects the market and burns the creator's deposit to the federation. There is no positive quorum to clear. A market activates automatically when the pending window expires without rejection.

## Categories

Every market is filed under one of seven fixed categories. The set is closed: adding a category is a deliberate code-level change, not a runtime configuration knob.

- **Politics** — Elections, appointments, geopolitical events, government actions.
- **Crypto** — Protocol upgrades, price milestones, exchange events, on-chain outcomes.
- **Finance** — Macro indicators, corporate earnings, market moves, monetary policy.
- **Sports** — Match outcomes, tournament results, records, roster moves.
- **Entertainment** — Media releases, awards, box office, streaming performance.
- **Science & Tech** — Research milestones, product launches, technical benchmarks.
- **Culture** — Social trends, viral events, cultural milestones.

## Burn decision — Wilson score lower bound

Rejection uses the **lower bound of a one-sided Wilson score confidence interval** on the downvote proportion. A market is rejected when the Wilson lower bound crosses the configured cutoff *and* total votes meet the minimum floor. Both knobs are read from application config and can be tuned per-deployment.

- **Wilson lower-bound cutoff** — Cutoff on the Wilson lower bound of the downvote proportion. When the Wilson lower bound crosses this cutoff — and total votes meet the minimum floor — the market rejects.
- **Minimum vote floor** — Absolute floor of total votes before a burn can fire. Below this, no burn regardless of the Wilson value.
- **Confidence z-score** — Z-score for the Wilson interval width.

## Rejection outcome

A rejected market forfeits the creator's deposit to the federation as revenue and terminates. The operator never makes a content call; malformed, ambiguous, duplicative, and unresolvable markets all fail through the same downvote path.

## Reference implementation

Default tuning:

- **Wilson lower-bound cutoff** — `0.6`.
- **Minimum vote floor** — `5` total votes.
- **Confidence z-score** — `1.96` (≈ 95% confidence).
