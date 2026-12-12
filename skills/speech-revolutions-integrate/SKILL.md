---
name: speech-revolutions-integrate
description: Add Speech Revolutions speech-to-text to an existing codebase - install the SDK, wire the API key, submit jobs, receive signed webhooks and test against the free test API. Use when the user wants their app, backend or script to transcribe audio or video (uploads, recordings, meetings, calls, podcasts, subtitles), or asks to integrate, set up or migrate to Speech Revolutions.
---

# Integrate Speech Revolutions into a codebase

You are adding batch speech-to-text to the user's project. Work through the steps in order, and
finish with a working end-to-end check, not just code that compiles.

Facts you will need:

- API base: `https://api.speechrevolutions.com`. Auth: the `X-API-Key` header.
- Every SDK reads `SPEECHREVOLUTIONS_API_KEY` and `SPEECHREVOLUTIONS_BASE_URL` from the environment.
- Price: $0.09 per audio hour, billed by the second. Add-ons only when requested: speaker labels,
  known speakers and custom vocabulary are +$0.02 per audio hour each.
- Docs index: https://docs.speechrevolutions.com/llms.txt. Append `.md` to any docs page for Markdown.

## 1. Read the project first

Find the language, the framework, the package manager, where server-side code lives, and how the
project loads configuration (`.env`, a settings module, a secret manager). Note whether audio
arrives as uploads from users, as files already in storage (S3, GCS, Supabase), or as URLs.

The API key is a server-side secret. Never call the API from browser or mobile client code: the
client sends audio to the user's own server (or storage), and the server calls Speech Revolutions.

## 2. Install the SDK

| Language | Install | Client |
|---|---|---|
| Python | `pip install speechrevolutions` | `from speechrevolutions import SpeechRevolutions` (async: `AsyncSpeechRevolutions`) |
| JavaScript / TypeScript (Node 18+) | `npm install speechrevolutions` | `import { SpeechRevolutions } from "speechrevolutions"` |
| Go | `go get github.com/speechrevolutions/speechrevolutions-go` | `stt.NewClient("")` |
| C# / .NET 8 | `dotnet add package SpeechRevolutions` | `new SpeechRevolutionsClient()` |

Use the project's own package manager (uv, poetry, pnpm, yarn, ...). For any other language, call
the REST API directly; its OpenAPI 3.1 description is https://docs.speechrevolutions.com/openapi.json.

## 3. Wire the key

- Read the key from `SPEECHREVOLUTIONS_API_KEY`. Never write a real key into code, tests, fixtures
  or a committed file. If the user pastes a key into the chat, put it only in a git-ignored `.env`.
- Add `SPEECHREVOLUTIONS_API_KEY=` (empty) to `.env.example` or the project's equivalent, and make
  sure `.env` is git-ignored.
- If the user has no key yet, build and test in test mode (step 6) and tell them to create one at
  https://console.speechrevolutions.com. New accounts get $10 of free credit, no card required.

## 4. Pick the integration pattern

**Scripts, CLIs, workers and short files: wait for the result.** `transcribe()` uploads the file
(in parts when large), waits, and returns the parsed transcript.

```python
from speechrevolutions import SpeechRevolutions

client = SpeechRevolutions()
result = client.transcribe("meeting.mp3", speaker_labels=True)
print(result.text)
for u in result.utterances:
    print(f"[{u.start:.1f}s] {u.speaker}: {u.text}")
```

```typescript
import { SpeechRevolutions } from "speechrevolutions";

const client = new SpeechRevolutions();
const result = await client.transcribe("meeting.mp3", { speakerLabels: true });
console.log(result.text);
```

**Web apps and request handlers: submit, then get a webhook.** A transcription takes seconds to
minutes, so don't hold an HTTP request open for it. Submit with a `callback_url`, store the
returned job id with its status, return right away, and finish the work when the webhook arrives.

```python
job_id = client.submit(audio_url_or_path, callback_url="https://app.example.com/webhooks/stt")
```

```typescript
const jobId = await client.submit(audioUrlOrPath, { callbackUrl: "https://app.example.com/webhooks/stt" });
```

Go has `client.Submit` / `client.SubmitURL` and C# has `SubmitAsync`, with the same options.

The callback URL must be public. Localhost and private addresses are refused with HTTP 403, so in
local development use a tunnel URL or poll instead: `get_job_status(job_id)` /
`getJobStatus(jobId)`, then `get_transcript(job_id)` / `getTranscript(jobId)` once it is completed.

**Audio already in storage: pass a URL.** Give the SDK a short-lived signed HTTPS URL (an S3
presigned GET, a Supabase signed URL) instead of downloading and re-uploading the file.

## 5. Receive the webhook

One POST arrives when the job completes or fails for good:

```json
{"job_id": "…", "status": "completed", "download_url": "https://…"}
{"job_id": "…", "status": "failed", "step": "…", "reason": "…"}
```

Headers: `X-SR-Signature: sha256=<hex>` (HMAC-SHA256 of the raw body, keyed with the
organization's webhook signing secret), `X-SR-Event` (the status) and `X-SR-Delivery` (unique per
delivery; retries reuse it).

The receiver must:

1. Read the raw request bytes and verify the signature over exactly those bytes, with a
   constant-time comparison. Reject a mismatch with 401. Never verify a re-serialized object.
2. Drop a repeated `X-SR-Delivery` (retries happen on 5xx, 429, timeouts and connection errors).
3. Answer 2xx within 10 seconds; do slow work after responding or in a background job.
4. On `completed`, fetch the transcript with `get_transcript(job_id)` (or `download_url`) and save
   it. On `failed`, record `step` and `reason`.

The secret goes in `SPEECHREVOLUTIONS_WEBHOOK_SECRET`. The user copies it from the console:
**API Keys → Webhook signing secret → Reveal**. Ready-made receivers for FastAPI, Flask, Next.js,
Express, Go and ASP.NET are in [references/webhook-receivers.md](references/webhook-receivers.md).

## 6. Test in test mode first

The test API has the same endpoints and response shapes, takes a public key and costs nothing.
Every job finishes 6 seconds after it is created with the same example transcript, in the format
you ask for. Point the code at it with environment variables only:

```bash
export SPEECHREVOLUTIONS_BASE_URL=https://test-api.speechrevolutions.com
export SPEECHREVOLUTIONS_API_KEY=stt_test_example
```

- Run the real code path end to end (upload or URL, wait or poll, parse, save).
- Send the header `X-Example-Outcome: failed` when creating a job to exercise failure handling.
- The test API accepts `callback_url` but sends no webhook. Test the receiver by signing a sample
  body yourself (the command is in the references file).
- Responses carry `X-Example-Transcript: true`. Don't ship code that depends on the example's text.

## 7. Verify with the real key

Unset `SPEECHREVOLUTIONS_BASE_URL`, use the real key, and transcribe one short file, such as
https://docs.speechrevolutions.com/samples/diamond-necklace.mp3 (47 seconds, two voices, under
a cent). Show the user the output, then summarise what you changed, which environment variables
the deployment needs, and how to send a webhook to a deployed URL.

## Errors

Every SDK exposes the same error types: `AuthenticationError` (bad or revoked key),
`RateLimitError` (wait and retry; the SDKs already retry with backoff), `JobFailedError` (has the
failed step and reason), `JobNotFoundError`, `UploadError`, `TimeoutError` and `APIError`. A job id
stays valid, so a worker that restarts can pick a job up again with `get_job_status`.

## Don't

- Don't put the API key or webhook secret in client-side code, logs or the repository.
- Don't hard-code `https://api.speechrevolutions.com`; let the SDK read `SPEECHREVOLUTIONS_BASE_URL`.
- Don't turn on add-ons the user didn't ask for. Each one costs extra.
- Don't poll faster than every 2 seconds. Prefer webhooks, or the SDK's built-in wait.
- Don't pin `language` unless the audio's language is known; a wrong value translates the speech.

More: SDK pages under https://docs.speechrevolutions.com/sdks/, framework guides under
https://docs.speechrevolutions.com/integrations/ (FastAPI, Django, Next.js, S3, Supabase).
