# n8n AI Agent Workflows

Production-style AI agent runtimes built in **n8n**, focused on what makes LLM automations reliable: input validation, idempotency, caching, model fallback, error classification and structured, grounded output.

## 1. Production AI Agent Runtime

`Production AI Agent Runtime- Streaming, Idempotency, Caching & Grounding Telemetry.json`

```
Webhook (POST)
  → Validate & Tag Request      request_id (from x-request-id or generated), normalised query key
  → Idempotency & Cache Gate    replay same request_id; 20 s TTL cache for repeated queries
  → Cache Hit Router
  → AI Agent (Primary)          Gemini 2.5 Flash + Live Market Data tool (CoinGecko API)
        │ on error
        ▼
    Classify Error & Circuit Breaker   429 rate limit / timeout / tool-schema error; failure counter
        → Fallback AI Agent            Claude (Anthropic) + same tool
  → Grounding & Telemetry Verifier     strips code fences, validates JSON contract,
                                       counts cited metrics, adds latency + fallback telemetry,
                                       stores result for idempotent replay
```

**Shows:** LLM tool calling, multi-model fallback, error handling, idempotency, caching, structured outputs and response telemetry.

## 2. Live Streaming AI Agent + MCP

`Live Streaming AI Agent + MCP Runtime Demo.json`

```
Streaming Webhook (POST, streaming response)
  → Validate & Tag Request
  → AI Agent (Streaming)   GPT-4o-mini + Live Market Data tool + MCP Client tool
        │ on error
        ▼
    Fallback AI Agent      Claude 3.5 Haiku, streaming
```

**Shows:** streamed agent responses, an MCP client tool attached to an agent, and automatic fallback to a second model provider.

## Run it

1. In n8n: **Workflows → Import from file** and pick a JSON file.
2. Add your own credentials (OpenAI, Google Gemini, Anthropic). No keys are stored in this repo.
3. For workflow 2, set the MCP Client `sseEndpoint` to your MCP server.
4. Send a request:

```bash
curl -X POST https://<your-n8n>/webhook/live-agent-stream \
  -H "Content-Type: application/json" \
  -H "x-request-id: demo-001" \
  -d '{"query": "What are the current prices of bitcoin and solana?"}'
```

## Tech

n8n · AI Agent nodes · OpenAI · Google Gemini · Anthropic Claude · MCP · HTTP Request tool · JavaScript (Code nodes) · Webhooks

---
Built by [Muhammad Awais](https://github.com/MAwaisme) · AI Engineer
