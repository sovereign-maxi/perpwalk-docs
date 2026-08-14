# Threat Model

## What the protocol protects against

- **Identity correlation** — No accounts. Identity is a six-word keyphrase, never transmitted in plaintext. The venue holds balances against the Argon2id-derived account_id. No way to associate a balance with a real identity.
- **Stablecoin freezes** — Settlement is in Monero, with no stablecoin issuer or company sitting between a balance and its owner.
- **Records requests** — No accounts, no KYC documents, no transaction history tied to identities at the protocol layer. There is nothing to compel a venue to hand over about a specific user because no such association exists.
- **Single-guardian theft** — Reserves in 2-of-3 native Monero multisig across three independent guardians. No single guardian can unilaterally move coins.
- **Single-server seizure** — Guardians are geographically distributed. Seizure of one leaves the other two operational. Venue continues with 2-of-3 online.

## What the protocol does not protect against

- **Two-guardian compromise** — If two of three guardians are simultaneously compromised, the multisig threshold is breached and reserves can be moved. This is the highest-severity threat, requiring coordinated action against two anonymous, geographically distributed guardians. Difficult, but not impossible: this is the residual risk that 2-of-3 federation cannot eliminate.
- **Resolution manipulation** — A malicious creator can submit the wrong resolution. A well-funded attacker can flood the dispute window to slow federation review. Neither can move funds (the multisig threshold still applies), but a delayed or contested settlement is real. The slash on wrong disputers makes spam expensive; trade large positions only on liquid markets.
- **Endpoint compromise** — If your device is compromised (keylogger, screen capture, malware), the venue cannot help you. Universal limitation across every system that requires you to type a secret. Use a clean device, ideally a dedicated Tor Browser session on hardened hardware.
- **Loss of keyphrase** — No recovery by design. Enabling it would mean tying the account to something else (an email, a phone, a hardware token) that the architecture doesn't collect. Lose the keyphrase and the position goes with it, the way physical cash does.
- **Browser fingerprinting** — Browsers that leak fingerprinting data (canvas, fonts, timezone) can correlate sessions across observers. Use Tor Browser.

## Reference implementation deployment posture

The reference implementation is designed to run as a Tor hidden service, with Monero RPC and Nostr publishing also routed through Tor. Under that deployment posture, additional threats are addressed:

- **IP identification** — Tor hidden service throughout. User IPs are never received by the venue's infrastructure. Not logged and deleted — never transmitted.
- **Clearnet exposure** — Monero RPC and outbound Nostr publishing also route through Tor. Nothing about the venue's network activity is visible on clearnet.

These are choices of the reference implementation's Tor deployment shape. A venue implementing the protocol on different infrastructure would need to solve the equivalent problems in its own way.

- **Tor network attacks** — A global passive adversary with visibility into a Tor user's ingress and a Tor-hosted venue's ingress could theoretically correlate traffic. Known limitation of Tor hidden services, not specific to any venue. Sufficient for most threat models.
