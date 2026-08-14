# Nostr Event Schemas

A conforming venue publishes and consumes three distinct Nostr event kinds. All events are canonical NIP-01 events signed with BIP-340 Schnorr signatures on secp256k1 x-only pubkeys.

## Kind 30078 — Reserves Attestation

NIP-33 addressable event carrying the venue's proof-of-reserves attestation. Published each proof cycle under the venue's Nostr signing key. The event `content` field is a JSON-encoded string on the wire; shown here as a nested object for readability.

```json
{
  "kind": 30078,
  "content": {
    "epoch_id": 42,
    "reserve_ratio": 1.028806,
    "held_piconeros": 12345678901234,
    "outstanding_piconeros": 12000000000000,
    "attestation_count": 3,
    "asset_ids": ["..."],
    "captured_at": "2026-07-16T14:32:00Z"
  },
  "tags": [
    ["d", "<16-char hex, per-cycle>"],
    ["t", "proof-of-reserves"],
    ["epoch", "42"],
    ["ratio", "1.028806"]
  ],
  "created_at": 1721140320,
  "pubkey": "<venue signing pubkey>",
  "id": "<sha256 of canonical serialisation>",
  "sig": "<BIP-340 Schnorr signature>"
}
```

The `d` tag is a 16-character hex hash derived from `SHA256(domain || pubkey_hex || ":" || captured_at_unix)`. Distinct timestamps yield distinct d-tags, so each cycle becomes its own addressable event and Nostr carries the full historical sequence. Binding the d-tag to the per-cycle timestamp deliberately avoids the standard NIP-33 semantic (latest replaces prior for a given d-tag). No part of the tag value on the wire reveals the venue name.

## Kind 30819 — Market Lifecycle

NIP-33 addressable event carrying the current state of a market. Published on every lifecycle transition (deposit confirmed, activated, rejected, expired, resolution submitted, resolution reversed, settled, voided). Replaceable per market: the `(pubkey, kind=30819, d=market_id)` tuple identifies the event, so each republish supersedes the previous state for that market across relays. The `content` field is a JSON-encoded string on the wire; shown here as a nested object for readability.

```json
{
  "kind": 30819,
  "content": {
    "description": "...",
    "resolution_criterion": "...",
    "category": "politics",
    "status": "active",
    "outcome": null,
    "pool": {"yes": 100, "no": 100},
    "unit_size": 10000000000,
    "expiry": "2026-...",
    "resolution_deadline": "2026-...",
    "created_at": "2026-..."
  },
  "tags": [
    ["d", "<market_id>"],
    ["t", "perpwalk-market"],
    ["status", "active"],
    ["category", "politics"],
    ["expiry", "2026-..."],
    ["resolution_deadline", "2026-..."]
  ],
  "created_at": 1721140320,
  "pubkey": "<venue signing pubkey>",
  "id": "<sha256 of canonical serialisation>",
  "sig": "<BIP-340 Schnorr signature>"
}
```

Once the market resolves, an additional `["outcome", "yes"|"no"|"void"]` tag is appended to the tag array on subsequent republishes.

Kind 30819 sits in the NIP-33 parameterized-replaceable range (30000–39999); no widely-deployed prior art. The affirmative filter is the `t=perpwalk-market` topic tag. Relays that don't know about the venue simply ignore the event.

## Kind 1 — Market Comments

Standard NIP-01 kind:1 note signed by the user's [per-venue Nostr keypair](./01-identity-and-keyphrase.md). Two tags, no exceptions. See the [Comments](./10-comments.md) section for the full shape and constraints.

Comments are addressable to a specific market via the `a` tag pointing at the market's `(kind=30819, pubkey=venue, d=market_id)` tuple. The venue accepts comments whose `a` tag references events from the exact venue pubkey and kind. This prevents comments under a forged market_id from another Nostr key polluting the inbox.

## Signature verification

All three kinds follow the standard NIP-01 event id + signature scheme. The event id is `SHA256(canonical_serialisation)` where the canonical form is:

```
[0, pubkey_hex, created_at, kind, tags, content]
```

JSON-encoded per NIP-01. The signature is a BIP-340 Schnorr signature over the event id bytes, produced by the private half of the x-only pubkey. Any client library that speaks NIP-01 can verify these events without venue-specific knowledge. The tag topics and content JSON are the only PERP WALK-specific pieces.
