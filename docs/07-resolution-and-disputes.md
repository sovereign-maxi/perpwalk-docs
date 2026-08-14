# Resolution & Disputes

Resolution is creator-driven and dispute-checked. The creator commits an outcome with their listing deposit at risk. Anyone can dispute by staking. The federation arbitrates disputed markets via its three independent guardians. The protocol enforces the slashing on whoever is wrong.

## Creator submits

At the resolution deadline, the creator submits the outcome (YES or NO). The market transitions from **expired** to **resolving**. The void outcome is federation-only; creators cannot self-void to dodge the choice.

## Dispute filing

While a market is in the **resolving** state, anyone can file a dispute by staking XMR against the creator's outcome.

- **Dispute stake** — A fixed percentage of the creator's initial deposit (`dispute_stake_pct_bps`, in bp). Deterministic and known at market creation: a 1 XMR market at 1000 bp demands 0.1 XMR to dispute, a 100 XMR market demands 10 XMR. Volume, wash-trading, and price movement have no effect.
- **Review threshold** — `max(dispute_floor, ceil(position_holders × dispute_ratio))`. A market with 10 position holders and a floor of 5 needs 5 disputers to trigger review (the floor); a market with 1000 holders at a 0.05 ratio needs 50 (the ratio). Scale-invariant against wash-trading.
- **Settlement block** — A market with un-acknowledged disputes cannot settle. The federation must either acknowledge or reverse the outcome before settlement is permitted.

## Federation arbitration

The federation reviews disputed markets and chooses one of two outcomes:

- **Acknowledge** — The federation sides with the creator. The creator's resolution stands. Every disputer is on the losing side and a partial slash is applied to their dispute stake.
- **Reverse** — The federation sides with the disputers. The creator's resolution flips to the new outcome. Every disputer is fully refunded, no slash. The creator's listing deposit is at risk.

## Slashing math

When the federation acknowledges (creator was right):

```
slash  = stake * dispute_slash_pct / 100
refund = stake - slash
```

`dispute_slash_pct` is configurable per-deployment, clamped to `0..100`. A wrong disputer recovers `1 - dispute_slash_pct%` of their stake; the remainder is slashed. There is no protocol fee on disputes. Slashed stake goes to the federation if the creator's resolution stands, or to the creator if the federation reverses it.

## Void reasons

A market can void through three paths, each producing a distinct downstream signal so operators, dashboards, and archival readers can distinguish them:

- **Creator no-show** — The creator failed to submit an outcome before the grace window expired. The market auto-voids. Positions refund pro rata; the deposit returns to the creator, no penalty.
- **Federation undecidable** — The federation reviewed the market and could not determine a defensible outcome (question was ambiguous, resolution criterion was insufficient, real-world event never definitively occurred). Positions refund pro rata; deposit returns.
- **Operator void** — Operator-initiated void, reserved for exceptional cases (systemic bug in market state, critical infrastructure failure surfaced during resolution). Positions refund pro rata; deposit returns.

## Reference implementation

Default tuning:

- **`dispute_stake_pct_bps`** — `1000` (10% of the creator's listing deposit).
- **`dispute_floor`** — `5` disputers.
- **`dispute_ratio`** — `0.05` (5% of position holders).
- **`dispute_slash_pct`** — `50`. A wrong disputer recovers half their stake; the other half is slashed.
