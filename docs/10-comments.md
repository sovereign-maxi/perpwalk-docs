# Comments

Every market has a comment surface backed by Nostr. Comments are **NIP-01 kind:1 notes** signed with the author's [per-venue Nostr keypair](./01-identity-and-keyphrase.md) and published to configured relays. Discovery works both directions: comments authored on the venue post out to relays, and comments authored elsewhere referencing the venue's market pubkey are ingested from relays into the market's inbox.

## Comment event shape

A comment is a kind:1 note with exactly two tags:

```json
{
  "kind": 1,
  "content": "<user's comment body, trimmed, ≤ 5000 bytes>",
  "tags": [
    ["t", "perpwalk-market-comment"],
    ["a", "30819:<venue_pubkey_hex>:<market_id>"]
  ],
  "created_at": <unix_ts>,
  "pubkey": "<author's per-venue x-only Schnorr pubkey>",
  "id": "<sha256 of canonical NIP-01 serialisation>",
  "sig": "<BIP-340 Schnorr signature of id>"
}
```

The `t` tag is the topic filter for relay-side discovery. The `a` tag is a NIP-33 addressable reference to the market: `<kind>:<pubkey>:<d_tag>` where `kind = 30819` is the market lifecycle kind, `pubkey` is the venue's Nostr signing pubkey, and `d_tag` is the market_id.

## Author identity

The author signs with the seckey [HKDF-derived](./01-identity-and-keyphrase.md) from their keyphrase. Same keyphrase, same pubkey, on this venue only. The composer module never sees the keyphrase; the web session holds the derived seckey in in-process memory for the lifetime of the login and passes it to the composer at submit time. Nothing persists to disk.

## Local-first ingestion

When a user submits a comment, the composer builds and signs locally, then direct-injects into the venue's comment inbox before fanning out to relays. The author sees their comment immediately without waiting on Tor round-trips; the inbox's event-id dedup absorbs the eventual relay echo. If Tor or a specific relay is slow, the local copy still lands.

## Constraints

Content is trimmed and required non-empty. Cap is 5000 bytes to preserve rendered-feed legibility and to bound Tor bandwidth per submission.
