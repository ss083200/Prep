# 04 · Project: AI Backend Service

> **Goal**: Package LLM features as a **production-grade backend service** with **FastAPI** — proper request/response design, **streaming (SSE)**, **authentication**, **rate limiting**, error handling, async concurrency, and the structural patterns that keep an LLM API maintainable and reliable under real traffic. This is where your backend-engineering background meets GenAI.
> **Prerequisites**: [Streaming & Real-Time](../05_LLM_APIs_And_Integration/04_Streaming_And_Realtime.md), [Cost, Rate Limits & Caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md), [Scaling & Reliability](../11_LLMOps_And_Production/06_Scaling_And_Reliability.md).
> **Time**: ~90 min (build-along)

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

So far we've called the LLM from scripts. In the real world, your LLM feature is a **service**: a web API that a frontend or other systems call. That means all the normal backend concerns apply — who's allowed to call it (auth), how fast they can call it (rate limits), how to send long answers smoothly (streaming), how to handle failures, and how to structure the code so it doesn't become spaghetti. The good news: it's mostly ordinary backend engineering, with a few LLM-specific twists (streaming, token costs, slow calls).

> 🧒 **Everyday analogy — a professional kitchen with a service window.**
> A home cook (your script) just makes food for themselves. A restaurant has a **service window**: orders come in tickets (requests), there's a check that you're a real customer (auth), a limit so one table can't order 500 dishes (rate limit), dishes come out course by course as they're ready (streaming), and the kitchen is organized into stations (clean code structure) so it runs smoothly during a rush.

> 💡 **Punchline:** We'll build a FastAPI service with a **streaming chat endpoint (SSE)**, **API-key auth**, **per-user rate limiting**, **structured error handling**, and a clean **service-layer** separation — the template you'll reuse for every LLM backend.

---

## 1. Why This Matters

- 🏗️ **This is the job.** As a backend engineer, you'll most often *expose* LLM capabilities as APIs other systems consume — not run notebooks.
- 🌊 **LLM-specific concerns.** Multi-second latency, streaming, token costs, and rate limits change how you design endpoints versus a normal CRUD API.
- 🔐 **Production requires the basics.** Auth, rate limiting, error handling, and observability aren't optional once real users hit it.
- 🧩 **A reusable template.** Get the structure right once and every future LLM feature drops into the same shape.

> 🔑 **An LLM backend is a normal backend with three twists: streaming responses, slow/expensive calls, and untrusted model I/O.** Design for those and reuse everything else you know.

---

## 2. The Core Concept — Layered Service Architecture

```mermaid
graph TD
    C[Client] --> MW[Middleware:<br/>auth + rate limit + logging]
    MW --> RT[Route layer:<br/>validate request, shape response]
    RT --> SV[Service layer:<br/>prompt building, LLM calls, RAG/agent logic]
    SV --> LLM[LLM provider / vector DB]
    SV --> RT
    RT -->|stream SSE| C
```

Keep **routes thin** (HTTP concerns: parse, validate, auth, stream) and put **LLM logic in a service layer** (prompt construction, retrieval, provider calls). This separation lets you test the AI logic without HTTP and swap providers without touching routes.

> 💡 The same architecture wraps a [RAG chatbot](01_Project_RAG_Chatbot.md), an [agent](02_Project_AI_Agent.md), or an [automation](03_Project_Automation_Recipes.md) — only the service layer changes.

---

## 3. How It Works — Project Structure & Key Decisions

```
ai_service/
├── main.py          # FastAPI app, middleware wiring
├── routes.py        # endpoints (thin)
├── service.py       # LLM logic (prompt, call, stream)
├── auth.py          # API-key / token verification
├── limits.py        # rate limiting
├── schemas.py       # Pydantic request/response models
└── .env
```

**Key design decisions:**
1. **Streaming vs JSON.** Chat UIs need **SSE streaming** (token-by-token); batch/internal calls can return JSON. Offer both ([Streaming](../05_LLM_APIs_And_Integration/04_Streaming_And_Realtime.md)).
2. **Async everywhere.** LLM calls are I/O-bound and slow; use `async def` + the async client so one worker handles many concurrent requests.
3. **Auth.** API keys for service-to-service; JWT/OAuth for user-facing. Verify in middleware/dependency.
4. **Rate limiting.** Per-user/key, to protect cost and capacity ([denial-of-wallet](../11_LLMOps_And_Production/05_Security_OWASP_LLM.md)).
5. **Validation & errors.** Pydantic for input; map provider errors to clean HTTP statuses; never leak stack traces or keys.
6. **Reliability.** Timeouts, retries, fallbacks belong in the service layer ([Scaling & Reliability](../11_LLMOps_And_Production/06_Scaling_And_Reliability.md)).

> ⚠️ **Don't hold a synchronous request open for a 60-second job.** Stream it, or make it async with a job ID for long tasks.

---

## 4. The Mechanism — Streaming with Server-Sent Events (SSE)

A normal API computes the whole response, then sends it. An LLM answer takes seconds — users shouldn't stare at a spinner. **SSE** sends a stream of `data:` events as tokens arrive, so text appears progressively.

```
client opens GET/POST → server starts LLM stream →
  data: Hello
  data:  there
  data:  👋
  data: [DONE]
```

> 📐 **Why SSE over WebSockets here?** Chat is **one-directional streaming** (server→client) over plain HTTP, which SSE does with minimal complexity — it works through proxies and needs no special protocol. WebSockets are for **bidirectional** real-time (e.g., voice). FastAPI streams SSE via `StreamingResponse` wrapping an async generator that yields each token. The client reads the event stream and appends tokens to the UI.

---

## 5. Code Example — The FastAPI Service

**`schemas.py`**
```python
from pydantic import BaseModel, Field

class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=4000)   # input cap
    history: list[dict] = []
```

**`auth.py` + `limits.py`** (simplified)
```python
import time
from fastapi import Header, HTTPException
from collections import defaultdict

VALID_KEYS = {"demo-key-123": "user_1"}                   # use a DB/secret store in prod

async def get_user(x_api_key: str = Header(...)):
    user = VALID_KEYS.get(x_api_key)
    if not user:
        raise HTTPException(401, "Invalid API key")
    return user

_buckets = defaultdict(list)
def rate_limit(user, limit=20, window=60):                # 20 req/min/user
    now = time.time()
    _buckets[user] = [t for t in _buckets[user] if now - t < window]
    if len(_buckets[user]) >= limit:
        raise HTTPException(429, "Rate limit exceeded")
    _buckets[user].append(now)
```

**`service.py`** — LLM logic (async, streaming, with error handling)
```python
from openai import AsyncOpenAI, APIError
oai = AsyncOpenAI(timeout=30)

async def stream_chat(message: str, history: list[dict]):
    messages = history + [{"role": "user", "content": message}]
    try:
        stream = await oai.chat.completions.create(
            model="gpt-4o-mini", messages=messages,
            max_tokens=800, stream=True)                  # output cap
        async for part in stream:
            tok = part.choices[0].delta.content or ""
            if tok:
                yield f"data: {tok}\n\n"                  # SSE frame
        yield "data: [DONE]\n\n"
    except APIError as e:
        yield f"data: [ERROR] service unavailable\n\n"    # no stack trace leaked
```

**`main.py` / `routes.py`** — wiring it together
```python
from fastapi import FastAPI, Depends
from fastapi.responses import StreamingResponse
from schemas import ChatRequest
from auth import get_user
from limits import rate_limit
from service import stream_chat

app = FastAPI(title="AI Service")

@app.post("/v1/chat")
async def chat(req: ChatRequest, user: str = Depends(get_user)):
    rate_limit(user)                                      # 429 if over limit
    return StreamingResponse(
        stream_chat(req.message, req.history),
        media_type="text/event-stream")                   # SSE
# run:  uvicorn main:app --reload
# call: curl -N -H "x-api-key: demo-key-123" -H "Content-Type: application/json" \
#         -d '{"message":"hi"}' http://localhost:8000/v1/chat
```

> 💡 That's a production-shaped LLM API: validated input, API-key auth, per-user rate limiting, async streaming, output caps, and leak-free errors. Add [caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md), [tracing](../11_LLMOps_And_Production/02_Observability_And_Tracing.md), and [fallbacks](../11_LLMOps_And_Production/06_Scaling_And_Reliability.md) in the service layer.

---

## 6. Common Pitfalls

- ⚠️ **Sync endpoints for LLM calls.** Blocking workers on multi-second calls kills throughput. Use `async def` + the async client.
- ⚠️ **No timeout.** A hung provider call ties up workers indefinitely. Always set one ([Scaling & Reliability](../11_LLMOps_And_Production/06_Scaling_And_Reliability.md)).
- ⚠️ **Leaking errors/keys.** Returning raw provider exceptions can expose internals or keys. Map to clean HTTP errors.
- ⚠️ **No auth or rate limiting.** An open LLM endpoint is a blank check for abuse and runaway cost. Gate every endpoint.
- ⚠️ **Fat routes.** Cramming prompt-building and provider calls into the route makes it untestable. Push logic to the service layer.
- ⚠️ **Ignoring input/output caps.** Unbounded inputs/outputs invite cost blowups. Cap both ([cost control](../11_LLMOps_And_Production/04_Cost_Optimization.md)).
- ⚠️ **Streaming without a stop/cancel path.** If the client disconnects, stop the generation to avoid paying for unread tokens.
- ⚠️ **Storing secrets in code.** Use env vars / a secret manager, never hardcoded keys.

---

## 7. When to Use / When NOT to Use

| Pattern | Use when… | Skip when… |
|---------|-----------|------------|
| SSE streaming | user-facing chat / long answers | short internal calls → plain JSON is simpler |
| Async client | any real concurrency | a one-off script |
| API-key auth | service-to-service | end-user app → use JWT/OAuth |
| Per-user rate limit | public/multi-user API | trusted single internal caller |
| Async job + ID | very long jobs (minutes) | sub-10s responses → stream synchronously |

> 🔑 **Treat the LLM as a slow, costly, untrusted dependency behind a normal service.** Apply your standard backend rigor — auth, validation, limits, async, observability — plus streaming and cost caps.

---

## 8. Exercises 🧪

1. **Build & call it.** Run the service and stream a response with `curl -N`. Confirm tokens arrive progressively.
2. **Break auth.** Call with a bad/missing key; verify a clean 401. Exceed the rate limit; verify 429.
3. **Add a JSON endpoint.** Add `/v1/complete` that returns a full JSON response (non-streaming) for internal callers.
4. **Add reliability.** Put a timeout + retry-with-backoff + a fallback model in the service layer; simulate a provider failure.
5. **Add caching.** Cache identical requests ([caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md)); measure latency/cost savings.
6. **Containerize & deploy.** Write a Dockerfile and deploy ([Deployment Patterns](../11_LLMOps_And_Production/03_Deployment_Patterns.md)). Add request tracing.

---

## 9. Resources 🔗

- 🔗 [FastAPI docs](https://fastapi.tiangolo.com/) (free) — async, dependencies, streaming responses.
- 🔗 [FastAPI — StreamingResponse / SSE](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse) (free) — how the streaming endpoint works.
- 🔗 [OpenAI — Streaming](https://platform.openai.com/docs/api-reference/streaming) (free) — server-side streaming details.
- 🔗 [slowapi](https://github.com/laurentS/slowapi) (free) — drop-in rate limiting for FastAPI.

---

➡️ **Next:** [05 · Project: Multi-Tenant RAG SaaS](05_Project_Multi_Tenant_RAG.md) — combine everything into a real SaaS pattern: a RAG system serving many customers with strict data isolation.
