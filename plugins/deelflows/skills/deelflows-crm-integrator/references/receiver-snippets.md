# Receiver and client snippets

Every receiver must:

1. Read the **raw** body bytes before any JSON parsing.
2. Check `X-DeelFlows-Timestamp` is within 300 seconds of now.
3. Compute `hex(HMAC-SHA256(secret, timestamp + "." + rawBody))` and compare
   it with the `v1=` value of `X-DeelFlows-Signature` in constant time.
4. Answer 2xx within 5 seconds, then process asynchronously.
5. Skip a `X-DeelFlows-Delivery` already processed, and make the handler
   itself idempotent by business key (a replay has a new delivery id).
6. Treat `test: true` bodies (from `webhook_test`) as a no-op that returns 200.

The secret comes from `webhook_create` or `webhook_rotate_secret`; store it in
your application's secret configuration.

## Node.js / TypeScript (Express)

```ts
import express from "express";
import crypto from "node:crypto";

const app = express();
const SECRET = "<your-webhook-secret>"; // load from your server secret store
const TOLERANCE_SECONDS = 300;

function verify(
  rawBody: Buffer,
  timestamp: string | undefined,
  signature: string | undefined
): boolean {
  if (!timestamp || !signature?.startsWith("v1=")) return false;
  const age = Math.abs(Date.now() / 1000 - Number(timestamp));
  if (!Number.isFinite(age) || age > TOLERANCE_SECONDS) return false;
  const expected = crypto
    .createHmac("sha256", SECRET)
    .update(`${timestamp}.`)
    .update(rawBody)
    .digest("hex");
  // Compare as text: a non-hex signature must fail, not throw.
  const given = Buffer.from(signature.slice(3), "utf8");
  const wanted = Buffer.from(expected, "utf8");
  return (
    given.length === wanted.length && crypto.timingSafeEqual(given, wanted)
  );
}

app.post(
  "/hooks/deelflows",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const ok = verify(
      req.body,
      req.header("X-DeelFlows-Timestamp"),
      req.header("X-DeelFlows-Signature")
    );
    if (!ok) return res.status(401).send("bad signature");

    const deliveryId = req.header("X-DeelFlows-Delivery")!;
    const envelope = JSON.parse(req.body.toString("utf8"));
    res.status(200).send("ok"); // acknowledge first

    if (envelope.test === true || envelope.data?.test === true) return;
    if (await alreadyProcessed(deliveryId)) return; // your store: Redis SETNX, DB unique key
    await queue.add(envelope.event, envelope); // process later, idempotently
  }
);
```

Next.js route handler: `const raw = Buffer.from(await req.arrayBuffer())`.
Never `await req.json()` before verifying.

## Python (FastAPI)

```python
import hashlib, hmac, time, json
from fastapi import FastAPI, Request, Response, BackgroundTasks

app = FastAPI()
SECRET = b"<your-webhook-secret>"  # load from your server secret store

def verify(raw: bytes, ts: str | None, sig: str | None) -> bool:
    if not ts or not sig or not sig.startswith("v1="):
        return False
    try:
        if abs(time.time() - int(ts)) > 300:
            return False
    except ValueError:
        return False
    expected = hmac.new(SECRET, ts.encode() + b"." + raw, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, sig[3:])

@app.post("/hooks/deelflows")
async def receive(request: Request, tasks: BackgroundTasks):
    raw = await request.body()
    if not verify(raw, request.headers.get("x-deelflows-timestamp"), request.headers.get("x-deelflows-signature")):
        return Response("bad signature", status_code=401)
    envelope = json.loads(raw)
    delivery_id = request.headers["x-deelflows-delivery"]
    tasks.add_task(handle, delivery_id, envelope)  # idempotent handler
    return Response("ok")
```

Flask: `raw = request.get_data()` (not `request.json`).

## PHP

```php
<?php
$secret = '<your-webhook-secret>'; // load from your server secret store
$raw = file_get_contents('php://input');
$ts = $_SERVER['HTTP_X_DEELFLOWS_TIMESTAMP'] ?? '';
$sig = $_SERVER['HTTP_X_DEELFLOWS_SIGNATURE'] ?? '';

if (!ctype_digit($ts) || abs(time() - (int)$ts) > 300 || strncmp($sig, 'v1=', 3) !== 0) {
    http_response_code(401); exit('bad signature');
}
$expected = hash_hmac('sha256', $ts . '.' . $raw, $secret);
if (!hash_equals($expected, substr($sig, 3))) {
    http_response_code(401); exit('bad signature');
}
$envelope = json_decode($raw, true);
$deliveryId = $_SERVER['HTTP_X_DEELFLOWS_DELIVERY'] ?? '';
// Store $deliveryId with a unique index; enqueue $envelope for a worker.
http_response_code(200);
echo 'ok';
```

Laravel: `$request->getContent()` for the raw body; exclude the route from
CSRF.

## Reproduce a signature by hand (debugging)

```bash
# replace the timestamp and body with the exact values you received
printf '%s.%s' "1765188902" '{"id":"…","event":"contact.created",…}' | openssl dgst -sha256 -hmac "YOUR_WEBHOOK_SECRET" -hex
# compare with the part after v1= in X-DeelFlows-Signature
```

## Inbound client (Node, no SDK)

```ts
// Replace YOUR_API_KEY with the key from Settings › API keys, loaded from
// your app's own secret configuration. Never commit a real key.
const BASE = "https://app.deelflows.com/api/v1";

async function df(path: string, body: unknown, attempt = 1): Promise<any> {
  const res = await fetch(BASE + path, {
    method: "POST",
    headers: {
      Authorization: "Bearer YOUR_API_KEY",
      "Content-Type": "application/json",
    },
    body: JSON.stringify(body),
  });
  if ((res.status === 429 || res.status >= 500) && attempt < 5) {
    const wait =
      Number(res.headers.get("retry-after")) * 1000 || 2 ** attempt * 1000;
    await new Promise((r) => setTimeout(r, wait));
    return df(path, body, attempt + 1);
  }
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

// Contact upsert is safe to retry (by phone).
await df("/contacts", {
  phone: "+35799123456",
  properties: { firstName: "Lena", crmId: "hs-48213" },
});

// Events are not de-duplicated: mark the outbox row sent only after success,
// and don't retry a request that may have succeeded (timeouts) without checking.
await df("/events", {
  phone: "+35799123456",
  event: "WebinarAttended",
  properties: { webinar: "limassol-launch-dec" },
});
```

## Python inbound client

```python
import time, requests

# Replace YOUR_API_KEY with the key from Settings › API keys, loaded from
# your app's own secret configuration. Never commit a real key.
BASE = "https://app.deelflows.com/api/v1"
HEADERS = {"Authorization": "Bearer YOUR_API_KEY"}

def df(path, body, attempt=1):
    r = requests.post(BASE + path, json=body, headers=HEADERS, timeout=15)
    if r.status_code in (429, 500, 502, 503, 504) and attempt < 5:
        time.sleep(float(r.headers.get("retry-after", 2 ** attempt)))
        return df(path, body, attempt + 1)
    r.raise_for_status()
    return r.json()

df("/contacts/bulk", {
    "contacts": [{"phone": "+971501234567", "properties": {"firstName": "Omar", "subscribed": True}}],
    "consentSource": "Website enquiry form, WhatsApp checkbox",
})
```
