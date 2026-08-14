# Federation & Custody

A conforming venue runs as a **2-of-3 federation**. Three independent guardians hold key shares for the native Monero multisig wallet that secures venue reserves. Guardians communicate exclusively over Tor and coordinate through a replicated log with leader election and consensus.

## Guardian availability

- **1 guardian offline** — Venue continues normally. 2-of-3 can sign withdrawals. State replicates when the offline guardian returns.
- **2 guardians offline** — No withdrawals can be processed. Venue degrades to read-only until 2-of-3 are reachable.
- **1 guardian compromised** — Reserves remain protected by the multisig threshold. The compromised key is rotated as part of recovery.
- **2 guardians compromised** — The threshold is breached. Reserves can be moved by the attacker. This is the residual risk that 2-of-3 federation cannot eliminate.

## Custody model

Reserves sit in a native Monero 2-of-3 multisig wallet: no wrapper, no sidechain, no custodial token. The safety property comes from Monero itself; the coordination layer just orchestrates signing rounds. Every withdrawal, whether user-initiated or federation-revenue sweep, requires cooperative signing by any two of three guardians.

## Withdrawal flow

1. **User submits withdrawal** — The account balance is debited immediately in the internal ledger. A signed payout intent is queued for the multisig pipeline.
2. **Rules-engine authorisation** — A deterministic rules engine validates the withdrawal against the debit, balance sufficiency, and any deployment-configured limits, reading from the same authoritative ledger every guardian sees. Each guardian evaluates independently; only intents passing on every reachable guardian advance.
3. **Cooperative signing** — Native Monero multisig signing rounds run guardian-to-guardian over Tor. Any 2-of-3 produces a valid transaction. The third guardian's absence or refusal blocks nothing; the threshold is met.
4. **Broadcast** — The signed transaction is broadcast to the Monero network via the venue's Tor-routed daemon. The user's payout confirms on-chain like any other Monero send.

## Federation revenue

Three sources contribute to federation revenue. The running tally is exposed via a constant-time read against a counter-backed ledger.

- **Slashed dispute stakes** — When a dispute resolves against the disputer (creator was right), a configurable percentage of the stake is forfeited to the federation.
- **Forfeited creator deposits** — Community-rejected markets (downvoted past the burn threshold) forfeit the creator's listing deposit. Activated markets do NOT contribute: the deposit is the pool seed and returns to the creator at settlement or void.
- **Trade spread** — Every position records the 1.5% spread captured at quote time. At settlement the accumulated spread splits into the 1.25% federation share and the 0.25% creator share. Voided markets refund traders fully, including spread.

## Reference implementation

Federation coordination and Monero orchestration are provided by the `cartel` and `darks` primitives respectively. The `breakdown/0` return shape from the revenue ledger is:

```elixir
%{
  total_piconeros:             non_neg_integer(),
  slashed_piconeros:           non_neg_integer(),
  burned_piconeros:            non_neg_integer(),
  spread_total_piconeros:      non_neg_integer(),
  federation_spread_piconeros: non_neg_integer(),
  creator_spread_piconeros:    non_neg_integer(),
  slash_count:                 non_neg_integer(),
  burn_count:                  non_neg_integer(),
  settled_market_count:        non_neg_integer()
}
```

`Ledger.reconcile/0` periodically cross-checks the live counters against a fresh derivation from the status indexes. A mismatch surfaces either a counter-maintenance bug or genuine accounting drift for review.
