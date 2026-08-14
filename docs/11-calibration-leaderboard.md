# Calibration Leaderboard

The `/leaderboard` page ranks accounts by resolution accuracy across settled markets. There is no rewards program, treasury, or on-chain reputation record attached to it.

## Metric

Each account's ranking is computed from resolved positions only. Voided markets are excluded from the denominator entirely, so they neither help nor hurt calibration. A minimum floor of resolved positions is required to appear on the ranking.

Columns:

- **rank** — Sort order by accuracy percentage among accounts meeting the resolved-position floor.
- **handle** — Deterministic `adjective-animal-NNNN` from the account_id. Same account, same handle. There is no display-name editing surface; the handle IS the identity on public surfaces.
- **resolved** — Count of settled positions across all markets. Voided markets not counted.
- **wins / losses** — Positions on the winning side / losing side of settled markets, respectively.
- **%** — Wins ÷ resolved. The single sortable accuracy metric.
- **last active** — Relative time since the account's most recent trade or resolution.

## Privacy surface

Aggregate only: no per-position detail is exposed on the leaderboard, no market IDs, no dates, no XMR amounts. An observer sees that `swift-otter-7421` has resolved 47 positions at 68% accuracy; they cannot see which markets, which sides, or at what sizes. The handle is deterministic from the account_id and reveals no other information about the underlying keyphrase.

## Live updates

The page refreshes the ranking whenever a market settles or voids. A short periodic tick keeps relative-time labels ("last active") fresh between events.

## Reference implementation

- **Minimum resolved-position floor** — `3` positions (raises as launch volume justifies).
- **Relative-time tick** — `30` seconds.
