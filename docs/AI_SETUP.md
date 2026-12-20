# AI & Integrations Setup

Core manual video editing, effects, transitions, local AI tools, and exports work **100% offline with zero API keys**. To unlock cloud AI Co-Editor chat, auto-captions, and AI voiceovers/SFX, add your own keys under **Settings → AI Providers**.

All API keys are stored **locally on your PC** in `%APPDATA%\RapidCUT\settings.json`.

---

## Recommended Setup for Sinhala & English Captions

| Provider | Best For | Notes |
| --- | --- | --- |
| **Google Gemini** (`gemini-3.5-flash-lite`) | **Sinhala (`si`), Sinhala+English (`si-en`), Tamil (`ta`), Auto** | Prioritized automatically for Sinhala/mixed audio using native audio transcription |
| **Groq** (`llama-3.3-70b-versatile` + Whisper) | **Ultra-fast English captions & AI chat** | Uses `whisper-large-v3-turbo` for English and `whisper-large-v3` + LLM cleanup fallback for Sinhala |
| **OpenAI** (`gpt-4o-mini` + `whisper-1`) | Chat, TTS voiceovers, fallback captions | Optional |
| **Anthropic Claude** | AI Co-Editor timeline chat | Optional |
| **ElevenLabs** | Multilingual voiceovers & AI SFX | Optional |
| **Local Ollama** | 100% offline AI Co-Editor chat | Default URL: `http://127.0.0.1:11434` |

---

## MCP Server (External AI Control)

RapidCUT includes a built-in local **Model Context Protocol (MCP)** server (default port `19420`).

1. Open **Settings → MCP Connector**.
2. Copy the generated JSON configuration snippet (includes your local port and private token).
3. Paste it into your MCP-compatible AI client to control your timeline remotely.

## Telegram Remote Control

1. Create a bot via `@BotFather` in Telegram.
2. Open **Settings → Phone / Telegram**.
3. Enable Telegram control, enter your Bot Token and your Allowed Chat ID, then save.
