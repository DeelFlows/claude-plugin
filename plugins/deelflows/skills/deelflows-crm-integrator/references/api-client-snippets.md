# DeelFlows API client snippets

Retrying clients for the DeelFlows Public API. Base URL and auth are in
`api-cheatsheet.md`.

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
