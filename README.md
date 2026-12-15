# Speech Revolutions agent skills

[Agent Skills](https://agentskills.io) for the [Speech Revolutions](https://www.speechrevolutions.com)
speech-to-text API. They work in Claude Code, Cursor, Codex, GitHub Copilot and any other agent
that reads `SKILL.md`.

| Skill | Use it to |
|---|---|
| [`speech-revolutions-integrate`](skills/speech-revolutions-integrate/SKILL.md) | Add transcription to an existing codebase: SDK, API key, jobs, signed webhooks, a test run in test mode. |
| [`speech-revolutions-transcription`](skills/speech-revolutions-transcription/SKILL.md) | Transcribe a file now: transcripts, speaker labels, word timestamps, SRT/VTT subtitles. |

## Install

```bash
npx skills add SpeechRevolutions/skills
```

Or install one skill:

```bash
npx skills add SpeechRevolutions/skills --skill speech-revolutions-integrate
```

In Claude Code, as a plugin:

```
/plugin install speech-revolutions-skills --marketplace SpeechRevolutions/skills
```

Then ask your agent, for example: *"Add Speech Revolutions transcription to this app: users upload
a recording and get a transcript with speaker labels."*

## What you need

An API key from the [console](https://console.speechrevolutions.com). New accounts get $10 of free
credit, no card required. Without a key, the skills build and test against the
[test API](https://docs.speechrevolutions.com/test-api/), which returns example transcripts.

## Also for agents

- Hosted MCP server (OAuth sign-in): `https://mcp.speechrevolutions.com/mcp`
- Local MCP server: `npx -y speechrevolutions mcp`
- Docs as Markdown: https://docs.speechrevolutions.com/llms.txt

## License

MIT
