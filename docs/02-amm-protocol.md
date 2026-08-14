# AMM Protocol

Each market has YES and NO pools whose reserves are **integer contract counts**, not XMR amounts. The constant-product invariant `K = YES × NO` defines the pricing curve. Marginal probability of YES is `NO / (YES + NO)`. The two probabilities sum to 1 at the marginal point (before the spread is applied).

This is a **Polymarket-style FPMM** (Fixed Product Market Maker) on conditional tokens. A buy is modelled as a *1:1 collateral split*: the buyer's `amm_cost` mints fresh YES + NO pairs into the pool, then the buyer takes their `contracts` out of the enlarged pool.

Trades are **quantity-input**: the caller specifies how many contracts to buy, and the AMM returns the cost. Cost is in the same unit as the pool reserves (contract-count-equivalent), translated to XMR via the market's `unit_size`.

## Buying YES

```
b            = yes + no - contracts
discriminant = b² + 4 * contracts * no
sqrt_d       = ceil(sqrt(discriminant))
amm_cost     = ceil((sqrt_d - b) / 2)
new_yes      = yes + amm_cost - contracts
new_no       = no + amm_cost
total        = amm_cost + ceil(amm_cost * 0.015)
```

The buyer's `amm_cost` mints `amm_cost` YES and `amm_cost` NO contracts into the pool (the conditional-tokens split). The buyer then takes `contracts` YES out, leaving `yes + amm_cost - contracts` in the YES pool and `no + amm_cost` in the NO pool. The constant product `K` is preserved (drifting fractionally upward via ceiling rounding, in the venue's favour). A 1.5% spread is added on top via ceiling division, with fractional remainders also favouring the venue. Each YES contract pays `unit_size` XMR if the market resolves YES, zero if NO.

## Buying NO

```
b            = no + yes - contracts
discriminant = b² + 4 * contracts * yes
sqrt_d       = ceil(sqrt(discriminant))
amm_cost     = ceil((sqrt_d - b) / 2)
new_no       = no + amm_cost - contracts
new_yes      = yes + amm_cost
total        = amm_cost + ceil(amm_cost * 0.015)
```

Symmetric to Buying YES with the pool roles reversed. Each NO contract pays `unit_size` XMR if the market resolves NO, zero if YES.

## Example

Market seeded at `yes = 100`, `no = 100` (a 1 XMR listing deposit at the 0.01 XMR unit size), so `K = 10,000`. Marginal probability of YES is `100 / 200 = 0.5`. Larger deposits scale linearly: a 5 XMR deposit seeds the pool at 500 / 500, keeping slippage flat at the same trade sizes.

A trader buys 50 YES contracts:

```
b            = 100 + 100 - 50 = 150
discriminant = 150² + 4 * 50 * 100 = 42,500
sqrt_d       = ceil(206.155) = 207
amm_cost     = ceil((207 - 150) / 2) = 29
new_yes      = 100 + 29 - 50 = 79
new_no       = 100 + 29 = 129
total        = 29 + ceil(29 * 0.015) = 29 + 1 = 30

new_K        = 79 * 129 = 10,191      (drifted up via ceiling)
new_p_yes    = 129 / (79 + 129) ≈ 0.620
```

The trader paid 30 cost-units for 50 YES contracts. The marginal probability of YES rose from 0.50 to ~0.620 because the buy minted fresh YES+NO into the pool and the buyer took YES out, leaving NO larger relative to YES. If the market resolves YES, they redeem 50 × `unit_size` XMR. If NO, they redeem zero.

See [Creator Economics](./03-creator-economics.md) for a table of pool-end states and creator P&L across a range of flow patterns starting from the same 100 / 100 seed.

## Void resolution

When a market is voided (see [Resolution & Disputes](./07-resolution-and-disputes.md)), all open positions refund pro rata at the AMM-implied price at invalidation, less the protocol and creator fees already collected on entry. No winning side, no losing side; the pools unwind back to position holders.
