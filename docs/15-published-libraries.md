# Published Libraries

The reference implementation is built from a set of standalone primitives, each in its own repository. Every library is MIT-licensed and independently forkable.

- **[Blueprint](https://github.com/sovereign-maxi/blueprint)** — Shared design system: CSS custom properties, LiveView function components, and formatting helpers. Products layer their own accent colour and product-specific styles on top.
- **[Cartel](https://github.com/sovereign-maxi/cartel)** — Federation runtime: peer membership, encrypted replication, cross-node consensus. The bones of the 2-of-3 guardian mesh.
- **[Cashew](https://github.com/sovereign-maxi/cashew)** — secp256k1 primitives (BDHKE + Schnorr), implemented as a Rust NIF. Used for BIP-340 Schnorr signing of Nostr event publication.
- **[Darks](https://github.com/sovereign-maxi/darks)** — Monero orchestration: wallet-rpc client, native multisig ceremony, transaction construction, subaddress management.
- **[Locker](https://github.com/sovereign-maxi/locker)** — Storage primitives: write-ahead log, atomic counters, pluggable backends. Keeps market and federation state durable across restarts.
- **[Locksmith](https://github.com/sovereign-maxi/locksmith)** — Identity primitive: six-word keyphrase mapped to an Argon2id account tag, with no email, password, or recovery flow in the picture.
- **[Seer](https://github.com/sovereign-maxi/seer)** — Anti-sybil primitives: PoW challenges, rate limiting, circuit extraction. Sits between Tor and the venue.
- **[Vault](https://github.com/sovereign-maxi/vault)** — Reserve proof generation, attestation, and deficit detection. Powers the `/api/reserves` endpoint.

The [PERP WALK reference implementation](https://github.com/sovereign-maxi/perpwalk) composes these into a working venue. Fork any primitive independently or the whole set together.
