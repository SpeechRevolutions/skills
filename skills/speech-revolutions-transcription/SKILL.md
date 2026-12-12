---
name: speech-revolutions-transcription
description: Transcribe recorded audio or video with the Speech Revolutions API, with word-level timestamps, optional speaker labels (diarization) and SRT/VTT/DOCX/PDF output. Use when a task needs a transcript of a file, who said what, subtitles, or meeting/interview/call notes.
---

# Speech Revolutions transcription

Speech-to-text for recorded files. Needs an API key in `SPEECHREVOLUTIONS_API_KEY`: a person
creates one at https://console.speechrevolutions.com (new accounts get $10 of free credit).
To build an app on the API rather than transcribe a file, use the `speech-revolutions-integrate` skill.

## Fastest path: the MCP server

Hosted, nothing to install (the client signs in with OAuth): `https://mcp.speechrevolutions.com/mcp`.
Tools: `transcribe_audio_url`, `submit_transcription_job`, `create_upload_link` and `complete_upload`
(for a file on the user's computer), `check_job`, `get_transcript`, `list_jobs`.

Local over stdio, reading the key from the environment:

```bash
npx -y speechrevolutions mcp
```

Tools: `transcribe_audio` (a local path or a URL), `submit_transcription_job`, `check_job`,
`get_transcript`, `list_jobs`.

## Python

```bash
pip install speechrevolutions
```

```python
from speechrevolutions import SpeechRevolutions

client = SpeechRevolutions()  # reads SPEECHREVOLUTIONS_API_KEY

result = client.transcribe("meeting.mp3", speaker_labels=True)  # a local path or an https URL
for u in result.utterances:                                     # one entry per speaker turn
    print(f"[{u.start:.1f}s] {u.speaker}: {u.text}")

srt = client.transcribe("video.mp4", output_type="srt")         # json, txt, srt, vtt, docx, pdf
srt.save("video")                                               # writes video.srt
```

## Terminal

```bash
curl -N -X POST \
  "https://api.speechrevolutions.com/api/v1/transcribe?output_type=txt&speaker_labels=true" \
  -H "X-API-Key: $SPEECHREVOLUTIONS_API_KEY" \
  --data-binary @meeting.mp3
```

The connection stays open and streams progress events, then the transcript. This endpoint takes
files up to 200 MB; use the SDK for anything larger (up to 10 GB).

## Options worth knowing

- `speaker_labels=True` labels speakers SPEAKER_1, SPEAKER_2, ... (+$0.02 per audio hour). To get
  names or roles instead, also pass `extra={"known_speakers": "Agent,Customer"}` (+$0.02 per audio hour).
- `language` pins an ISO 639-1 code; leave it out to detect the language, including switches mid-file.
  Pinning the wrong language makes the model translate into it.
- `custom_vocabulary=["Zephyr", "Kubernetes"]` helps with names and jargon (+$0.02 per audio hour).
- `word_timestamps=True` adds per-word start and end times to JSON output.

## Notes

- Batch only: recorded files. Live audio is a separate WebSocket API (https://docs.speechrevolutions.com/streaming.md).
- Price: $0.09 per audio hour, billed by the second. Add-ons are charged only when requested.
- Without a key, `SPEECHREVOLUTIONS_BASE_URL=https://test-api.speechrevolutions.com` with
  `SPEECHREVOLUTIONS_API_KEY=stt_test_example` runs the same code against example transcripts.
- Reference: https://docs.speechrevolutions.com/llms.txt (append `.md` to any docs URL for Markdown).
