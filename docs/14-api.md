# Public Endpoints

Read-only JSON endpoints with no authentication and no user-identifying data exposed. Interactive market trading is served through the authenticated web interface rather than a REST API. User-state surfaces stay off the public API for the same reason there are no accounts: no user records for a subpoena to reach through.

All endpoints return `application/json; charset=utf-8`. The protocol is transport-agnostic — a venue may serve these endpoints over any HTTP transport. The reference implementation deploys as a Tor hidden service; the `curl` examples below assume that shape (route through Tor SOCKS at `127.0.0.1:9050` — Tor Browser's default — or `torsocks`). A venue on clearnet is the same API without the SOCKS hop.

## GET /api/reserves

Latest signed proof of reserves.

Returns the most recent reserves attestation as a signed JSON object. See [Proof of Reserves](./12-proof-of-reserves.md) for the field-by-field reference.

**Auth:** None.

**Path parameters:** None.

**Query parameters:** none.

**Request:**

```shell
curl --socks5-hostname 127.0.0.1:9050 \
     http://<venue>.onion/api/reserves
```

**Response · `200 OK`:**

```json
{
  "ratio": 1.028806,
  "held_piconeros": 12345678901234,
  "outstanding_piconeros": 12000000000000,
  "proof": "a1b2c3d4...",
  "attestation_count": 3,
  "threshold_signature": "9f8e7d...",
  "nostr_event_id": "1122334455...",
  "timestamp": "2026-07-16T14:32:00Z",
  "verifier": {
    "nostr_publisher_pubkey": "5566778899...",
    "nostr_pubkey_curve": "secp256k1-bip340",
    "guardian_signer_pubkey": "aabbccddee...",
    "guardian_pubkey_curve": "ed25519",
    "threshold_signature_input": "Vault.Proof.canonical_bytes/1"
  }
}
```

## GET /api/reserves/history

Paginated history of proofs, most recent first.

Returns up to `limit` historical proofs in the same signed-attestation format as `/api/reserves`.

**Auth:** None.

**Path parameters:** None.

**Query parameters:**

- **`limit`** — Integer, optional. Number of proofs to return, clamped to `1..100`. Default `20`.

**Request:**

```shell
curl --socks5-hostname 127.0.0.1:9050 \
     "http://<venue>.onion/api/reserves/history?limit=5"
```

**Response · `200 OK`:**

```json
{
  "proofs": [
    {
      "ratio": 1.028806,
      "held_piconeros": 12345678901234,
      "outstanding_piconeros": 12000000000000,
      "proof": "a1b2c3d4...",
      "attestation_count": 3,
      "threshold_signature": "9f8e7d...",
      "nostr_event_id": "1122334455...",
      "timestamp": "2026-07-16T14:32:00Z"
    },
    {
      "ratio": 1.024512,
      "held_piconeros": 12300000000000,
      "outstanding_piconeros": 12000000000000,
      "proof": "b2c3d4e5...",
      "attestation_count": 3,
      "threshold_signature": "8e7d6c...",
      "nostr_event_id": "2233445566...",
      "timestamp": "2026-07-16T13:32:00Z"
    }
  ],
  "limit": 5,
  "cursor": null,
  "verifier": {
    "nostr_publisher_pubkey": "5566778899...",
    "nostr_pubkey_curve": "secp256k1-bip340",
    "guardian_signer_pubkey": "aabbccddee...",
    "guardian_pubkey_curve": "ed25519",
    "threshold_signature_input": "Vault.Proof.canonical_bytes/1"
  }
}
```

The `cursor` field is reserved for future pagination and is currently always `null`.

## GET /health/live

Liveness probe.

Returns `200 OK` once the server process is responsive. Does not check whether the application is ready to serve traffic.

**Auth:** None.

**Path parameters:** None.

**Query parameters:** none.

**Request:**

```shell
curl --socks5-hostname 127.0.0.1:9050 \
     http://<venue>.onion/health/live
```

**Response · `200 OK`:**

```json
{"status": "ok"}
```

## GET /health/ready

Readiness probe.

Returns `200 OK` once the application supervision tree is up and the venue is ready to serve traffic. Returns `503 Service Unavailable` during boot before the supervision tree has started.

**Auth:** None.

**Path parameters:** None.

**Query parameters:** none.

**Request:**

```shell
curl --socks5-hostname 127.0.0.1:9050 \
     http://<venue>.onion/health/ready
```

**Response · `200 OK`:**

```json
{"status": "ok"}
```

**Response · `503 Service Unavailable`:**

```json
{"status": "starting"}
```

## Rate Limiting

The API pipeline runs through the same request gate as the web interface: Tor circuit ID + rate limiting. Sensible clients cache the response for at least the proof-cycle interval, since most callers do not need per-second freshness on reserves numbers.
