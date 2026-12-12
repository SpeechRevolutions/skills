# Webhook receivers

Each receiver verifies `X-SR-Signature` over the raw body with a constant-time comparison, drops
repeated deliveries, and answers quickly. `seen_delivery` / `seenDelivery` stands for the project's
own store (a database table with a unique column, Redis `SET NX`, ...); replace it.

The secret comes from `SPEECHREVOLUTIONS_WEBHOOK_SECRET`.

## Python: FastAPI

```python
import hashlib
import hmac
import json
import os

from fastapi import BackgroundTasks, FastAPI, HTTPException, Request
from speechrevolutions import SpeechRevolutions

app = FastAPI()
client = SpeechRevolutions()
SECRET = os.environ["SPEECHREVOLUTIONS_WEBHOOK_SECRET"].encode()


def signature_ok(raw: bytes, header: str) -> bool:
    expected = "sha256=" + hmac.new(SECRET, raw, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header or "")


def finish(event: dict) -> None:
    if event["status"] == "completed":
        transcript = client.get_transcript(event["job_id"])
        ...  # save transcript.text / transcript.utterances against the job id
    else:
        ...  # record event["step"] and event["reason"]


@app.post("/webhooks/stt")
async def stt_webhook(request: Request, tasks: BackgroundTasks):
    raw = await request.body()
    if not signature_ok(raw, request.headers.get("X-SR-Signature", "")):
        raise HTTPException(status_code=401, detail="bad signature")
    if seen_delivery(request.headers.get("X-SR-Delivery", "")):
        return {"ok": True}
    tasks.add_task(finish, json.loads(raw))
    return {"ok": True}
```

## Python: Flask

```python
import hashlib
import hmac
import os

from flask import Flask, abort, request

app = Flask(__name__)
SECRET = os.environ["SPEECHREVOLUTIONS_WEBHOOK_SECRET"].encode()


@app.post("/webhooks/stt")
def stt_webhook():
    raw = request.get_data()  # the exact bytes received
    expected = "sha256=" + hmac.new(SECRET, raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, request.headers.get("X-SR-Signature", "")):
        abort(401)
    if not seen_delivery(request.headers.get("X-SR-Delivery", "")):
        enqueue_finish(request.get_json())  # hand off to the project's job queue
    return {"ok": True}
```

## Next.js: App Router Route Handler

`app/webhooks/stt/route.ts`. Read the body with `request.text()` before parsing it.

```typescript
import { createHmac, timingSafeEqual } from "node:crypto";

export const runtime = "nodejs";

const SECRET = process.env.SPEECHREVOLUTIONS_WEBHOOK_SECRET!;

function signatureOk(raw: string, header: string | null): boolean {
  const expected = Buffer.from("sha256=" + createHmac("sha256", SECRET).update(raw).digest("hex"));
  const given = Buffer.from(header ?? "");
  return given.length === expected.length && timingSafeEqual(given, expected);
}

export async function POST(request: Request) {
  const raw = await request.text();
  if (!signatureOk(raw, request.headers.get("x-sr-signature"))) {
    return new Response("bad signature", { status: 401 });
  }
  if (!(await seenDelivery(request.headers.get("x-sr-delivery") ?? ""))) {
    const event = JSON.parse(raw) as { job_id: string; status: "completed" | "failed"; step?: string; reason?: string };
    await enqueueFinish(event); // fetch the transcript with client.getTranscript(event.job_id) in the job
  }
  return Response.json({ ok: true });
}
```

## Node: Express

Mount `express.raw` on this route only, so the body stays as bytes.

```typescript
import express from "express";
import { createHmac, timingSafeEqual } from "node:crypto";

const app = express();
const SECRET = process.env.SPEECHREVOLUTIONS_WEBHOOK_SECRET!;

app.post("/webhooks/stt", express.raw({ type: "application/json" }), async (req, res) => {
  const raw: Buffer = req.body;
  const expected = Buffer.from("sha256=" + createHmac("sha256", SECRET).update(raw).digest("hex"));
  const given = Buffer.from(req.get("X-SR-Signature") ?? "");
  if (given.length !== expected.length || !timingSafeEqual(given, expected)) {
    return res.status(401).send("bad signature");
  }
  if (!(await seenDelivery(req.get("X-SR-Delivery") ?? ""))) {
    await enqueueFinish(JSON.parse(raw.toString("utf8")));
  }
  res.json({ ok: true });
});
```

## Go: net/http

```go
package webhooks

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"net/http"
	"os"
)

type Event struct {
	JobID       string `json:"job_id"`
	Status      string `json:"status"`
	DownloadURL string `json:"download_url,omitempty"`
	Step        string `json:"step,omitempty"`
	Reason      string `json:"reason,omitempty"`
}

var secret = []byte(os.Getenv("SPEECHREVOLUTIONS_WEBHOOK_SECRET"))

func STT(w http.ResponseWriter, r *http.Request) {
	raw, err := io.ReadAll(io.LimitReader(r.Body, 1<<20))
	if err != nil {
		http.Error(w, "bad body", http.StatusBadRequest)
		return
	}
	mac := hmac.New(sha256.New, secret)
	mac.Write(raw)
	expected := "sha256=" + hex.EncodeToString(mac.Sum(nil))
	if !hmac.Equal([]byte(expected), []byte(r.Header.Get("X-SR-Signature"))) {
		http.Error(w, "bad signature", http.StatusUnauthorized)
		return
	}
	if !seenDelivery(r.Header.Get("X-SR-Delivery")) {
		var ev Event
		if err := json.Unmarshal(raw, &ev); err != nil {
			http.Error(w, "bad json", http.StatusBadRequest)
			return
		}
		go finish(ev) // or hand off to the project's queue
	}
	w.Header().Set("Content-Type", "application/json")
	w.Write([]byte(`{"ok":true}`))
}
```

## C#: ASP.NET Core minimal API

```csharp
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

var secret = Encoding.UTF8.GetBytes(Environment.GetEnvironmentVariable("SPEECHREVOLUTIONS_WEBHOOK_SECRET")!);

app.MapPost("/webhooks/stt", async (HttpRequest request) =>
{
    using var buffer = new MemoryStream();
    await request.Body.CopyToAsync(buffer);
    var raw = buffer.ToArray();

    var expected = Encoding.ASCII.GetBytes("sha256=" + Convert.ToHexString(HMACSHA256.HashData(secret, raw)).ToLowerInvariant());
    var given = Encoding.ASCII.GetBytes(request.Headers["X-SR-Signature"].ToString());
    if (!CryptographicOperations.FixedTimeEquals(expected, given))
        return Results.Unauthorized();

    if (!await SeenDeliveryAsync(request.Headers["X-SR-Delivery"].ToString()))
    {
        using var doc = JsonDocument.Parse(raw);
        await EnqueueFinishAsync(doc.RootElement.Clone());
    }
    return Results.Ok(new { ok = true });
});
```

## Test a receiver locally

Sign a sample body with the secret and post it. A correct receiver accepts this and rejects it if
you change one character of the body or the signature.

```bash
BODY='{"job_id":"test","status":"completed","download_url":"https://example.com/t.json"}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$SPEECHREVOLUTIONS_WEBHOOK_SECRET" -hex | sed 's/^.* //')

curl -i -X POST http://localhost:8000/webhooks/stt \
  -H "Content-Type: application/json" \
  -H "X-SR-Signature: sha256=$SIG" \
  -H "X-SR-Delivery: test-1" \
  --data "$BODY"
```
