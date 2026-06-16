# 04 · Streaming & Real-Time

> **Goal**: Deliver model output **as it's generated** — the word-by-word "typing" effect — instead of waiting for the whole response. Learn streaming with the SDKs, the transport options (SSE vs WebSockets), how to stream through your own backend to a browser, plus cancellation and error handling.
> **Prerequisites**: [OpenAI API Mastery](01_OpenAI_API_Mastery.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

When you use ChatGPT, words appear **one at a time**, like the AI is typing. That's **streaming**: instead of waiting for the model to finish the entire answer, the server sends each piece (**token**) the instant it's produced, and the UI shows it immediately.

> 🧒 **Everyday analogy — a translator at a live event.**
> *Without streaming:* the speaker talks for 2 minutes, then the translator repeats the whole thing. You wait in silence, then get it all at once.
> *With streaming:* the translator speaks **as the speaker does**, a few words behind. You start understanding immediately. Same total content, but it *feels* far faster and more alive.

Why it matters: a long answer might take 10+ seconds to fully generate. Staring at a spinner for 10 seconds feels broken; seeing words appear after 0.5 seconds feels instant. **Streaming doesn't make generation faster — it makes it *feel* fast** by showing progress.

> 💡 **Punchline:** Add `stream=True`, then loop over the chunks as they arrive and print/forward each one. For web apps, your backend relays those chunks to the browser using SSE (simple, one-way) or WebSockets (two-way).

---

## 1. Why This Matters

- ⏱️ **Perceived latency:** users see the first words in ~0.5s (**time-to-first-token**) instead of waiting for the full response. This is the single biggest UX win in LLM apps.
- 🧑‍💻 **Engagement:** progress feedback keeps users from thinking it hung or bouncing.
- ⏹️ **Cancellation:** users (or your code) can stop a bad/long generation early — saving tokens and money.
- 🔁 **Real-time pipelines:** stream partial output into downstream steps, voice synthesis, or live UIs.

> 🔑 **Any user-facing LLM feature should stream.** Non-streaming is fine for backend/batch jobs where no human waits, but for interactive UX it's table stakes.

---

## 2. The Core Concept — Token-by-Token Delivery

Normally you get one big response. With streaming, the API returns an **iterable stream of partial chunks**; each contains a small `delta` (usually a token or few). You accumulate them.

```mermaid
graph LR
    M[Model generates tokens] -->|chunk| S[Stream]
    S --> D1["delta: 'Stream'"]
    S --> D2["delta: 'ing'"]
    S --> D3["delta: ' is'"]
    S --> D4["delta: ' fast'"]
    D1 --> U[UI appends each instantly]
    D2 --> U[UI appends each instantly]
    D3 --> U[UI appends each instantly]
    D4 --> U[UI appends each instantly]
```

```python
from openai import OpenAI
client = OpenAI()

stream = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Write a haiku about streaming."}],
    stream=True,                                   # ← the only change
)

full = []
for chunk in stream:
    delta = chunk.choices[0].delta.content         # may be None on some chunks
    if delta:
        print(delta, end="", flush=True)           # show immediately
        full.append(delta)
final_text = "".join(full)                         # reassembled full response
```

> ⚠️ **Some chunks have `delta.content = None`** (role markers, tool-call deltas, the final stop chunk). Always null-check before using the delta, or you'll crash mid-stream.

Anthropic streams the same way (`client.messages.stream(...)`), yielding text events you iterate over. Same mental model, slightly different chunk shape.

---

## 3. How It Works — The Transport (SSE vs WebSockets)

Under the hood, OpenAI/Anthropic stream over **Server-Sent Events (SSE)** — an HTTP response that stays open and pushes `data:` lines as they're ready, ending with `data: [DONE]`. The SDK parses this for you. When *you* build a web app, you must relay the stream from **your backend → the browser**. Two transports:

| | **SSE (Server-Sent Events)** | **WebSockets** |
|---|---|---|
| Direction | one-way (server → client) | two-way (full duplex) |
| Protocol | plain HTTP | ws:// upgrade |
| Complexity | simple | more setup |
| Reconnect | built-in (auto) | manual |
| Best for | **streaming LLM responses** (the common choice) | live chat, voice, bidirectional, interrupts |

```mermaid
graph LR
    O[OpenAI/Anthropic] -->|SSE stream| B[Your backend]
    B -->|SSE or WebSocket| Br[Browser UI]
    Br -.->|cancel / new msg| B
```

> 💡 **Default to SSE for LLM text streaming** — it's simpler, HTTP-native, and one-way is all you need to push tokens. Reach for **WebSockets** when you need rich two-way interaction (live voice, mid-stream user interrupts, collaborative sessions).

---

## 4. Code Example — Streaming Through a Backend to the Browser

A minimal FastAPI endpoint that relays the model stream to the client via SSE:

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from openai import OpenAI

app = FastAPI()
client = OpenAI()

@app.get("/chat")
def chat(q: str):
    def event_stream():
        stream = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": q}],
            stream=True,
        )
        for chunk in stream:
            delta = chunk.choices[0].delta.content
            if delta:
                yield f"data: {delta}\n\n"          # SSE frame
        yield "data: [DONE]\n\n"
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

```javascript
// Browser: consume the SSE stream
const es = new EventSource("/chat?q=Explain+streaming");
es.onmessage = (e) => {
  if (e.data === "[DONE]") { es.close(); return; }
  document.getElementById("out").textContent += e.data;   // append each token
};
```

> 🔑 **The pattern:** provider stream → your generator `yield`s frames → `StreamingResponse` → browser appends. The same shape works in Node (`res.write`), Flask, Express, etc.

### Async streaming (for concurrency)

```python
from openai import AsyncOpenAI
aclient = AsyncOpenAI()

async def astream(prompt):
    stream = await aclient.chat.completions.create(
        model="gpt-4o-mini", stream=True,
        messages=[{"role": "user", "content": prompt}])
    async for chunk in stream:
        if (d := chunk.choices[0].delta.content):
            yield d
```

---

## 5. Cancellation & Error Handling

Streams are long-lived, so things can go wrong mid-flight — handle it.

```python
import asyncio
from openai import AsyncOpenAI
aclient = AsyncOpenAI()

async def stream_with_control(prompt, max_seconds=20):
    stream = await aclient.chat.completions.create(
        model="gpt-4o-mini", stream=True,
        messages=[{"role": "user", "content": prompt}])
    try:
        async with asyncio.timeout(max_seconds):       # cap total time
            async for chunk in stream:
                if (d := chunk.choices[0].delta.content):
                    yield d
    except asyncio.TimeoutError:
        yield "\n[stopped: timeout]"
    finally:
        await stream.close()                            # ⬅ free the connection
```

> 💡 **Production must-haves:** (1) **cancellation** — if the user navigates away/clicks stop, close the stream so you stop paying for tokens; (2) **timeouts**; (3) **partial-failure handling** — a stream can error *after* emitting some tokens, so wrap the loop and surface a graceful message; (4) **buffering/flush** — ensure your server framework actually flushes each chunk (disable response buffering/proxy buffering, e.g. Nginx `X-Accel-Buffering: no`).

---

## 6. Common Pitfalls

- ⚠️ **Not null-checking `delta.content`.** Role/stop/tool chunks have `None` — crashes if you concatenate blindly.
- ⚠️ **Proxy/server buffering eats the stream.** Nginx or a framework buffering the response defeats streaming (user still waits for the end). Disable buffering on the streaming route.
- ⚠️ **No cancellation.** User leaves but generation continues → wasted tokens/money and held connections. Close streams on disconnect.
- ⚠️ **Forgetting to reassemble for storage.** You still usually need the *full* text (to save/log) — accumulate deltas, don't only print them.
- ⚠️ **Streaming structured/JSON output naively.** Partial JSON isn't valid until complete — don't parse mid-stream; wait for the end (or use streaming-aware parsers).
- ⚠️ **Tool calls while streaming.** Tool-call arguments arrive as deltas too; accumulate them before executing.
- ⚠️ **Assuming streaming reduces cost/total time.** It only improves *perceived* latency; total tokens/time are the same.

---

## 7. When to Stream / When NOT to

**Stream when:** ✅ a human is watching the output appear (chatbots, assistants, copilots); ✅ responses are long; ✅ you want stop/cancel control.

**Don't bother when:**
- ❌ Backend/batch jobs with no human waiting (just get the full response).
- ❌ You need the *complete* structured result before doing anything (e.g., extract JSON then act) — streaming adds complexity for no UX gain.
- ❌ Very short responses where time-to-first-token ≈ total time.

> 💡 You can do both: stream to the UI for feel **and** accumulate the full text server-side for logging, evaluation, and downstream steps.

---

## 8. Exercises 🧪

1. **First stream.** Convert a normal completion to `stream=True` and print tokens live with `flush=True`. Note how much sooner text appears.
2. **Measure TTFT.** Time the gap to the first token vs. total completion time for a long prompt. Compute time-to-first-token.
3. **Backend relay.** Build the FastAPI SSE endpoint (§4) and consume it from a tiny HTML page with `EventSource`. Watch tokens stream into the browser.
4. **Cancellation.** Add a stop button (or a timeout) that closes the stream mid-generation. Confirm generation actually stops (check `usage`/logs).
5. **Reassemble + store.** While streaming to the screen, also accumulate the full text and "save" it (print at the end). Verify it matches a non-streamed call.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Streaming](https://platform.openai.com/docs/api-reference/streaming) (free) — official streaming reference.
- 🔗 [MDN — Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) (free) — how SSE works in the browser.
- 🔗 [FastAPI — StreamingResponse](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse) (free) — relay streams from your backend.
- 🔗 [Anthropic — Streaming Messages](https://docs.anthropic.com/en/api/messages-streaming) (free) — Claude's streaming events.

---

➡️ **Next:** [05 · Model Selection Strategy](05_Model_Selection_Strategy.md) — a practical framework for choosing GPT vs. Claude vs. local vs. fine-tuned for each task.
