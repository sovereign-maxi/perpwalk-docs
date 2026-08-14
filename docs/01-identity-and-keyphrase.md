# Identity & Keyphrase

Identity is a **six-word keyphrase** generated client-side at first login. The keyphrase itself is the account. There is no email, password reset, or recovery flow. From the keyphrase a conforming implementation deterministically derives three things:

- **Account ID** — Argon2id 32-byte tag over the normalised keyphrase (uppercase, trimmed, hyphen-joined). Every market, vote, position, and quote references the account ID as an internal foreign key.
- **Handle** — Deterministic display name of the form `adjective-animal-NNNN` (e.g. `swift-otter-7421`) derived from the account ID via HMAC-SHA256 with a fixed domain separator. Same keyphrase always yields the same handle.
- **Per-venue Nostr keypair** — 32-byte secp256k1 seckey derived via HKDF-SHA256 (salt `perp-walk-nostr-v1`, IKM = normalised keyphrase). The corresponding BIP-340 x-only Schnorr pubkey signs market comments. The keypair is scoped to this venue only, with no cryptographic relationship to any external Nostr identity.

## Server-side storage

A conforming venue holds account balances against the Argon2id-derived account id. It does not store, transmit, or log the keyphrase itself. Sessions carry the derived Nostr seckey in in-process memory only for the lifetime of the session (used to sign comments at submit time); the seckey is never persisted.

## Reference implementation

Keyphrase normalisation, derivation, and account-tag computation are provided by the `locksmith` primitive. The web session holds the derived Nostr seckey in BEAM process memory for the login lifetime and hands it to the comment composer at submit time. Nothing about the keyphrase or the derived seckey is written to disk.
