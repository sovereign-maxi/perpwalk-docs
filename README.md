# PERP WALK Protocol

Reference specification for the PERP WALK prediction market protocol.

PERP WALK specifies a constant-product AMM for binary-outcome prediction markets, denominated in Monero. Markets are creator-resolved with a community dispute window arbitrated by a 2-of-3 federation of independent guardians. Identity is a six-word keyphrase generated client-side; the keyphrase is the account and there is no email, password, or recovery flow. Reserves are held in 2-of-3 native Monero multisig across three independent guardians, with signed proofs published on a cadence. The reference implementation is Tor-native by default.

Source: [github.com/sovereign-maxi/perpwalk](https://github.com/sovereign-maxi/perpwalk)

## Contents

- [Overview](docs/00-overview.md) — architecture at a glance, fee schedule, transport, runtime
- [Identity & Keyphrase](docs/01-identity-and-keyphrase.md) — six-word keyphrase, Argon2id account id, HKDF-derived Nostr keypair
- [AMM Protocol](docs/02-amm-protocol.md) — constant-product FPMM on binary-outcome markets
- [Creator Economics](docs/03-creator-economics.md) — spread share, settlement residual, P&L scenarios

### Flows

- [Market Lifecycle](docs/04-market-lifecycle.md) — proposal, active trading, resolution, settlement
- [Market States](docs/05-market-states.md) — the state set and terminal conditions
- [Listing & Moderation](docs/06-listing-and-moderation.md) — Wilson-score burn decision
- [Resolution & Disputes](docs/07-resolution-and-disputes.md) — creator submission, dispute filing, slashing math
- [Federation & Custody](docs/08-federation-and-custody.md) — 2-of-3 multisig, withdrawal flow, revenue sources

### Data Model

- [Portfolio](docs/09-portfolio.md) — rendered view over the authoritative ledger
- [Comments](docs/10-comments.md) — NIP-01 kind:1 notes on the per-venue Nostr keypair
- [Calibration Leaderboard](docs/11-calibration-leaderboard.md) — accuracy ranking across settled markets

### Verifiability

- [Proof of Reserves](docs/12-proof-of-reserves.md) — HTTP + Nostr + on-chain, verification code
- [Nostr Event Schemas](docs/13-nostr-schemas.md) — kinds 30078, 30819, and 1

### Operational

- [Published Libraries](docs/15-published-libraries.md) — the federation, Monero, storage, and identity primitives

### Reference

- [API](docs/14-api.md) — public HTTP endpoints
- [Threat Model](docs/16-threat-model.md) — what the protocol protects against and what it doesn't
