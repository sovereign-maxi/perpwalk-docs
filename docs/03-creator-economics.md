# Creator Economics

The creator's deposit **IS** the pool. A conforming venue does not add market-maker capital. Every contract is paid out at resolution from the deposit plus whatever collateral has come in from trades since the market activated.

Listing deposits are bounded per deployment; combined with the AMM `unit_size` they determine initial pool depth. In the reference implementation, deposits range from the `1 XMR` floor to the `100 XMR` ceiling in `1 XMR` steps, and the `0.01 XMR` unit size means a floor-deposit market starts with **100 YES + 100 NO** contracts of depth, a 10 XMR deposit starts with 1000 / 1000, and a 100 XMR deposit with 10,000 / 10,000. Depth scales linearly with the deposit.

Creators earn from two places. **Spread share** pays out at trade time and doesn't care about the eventual outcome. **Settlement residual** depends on which side wins and how trading moved the pool.

## Spread share

The 1.5% AMM spread splits 1.25% to the federation and 0.25% to the creator. Every matched YES+NO pair pays the spread twice (once on the YES buy, once on the NO buy).

## Settlement payout

At settlement the creator gets *residual on the winning side* × `unit_size`, paid in XMR. So `pool.yes × unit_size` when YES wins, `pool.no × unit_size` when NO does.

Pools that end up close to where they started pay back close to the full deposit. Pools that finish skewed toward one side return whatever's left of the winner. There is no venue subsidy, no insurance fund, and no scenario where the creator owes more than the deposit.

## Voiding

A market that voids refunds the creator's full deposit, no penalty. Trader positions also refund pro rata at the AMM-implied price at invalidation.

## Scenarios

Each scenario starts from a floor-deposit seed: 1 XMR deposit, 0.01 XMR unit size, pool at 100 / 100. **Creator P&L** is deposit-in less everything received back (settlement payout from the winning side's residual, plus the 0.25% per-trade spread share). See the [AMM Protocol](./02-amm-protocol.md) example for the pool-update construction.

| Flow | Pool at Settlement | Outcome | Creator P&L |
| --- | --- | --- | --- |
| No trades | 100 / 100 | YES or NO | 0 (deposit returns in full) |
| 50 YES bought | 79 / 129 | NO wins | +0.29 XMR (pool moved away from winner) |
| 50 YES bought | 79 / 129 | YES wins | −0.21 XMR (pool moved toward winner) |
| 99 YES bought | 63 / 162 | NO wins | +0.62 XMR |
| 99 YES bought | 63 / 162 | YES wins | −0.37 XMR |
| 50 YES then 50 NO (round trip) | 101 / 101 | YES or NO | ≈ +0.01 XMR (small drift in the venue's favour) |
| Any | Any | Voided | 0 (deposit returns in full) |
