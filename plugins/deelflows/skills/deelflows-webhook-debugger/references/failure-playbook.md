# Webhook failure playbook

## Delivery lifecycle

```text
Pending ── attempt 1 ── 2xx ──> Succeeded
              │
              └─ fail ─> Failed (next_retry_at ≈ +10 s, +1 min, +5 min, +30 min, ±20% jitter)
                           └─ attempt 5 fails ─> DeadLettered  (replay with webhook_replay)
25 consecutive failures on one subscription ─> subscription disabled (webhook_update enabled:true after the fix)
```

- Timeout per attempt: 5 seconds.
- Redirects are not followed.
- Retries of one delivery keep the same `X-DeelFlows-Delivery` and body.
- `webhook_replay` creates a **new** delivery (new id, `replay_of` = old id)
  with the original body timestamp.
- `webhook_test` sends the subscription's first event (or `event`) with
  `test: true` at the top level and in `data`.

## Symptom → cause → fix

| Evidence                  | Likely cause                                                      | Fix                                                                                            |
| ------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `http_status` 401 / 403   | Signature computed over parsed / re-serialised JSON               | Verify over the raw body bytes (`express.raw`, `request.body()` / `get_data()`, `php://input`) |
| 401 after it used to work | Secret rotated, or the receiver has an old secret                 | Update the receiver's env var; rotate if unsure                                                |
| 401 only sometimes        | Clock skew > 300 s, or comparing against the wrong header         | Sync the server clock (NTP); read `X-DeelFlows-Timestamp`                                      |
| 401 behind a WAF / CDN    | Proxy rewrites or decompresses the body, or blocks the user agent | Bypass body transforms for the route; allowlist the path                                       |
| 400 / 422                 | Receiver validation expects another shape                         | Envelope is `{ id, event, workspaceId, timestamp, data }`; switch on `event`                   |
| 404 / 405                 | Wrong path or method; route not deployed                          | Fix `url` with `webhook_update`; the receiver must accept POST                                 |
| `redirect`                | http→https, apex→www, trailing slash                              | Use the final URL exactly                                                                      |
| `timeout`                 | Work done before answering (CRM API calls, DB writes)             | Return 2xx first, process from a queue                                                         |
| `tls`                     | Expired or incomplete certificate chain, self-signed              | Fix the certificate; include intermediates                                                     |
| `dns`                     | Typo, record not propagated                                       | Check the hostname resolves publicly                                                           |
| `refused`                 | Server down, firewall, wrong port                                 | Open 443 to the internet                                                                       |
| `blocked`                 | URL resolves to a private / loopback address                      | Use a public endpoint (a tunnel for local testing)                                             |
| 5xx                       | Bug in the receiver                                               | Their logs at `created_at`, filter by delivery id                                              |
| 429                       | Receiver rate limiting                                            | Raise the limit for this route or queue                                                        |
| Event never arrives       | Not subscribed, subscription disabled, or it is a Journey step    | `webhook_list` events / enabled; Journey section below                                         |
| Processed twice           | Retries after a slow 2xx, or a replay                             | De-duplicate on delivery id and a business key                                                 |
| Out of order              | Retries and parallel deliveries                                   | Compare `timestamp` / `updatedAt` in `data`; last write wins                                   |

## Reproduce the signature

Use the exact bytes received (log the raw body once) and the timestamp header.

```bash
printf '%s.%s' "$TS" "$RAW_BODY" | openssl dgst -sha256 -hmac "$DEELFLOWS_WEBHOOK_SECRET" -hex
```

```js
// node -e
const c = require("crypto");
console.log(
  c
    .createHmac("sha256", process.env.DEELFLOWS_WEBHOOK_SECRET)
    .update(`${process.env.TS}.${process.env.RAW_BODY}`)
    .digest("hex")
);
```

```python
import hmac, hashlib, os
print(hmac.new(os.environ["DEELFLOWS_WEBHOOK_SECRET"].encode(), f'{os.environ["TS"]}.{os.environ["RAW_BODY"]}'.encode(), hashlib.sha256).hexdigest())
```

Compare with the part after `v1=`. Mismatch with the right secret means
the body bytes differ: pretty-printing, key reordering, a trailing newline,
or a character-set conversion.

## Journey "Call webhook" steps

- Configured on the Journey step itself.
- Event header `journey.webhook`; delivery id `<runId>:<nodeId>`, stable
  across its retries.
- Signed with the **Workspace Journey webhook secret** (Settings ›
  Webhooks), not a subscription secret; same `v1=` HMAC scheme.
- 3 attempts in all, a second or so apart, 5 second timeout each; only
  408, 429 and 5xx answers are retried (a 401 or 404 is not). After that
  the Journey **continues without it**: the call is not retried later, is
  not in `webhook_deliveries`, and cannot be replayed with `webhook_replay`.
  A receiver that is down for a minute loses those calls, so make it
  queue-first and highly available.
- Fix the receiver, then re-run affected Contacts through the Journey if
  needed (journey-architect skill).

## Recovery procedure

1. `webhook_test` until `delivered: true`.
2. `webhook_deliveries { "webhook_id", "status": "DeadLettered", "limit": 50 }`
   (page with `cursor`), keep those after the incident start.
3. Tell the Operator the count and the events; after a yes:
   `webhook_replay { "webhook_id", "delivery_id" }` for each, oldest first.
4. `webhook_deliveries { "webhook_id", "limit": 20 }` to confirm they
   succeeded.
5. If the subscription was disabled: `webhook_update { "webhook_id",
"enabled": true }`.

## Secret rotation

`webhook_rotate_secret { "webhook_id" }` returns the new secret once. The
old one stops validating immediately, so:

1. Prepare the receiver to accept either of two secrets (try both).
2. Rotate, store the new secret, deploy.
3. Remove the old secret after deliveries verify.

## Local development

Receivers on `localhost` are refused. Use a tunnel (Cloudflare Tunnel,
ngrok) to get a public https URL, point a separate test subscription at it,
and delete it afterwards (`webhook_delete`).
