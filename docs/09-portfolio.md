# Portfolio

The `/portfolio` page aggregates the signed-in account's positions across every market: open positions with current mark-to-market P&L, resolved positions with realised P&L, and pending disputes. Positions are keyed by the same account_id foreign key used everywhere else.

Portfolio state is a **rendered view over authoritative ledger data**: no separate portfolio-store, no cache, no snapshot. P&L is marked to market by re-reading the current AMM state at render time, and position rows come from the same ledger every trade wrote to, matched to the current session's account_id. The surface is not exposed via a public REST endpoint; it stays behind the authenticated web session for the same reason there are no accounts on the public API: nothing to subpoena for individual users.
