# 06 · Cost, Rate Limits & Caching

> **Goal**: Keep your LLM bill and latency under control. Master token economics, rate limits and backoff, **caching** (exact + semantic + prompt caching), **batching**, prompt compression, and fallback patterns — the engineering that makes GenAI affordable and reliable at scale.
> **Prerequisites**: [OpenAI API Mastery](01_OpenAI_API_Mastery.md), [Tokenization](../02_NLP_And_Language_Models/05_Tokenization.md), [Model Selection Strategy](05_Model_Selection_Strategy.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Every API call to an LLM costs money, measured in **tokens** (chunks of text — roughly ¾ of a word each). You pay for **input** tokens (what you send) and **output** tokens (what it generates). At a few cents per call it feels free — but multiply by millions of users and it becomes a serious bill. This note is about **spending less without losing quality.**

> 🧒 **Everyday analogy — a phone plan with per-message charges.**
> Imagine texting where you pay for every word you send *and* every word you receive. You'd quickly learn habits: don't repeat yourself, save common replies instead of retyping them, send bulk messages at off-peak discount, and don't send a novel when a sentence works. That's exactly the toolkit here: **caching** (don't pay twice for the same answer), **batching** (bulk discount), **prompt trimming** (send less), and **picking a cheaper plan** (smaller model) when it'll do.

There's also **rate limits**: providers cap how many requests/tokens you can use per minute. Exceed them and you get errors — so your code must slow down gracefully (**backoff**) instead of crashing.

> 💡 **Punchline:** Cost = tokens × price. Cut tokens (trim prompts, cache, smaller models), cut calls (cache, batch), and handle rate limits with retries + backoff. These few habits routinely cut bills by 50–90%.

---

## 1. Why This Matters

- 💸 **Cost can dominate** a GenAI product's economics. Naive implementations cost 5–10× what a tuned one does.
- 🚦 **Rate limits cause outages** if unhandled — bursts hit `429` and requests fail.
- ⚡ **Caching/batching also cut latency**, not just cost — a cache hit is ~instant.
- 📈 **It's the difference between a demo and a viable product.** A feature that's great but unaffordable at scale doesn't ship.

> 🔑 **Cost engineering is a core backend GenAI skill.** The model gives you capability; *you* make it economically and operationally sustainable.

---

## 2. The Core Concept — Token Economics

You're billed per token, with **output tokens usually costing more than input** (often 3–5×). So:

$$
\text{cost} = \frac{\text{input\_tokens}}{10^6}\times p_{in} + \frac{\text{output\_tokens}}{10^6}\times p_{out}
$$

```python
import tiktoken
enc = tiktoken.encoding_for_model("gpt-4o-mini")

def estimate_cost(prompt, expected_output_tokens, p_in, p_out):
    in_toks = len(enc.encode(prompt))
    return (in_toks/1e6)*p_in + (expected_output_tokens/1e6)*p_out

# Example: $0.15/M input, $0.60/M output
print(estimate_cost("Summarize: " + "..."*500, 300, 0.15, 0.60))
```

> 💡 **Key levers that follow directly from the formula:**
> - **Fewer input tokens** → trim system prompts, retrieve less/better context, compress history.
> - **Fewer output tokens** → ask for concise answers, cap `max_tokens`, request structured/short formats.
> - **Cheaper per-token price** → smaller model ([note 05](05_Model_Selection_Strategy.md)) or self-hosting at scale.
> - **Don't generate at all** → cache and reuse.

> ⚠️ **Hidden multipliers:** the API is [stateless](../04_Prompt_Engineering/01_Prompting_Fundamentals.md) — every chat turn resends the *whole* history, so input tokens grow each message. Few-shot examples and large RAG context are paid **on every call**. These dominate real bills.

---

## 3. How It Works — Caching (the biggest lever)

If you've already paid for an answer, don't pay again. Three kinds, increasingly powerful:

```mermaid
graph TD
    Q[Incoming request] --> E{Exact match in cache?}
    E -->|yes| R1["Return cached answer (free, instant)"]
    E -->|no| S{Semantically similar cached?}
    S -->|yes, similarity > 0.95| R2[Return cached answer]
    S -->|no| P{Shared prefix cached by provider?}
    P -->|yes| R3[Pay full price only for new tokens]
    P -->|no| LLM["Full LLM call · cache the result"]
```

### 3.1 Exact-match caching
Hash the request (model + messages + params); if seen before, return the stored response. Trivial, huge wins for repeated identical queries (FAQs, idempotent calls). Use a dict, Redis, etc.

### 3.2 Semantic caching
Many queries *mean* the same thing but aren't byte-identical ("reset password" vs "how do I change my password"). **Embed** the query, search a vector store of past queries ([Module 03](../03_Embeddings_And_Representations/01_What_Are_Embeddings.md)); if a past query is similar enough (e.g., cosine > 0.95), reuse its answer.

```python
# Sketch: semantic cache
def cached_answer(query, threshold=0.95):
    qv = embed(query)
    hit, score = nearest_cached(qv)            # vector search over past Q&A
    if score >= threshold:
        return hit.answer                      # cache hit → no LLM call
    ans = call_llm(query)
    store(qv, query, ans)                      # remember for next time
    return ans
```

> ⚠️ **Semantic cache risk:** too-low a threshold returns *wrong* cached answers for subtly different questions. Tune carefully; exclude time-sensitive/personalized queries from caching.

### 3.3 Provider prompt caching
Providers cache a **repeated prefix** (big system prompt, tool defs, RAG context) so you pay full price once, then a fraction (~10–25%) on reuse. OpenAI does this automatically for long shared prefixes; Anthropic uses explicit `cache_control` ([note 02](02_Anthropic_Claude_API.md)). Order your prompt **static-prefix first, variable part last** to maximize cache hits.

> 🔑 **Biggest real-world saver for RAG/agents/chatbots:** the large, repeated context (instructions, retrieved docs, history) gets cached instead of re-billed every call.

---

## 4. Rate Limits, Backoff & Batching

### 4.1 Rate limits
Providers cap **RPM** (requests/min) and **TPM** (tokens/min) per account/tier. Exceeding → HTTP `429`. Limits rise as your usage tier grows.

### 4.2 Exponential backoff with jitter (must-have)
On `429`/`5xx`, wait and retry — with increasing, randomized delays so retries don't stampede.

```python
import random, time
from openai import OpenAI, RateLimitError
client = OpenAI()

def call(prompt, retries=5):
    for i in range(retries):
        try:
            return client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[{"role": "user", "content": prompt}]).choices[0].message.content
        except RateLimitError:
            time.sleep(min(60, 2**i) + random.random())   # backoff + jitter
    raise RuntimeError("rate limited")
```

### 4.3 Batching
- **Concurrency:** use the async client + `asyncio.gather` to parallelize within your limits ([note 01](01_OpenAI_API_Mastery.md)).
- **Batch API:** for non-urgent bulk jobs (embedding a corpus, mass classification), submit a batch for ~**50% off** with ~24h turnaround.

> 💡 Combine: a **token-bucket rate limiter** in front of a concurrency pool keeps you maximally fast *without* tripping limits.

---

## 5. Code Example — A Cost-Aware Client Wrapper

Layering exact cache + backoff + budget tracking into one reusable call path:

```python
import hashlib, json, time, random
from openai import OpenAI, RateLimitError
client = OpenAI()
_cache: dict[str, str] = {}
_spent_tokens = 0

def _key(model, messages, params):
    return hashlib.sha256(json.dumps([model, messages, params], sort_keys=True).encode()).hexdigest()

def ask(prompt, model="gpt-4o-mini", max_tokens=512, **params):
    global _spent_tokens
    msgs = [{"role": "user", "content": prompt}]
    k = _key(model, msgs, {"max_tokens": max_tokens, **params})
    if k in _cache:                                   # 1) exact cache hit → free
        return _cache[k]
    for i in range(5):                                # 2) call with backoff
        try:
            r = client.chat.completions.create(
                model=model, messages=msgs, max_tokens=max_tokens, **params)
            _spent_tokens += r.usage.total_tokens     # 3) track usage for budgeting
            out = r.choices[0].message.content
            _cache[k] = out                           # 4) store for reuse
            return out
        except RateLimitError:
            time.sleep(min(60, 2**i) + random.random())
    raise RuntimeError("exhausted retries")
```

> 🔑 In production, back the cache with **Redis** (shared across instances, TTL), add **semantic** caching for paraphrases, enable **provider prompt caching** for big prefixes, and emit `usage` to your metrics so cost is observable.

---

## 6. Common Pitfalls

- ⚠️ **No caching.** Re-paying for identical/similar requests is the most common waste. Add exact caching first — it's easy and high-impact.
- ⚠️ **Unbounded conversation history.** Resending the whole chat every turn balloons input cost. Trim or summarize old turns.
- ⚠️ **No `max_tokens` cap.** Runaway outputs cost the most (output is priciest). Always cap.
- ⚠️ **No backoff on 429.** Causes cascading failures under load. Always retry with exponential backoff + jitter.
- ⚠️ **Semantic cache threshold too loose.** Returns wrong answers. Tune; never cache personalized/time-sensitive results.
- ⚠️ **Variable text before static prefix.** Defeats provider prompt caching. Put fixed content first.
- ⚠️ **No cost observability.** If you don't log `usage` per request/feature/user, you can't find or fix the expensive paths.
- ⚠️ **Using a flagship model where a small one suffices.** Often the single biggest cost lever ([note 05](05_Model_Selection_Strategy.md)).
- ⚠️ **No fallback.** If your primary provider/model errors or is rate-limited, requests fail. Add a fallback model/provider.

---

## 7. When to Apply What

| Symptom | Fix |
|---------|-----|
| Same/similar queries repeat | exact + **semantic caching** |
| Large fixed context every call (RAG/agent) | **provider prompt caching** + put static first |
| Big bulk, latency-tolerant job | **Batch API** (~50% off) |
| Bursty traffic hitting 429s | **backoff + jitter** + rate limiter |
| Output too long/expensive | cap `max_tokens`, ask for concise/structured output |
| Bill dominated by an easy task | **downgrade the model** ([note 05](05_Model_Selection_Strategy.md)) |
| Provider/model outage risk | **fallback** model/provider |

> 💡 **Order of attack:** measure first (log `usage`), then: right-size the model → cache → trim prompts/history → batch → compress. Don't optimize blind.

---

## 8. Exercises 🧪

1. **Token accounting.** Use `tiktoken` to count input tokens for a realistic RAG prompt (system + 3 retrieved chunks + question). Estimate cost at two models' prices. Which part dominates?
2. **Exact cache.** Add the §5 dict cache to a script that asks the same 5 questions repeatedly. Measure call count and cost with vs. without it.
3. **Semantic cache.** Build a tiny semantic cache (embed + cosine). Feed 10 paraphrased versions of 3 questions. Measure the hit rate; find a threshold that avoids wrong hits.
4. **Backoff under load.** Fire 100 concurrent requests to trip a low rate limit. Confirm naive code fails and backoff+jitter recovers. Compare success rates.
5. **History growth.** Simulate a 20-turn chat resending full history. Plot input tokens per turn. Then add summarization of old turns and re-plot the savings.
6. **Batch savings.** Embed 1,000 texts via live calls vs. the Batch API. Compare cost and wall-clock time.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Rate Limits](https://platform.openai.com/docs/guides/rate-limits) (free) — limits, tiers, and backoff guidance.
- 🔗 [OpenAI — Prompt Caching](https://platform.openai.com/docs/guides/prompt-caching) (free) — automatic prefix caching and how to structure prompts for it.
- 🔗 [OpenAI — Batch API](https://platform.openai.com/docs/guides/batch) (free) — ~50% cheaper async bulk processing.
- 🔗 [Anthropic — Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) (free) — explicit caching for big repeated context.
- 🔗 [GPTCache (GitHub)](https://github.com/zilliztech/GPTCache) (free) — a ready-made semantic caching library.

---

🎉 **You've finished Module 05!** You can now talk to models from code across providers (OpenAI, Claude, local), use tools/vision/structured outputs, stream responses for great UX, choose the right model per task, and keep cost, rate limits, and latency under control. This is the day-to-day toolkit of backend GenAI engineering.

➡️ **Next module:** [06 · Vector Databases](../06_Vector_Databases/01_Vector_DB_Fundamentals.md) — where embeddings live and how you search billions of them fast, the storage layer behind RAG.
