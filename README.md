# cc-router

An **Anthropic-to-OpenAI API format translation proxy** with a rich web management dashboard. Let tools like **Claude Code** use any OpenAI-compatible provider (OpenRouter, Kimchi, Groq, NVIDIA, Ollama, LM Studio, etc.) without modification.

## How It Works

```
Claude Code / Claude Desktop
        |
        v  (Anthropic API format)
   cc-router  ──►  Translates to OpenAI format
        |
        v  (OpenAI API format)
   Any OpenAI-compatible provider
```

## Quick Start

```bash
# Run with uv (recommended)
uv run proxy.py

# Or install dependencies manually
pip install fastapi httpx uvicorn
uvicorn proxy:app --host 0.0.0.0 --port 4000
```

Open **http://localhost:4000** to access the **ProxyLens** dashboard.

## Features

- **Multi-provider support** — OpenRouter, Kimchi, NVIDIA NIM, Groq, Ollama, LM Studio, OpenCode, or any custom endpoint
- **Full API translation** — Converts Anthropic message/tool formats to OpenAI and back, including streaming
- **ProxyLens dashboard** — Configure providers, test in playground, view logs & analytics
- **Per-request provider switching** — Switch providers on the fly without restarting the server
- **Request logging** — Track requests, token usage, latency, and errors
- **Health monitoring** — Periodic health checks with visual status indicators

## Claude Code Integration

Set these environment variables or use the provided `settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:4000",
    "ANTHROPIC_MODEL": "openai/gpt-4o"
  }
}
```

Then use Claude Code as usual — the proxy handles all format translation transparently.

## Configuration

Provider configuration is managed through the **ProxyLens web UI**. The proxy stores its fallback config in `proxy-config.json` (gitignored).

Configuration priority:
1. HTTP headers (`x-base-url`, `x-api-key`) — sent by the dashboard per request
2. Server-side `proxy-config.json` — fallback when headers are absent

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `POST /v1/messages` | POST | Main proxy endpoint (Anthropic format in, Anthropic format out) |
| `GET /` | GET | ProxyLens dashboard |
| `GET /health` | GET | Health check |
| `GET /api/config` | GET | Get server config |
| `POST /api/config` | POST | Update server config |
| `GET /api/logs` | GET | Get request logs |
| `DELETE /api/logs` | DELETE | Clear logs (`?period=day\|week\|month\|all`) |

## Tech Stack

- **Backend:** Python 3.10+, FastAPI, httpx, uvicorn
- **Frontend:** Vanilla HTML/CSS/JS (single file, no build step)
- **Storage:** JSON files (server) + localStorage (browser)

## License

MIT
