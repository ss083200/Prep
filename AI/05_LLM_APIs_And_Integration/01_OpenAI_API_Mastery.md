# 01 · OpenAI API Mastery

> **Goal**: Become fluent with the OpenAI API — the most common way backend engineers talk to LLMs from code. Master chat completions, parameters, function/tool calling, vision, structured outputs, embeddings, and the Batch API, with production-ready patterns (retries, errors, async).
> **Prerequisites**: [Prompting Fundamentals](../04_Prompt_Engineering/01_Prompting_Fundamentals.md), [Structured Output Prompting](../04_Prompt_Engineering/04_Structured_Output_Prompting.md).
> **Time**: ~55 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

An **API** (Application Programming Interface) is just a way for *your code* to talk to *someone else's service* over the internet. The OpenAI API lets your program send text to a model and get the model's reply back — no chat window, just code.

> 🧒 **Everyday analogy — ordering at a drive-through.**
> You (your code) pull up and place an order through the speaker: *"one burger, no onions"* (your prompt + settings). The kitchen (OpenAI's servers) prepares it and hands you the food (the model's response). You don't see the kitchen; you just send a structured request and get a structured reply. The **API key** is your account/payment card — it identifies you and gets billed.

Everything in this note is variations on that one exchange: *send a request → get a response.* Once you've done one API call, function calling, vision, and batching are just **extra fields** on the same request.

> 💡 **Punchline:** The whole API is "send messages, get a message back." Master that core loop, then layer on tools, images, and structured outputs as needed.

---

## 1. Why This Matters

The API is **how real GenAI software is built.** Chat UIs are for humans; your backend uses the API to:

- 🔌 **Integrate LLMs into apps** — summarize, classify, extract, generate, answer.
- 🛠️ **Call your own functions** (tool calling) — the foundation of [agents](../08_AI_Agents/01_Agent_Fundamentals.md) and [RAG](../07_RAG/01_RAG_Architecture.md).
- 🖼️ **Process images** (vision) and produce **embeddings** for search.
- 💰 **Control cost/latency** via model choice, `max_tokens`, and the Batch API.

> 🔑 **OpenAI's API shape became the de-facto standard** — Azure OpenAI, many open-source servers (vLLM, Ollama, LM Studio, Together, Groq) expose an *OpenAI-compatible* endpoint. Learn this one well and you can talk to dozens of providers by just changing the `base_url`.

---

## 2. The Core Concept — Chat Completions

The primary endpoint takes a **list of messages** (with roles, from [note 01 of Module 04](../04_Prompt_Engineering/01_Prompting_Fundamentals.md)) and returns the assistant's next message.

```python
from openai import OpenAI
client = OpenAI()                       # reads OPENAI_API_KEY from env

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a concise assistant."},
        {"role": "user",   "content": "Explain TCP in one sentence."},
    ],
)
print(resp.choices[0].message.content)
print(resp.usage)        # prompt_tokens, completion_tokens, total_tokens
```

> ⚠️ **Never hardcode your API key in code.** Load it from an environment variable or secrets manager. A leaked key = someone else spending your money. Add it to `.gitignore`; rotate immediately if exposed.

### Key request parameters

| Parameter | Effect | Typical |
|-----------|--------|---------|
| `model` | which model | `gpt-4o`, `gpt-4o-mini`, `o4-mini`... |
| `temperature` | randomness (0–2) | 0–0.3 factual, 0.7+ creative |
| `max_tokens` (`max_completion_tokens`) | cap output length & cost | set it! |
| `top_p` | nucleus sampling (alt to temperature) | leave default usually |
| `stop` | strings that end generation | e.g. `"\n\n"` |
| `seed` | best-effort reproducibility | for testing |
| `response_format` | force JSON / schema | structured output |
| `stream` | stream tokens as they generate | UX (see [note 04](04_Streaming_And_Real_Time.md)) |

> 💡 **The Responses API.** OpenAI also offers a newer `client.responses.create(...)` interface that unifies tools, state, and multimodal input. Chat Completions remains the most widely supported/compatible; concepts transfer directly. Use whichever your stack standardizes on.

---

## 3. How It Works — Function (Tool) Calling

The most important backend feature: the model can ask **your code** to run a function, then use the result. The model never runs anything itself — it just outputs *which* function and *what arguments*; **you** execute it and feed the result back.

```mermaid
graph TD
    U[User question] --> M[Model]
    M -->|wants data| T["Returns tool_call:<br/>get_weather(city='Tokyo')"]
    T --> C[YOUR code runs the real function]
    C -- "result: 22°C" --> M2[Model continues with the result]
    M2 --> A[Natural-language answer]
```

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current temperature for a city.",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]

messages = [{"role": "user", "content": "What's the weather in Tokyo?"}]
r = client.chat.completions.create(model="gpt-4o", messages=messages, tools=tools)

msg = r.choices[0].message
if msg.tool_calls:
    call = msg.tool_calls[0]
    args = json.loads(call.function.arguments)        # {"city": "Tokyo"}
    result = get_weather(**args)                      # ← you run the real code
    messages += [msg, {                               # append the model's call...
        "role": "tool", "tool_call_id": call.id,
        "content": json.dumps(result),                # ...and the real result
    }]
    final = client.chat.completions.create(model="gpt-4o", messages=messages, tools=tools)
    print(final.choices[0].message.content)
```

> 🔑 **This is the productized [ReAct loop](../04_Prompt_Engineering/03_Advanced_Patterns.md).** The model *reasons* about which tool to call; *you* perform the *action*; the result grounds the next step. Tool calling underpins agents, RAG retrieval, and any LLM-to-system integration.
>
> ⚠️ **Security:** tool arguments come from a model influenced by user/retrieved text — treat them as **untrusted input** ([Prompt Security](../04_Prompt_Engineering/05_Prompt_Security.md)). Validate before executing; apply least privilege.

---

## 4. Other Essential Capabilities

### 4.1 Vision (multimodal input)

Send images alongside text — for OCR, description, chart/screenshot understanding.

```python
r = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "What's in this image?"},
        {"type": "image_url", "image_url": {"url": "https://example.com/photo.jpg"}},
        # or a base64 data URL for local files
    ]}],
)
```

### 4.2 Structured Outputs (recap)

Force schema-valid JSON (see [Structured Output Prompting](../04_Prompt_Engineering/04_Structured_Output_Prompting.md)):

```python
r = client.beta.chat.completions.parse(
    model="gpt-4o", messages=[...], response_format=MyPydanticModel)
obj = r.choices[0].message.parsed     # typed, guaranteed shape
```

### 4.3 Embeddings (for search/RAG)

```python
e = client.embeddings.create(model="text-embedding-3-small", input=["hello", "world"])
vectors = [d.embedding for d in e.data]      # feed into a vector DB (Module 06)
```

### 4.4 Batch API (50% cheaper, async)

For large non-urgent jobs (bulk classification, embedding a corpus), submit a file of requests; results return within ~24h at **half price**. Great for offline pipelines where latency doesn't matter.

---

## 5. Production Patterns — Retries, Errors, Async

Network calls fail. Rate limits happen. Production code must handle it.

```python
import asyncio
from openai import AsyncOpenAI, RateLimitError, APIError

aclient = AsyncOpenAI()

async def ask(prompt, retries=4):
    for attempt in range(retries):
        try:
            r = await aclient.chat.completions.create(
                model="gpt-4o-mini",
                messages=[{"role": "user", "content": prompt}],
                timeout=30,
            )
            return r.choices[0].message.content
        except RateLimitError:
            await asyncio.sleep(2 ** attempt)          # exponential backoff
        except APIError as e:
            if attempt == retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)
    raise RuntimeError("exhausted retries")

# Run many requests concurrently (huge throughput win over sequential):
async def main():
    return await asyncio.gather(*[ask(f"Define word #{i}") for i in range(20)])
```

> 💡 **Key production habits:** exponential backoff on `RateLimitError`/`5xx`, set timeouts, use the **async** client for concurrency, cap `max_tokens`, log `usage` for cost tracking, and centralize the client so model/version changes are one-line. (The SDK retries some errors automatically — know its defaults.)

---

## 6. Common Pitfalls

- ⚠️ **Hardcoded/committed API keys.** Use env vars/secrets; never commit. Rotate if leaked.
- ⚠️ **No `max_tokens`.** A runaway generation can be slow and expensive. Always cap.
- ⚠️ **Ignoring rate limits.** Without backoff, bursts get `429`s and fail. Implement retries.
- ⚠️ **Sequential calls for bulk work.** Use async concurrency or the Batch API — 10–50× faster/cheaper.
- ⚠️ **Forgetting the API is stateless.** You resend the *whole* conversation each turn; long chats cost more tokens every message. Trim/summarize history.
- ⚠️ **Not handling tool-call loops.** A model may request multiple tools or loop. Cap iterations; validate arguments.
- ⚠️ **Assuming determinism.** Even at `temperature=0`/`seed`, outputs can vary slightly. Don't hard-assert exact strings in tests.
- ⚠️ **Pinning to a moving `model` alias.** Aliases (`gpt-4o`) can update silently. Pin a dated snapshot for reproducibility when it matters.

---

## 7. When to Use / When NOT to Use

**Use the OpenAI API when:** ✅ you want top-tier quality fast with zero ops; ✅ you need vision/tools/structured outputs out of the box; ✅ prototyping speed matters.

**Reconsider when:**
- ❌ Data can't leave your infrastructure (privacy/compliance) → [local models](03_Open_Source_And_Local_Models.md).
- ❌ Extreme volume where per-token cost dominates → self-hosted open models.
- ❌ You need a capability only another provider has (e.g., huge context, specific model) → [Claude](02_Anthropic_Claude_API.md) or others.

> 💡 Because so many providers are **OpenAI-compatible**, you can often keep this exact code and switch backends by changing `base_url` + `api_key` + `model`. Architect for that flexibility.

---

## 8. Exercises 🧪

1. **First call + cost.** Make a chat completion, print the response and `usage`. Compute the cost from the model's per-token pricing.
2. **Tool calling end-to-end.** Implement `get_weather` (stub returning fake data). Wire the full two-step tool-calling flow from §3 and confirm the model uses your result.
3. **Structured extraction.** Use `parse()` with a Pydantic model to extract `{name, date, amount}` from 5 messy sentences. Verify typed objects.
4. **Concurrency win.** Embed 100 sentences sequentially vs. with `asyncio.gather`. Time both. Report the speedup.
5. **Resilience.** Add exponential-backoff retries and a timeout. Simulate failure (bad model name / tiny timeout) and confirm graceful handling.
6. **Provider swap.** Point the same client at an OpenAI-compatible endpoint (e.g., a local Ollama/vLLM server via `base_url`) and run your code unchanged. (Preview of [note 03](03_Open_Source_And_Local_Models.md).)

---

## 9. Resources 🔗

- 🔗 [OpenAI API Reference](https://platform.openai.com/docs/api-reference) (free) — the canonical, always-current reference.
- 🔗 [OpenAI Cookbook (GitHub)](https://cookbook.openai.com/) (free) — runnable examples for tools, vision, batch, structured outputs.
- 🔗 [OpenAI Python SDK (GitHub)](https://github.com/openai/openai-python) (free) — async client, retries, streaming details.
- 🔗 [Function Calling Guide](https://platform.openai.com/docs/guides/function-calling) (free) — deep dive on tool use.

---

➡️ **Next:** [02 · Anthropic Claude API](02_Anthropic_Claude_API.md) — the other major provider: Messages API, tool use, extended thinking, and prompt caching.
