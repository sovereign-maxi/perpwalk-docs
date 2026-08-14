# Overview

PERP WALK specifies a constant-product AMM for binary-outcome prediction markets, denominated in Monero. Markets are creator-resolved with a community dispute window arbitrated by a 2-of-3 federation of independent guardians. Identity is a six-word keyphrase generated client-side; the keyphrase is the account and there is no email, password, or recovery flow. Reserves are held in 2-of-3 native Monero multisig across three independent guardians, with signed proofs published on a cadence.

## Protocol properties

- **Protocol fee** — 1.25% per trade, collected on the venue-side leg of the spread.
- **Creator fee** — 0.25% per trade, collected on the creator-side leg of the spread.
- **AMM spread** — 1.5% above the curve cost on every trade, split as the fees above.
- **Settlement** — Monero (XMR). Deposits credit after a fixed on-chain confirmation count; withdrawals go out through the federation multisig.
- **Custody** — 2-of-3 native Monero multisig across three independent guardians. No wrapper, no sidechain, no custodial token.
- **Identity** — Six-word keyphrase, Argon2id-derived account id, HKDF-derived per-venue Nostr keypair. No accounts in the traditional sense.
- **Reserves** — Held-vs-outstanding ratio published via HTTP + Nostr on a per-deployment cadence, cross-signable across both channels.

## Reference implementation

The specific choices this reference implementation makes; a conforming venue is free to make different ones.

- **Deposit confirmations (default)** — 2 confirmations before credit.
- **Listing deposit bounds (default)** — 1 XMR floor to 100 XMR ceiling in 1 XMR steps.
- **AMM unit size (default)** — 0.01 XMR per contract. Combined with the deposit bounds this means a floor-deposit market seeds at 100/100 contracts and a ceiling-deposit market at 10,000/10,000.
- **Transport** — Tor hidden service (v3 onion) throughout, including Monero RPC.
- **Runtime** — Elixir/OTP on the BEAM VM. Fault-tolerant supervision trees.
