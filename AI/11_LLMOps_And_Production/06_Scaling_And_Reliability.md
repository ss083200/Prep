# 06 · Scaling & Reliability

> **Goal**: Learn how to keep an LLM application **fast and available under load and failure**. You'll learn the core reliability patterns — **retries with backoff**, **timeouts**, **fallback chains**, **circuit breakers**, **load balancing**, **request queuing**, and **graceful degradation** — and how to combine them so that a slow or failing model provider doesn't take down your whole service.
> **Prerequisites**: [Cost, Rate Limits & Caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md), [Deployment Patterns](03_Deployment_Patterns.md), [Observability & Tracing](02_Observability_And_Tracing.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

LLM calls are **slow** (seconds, not milliseconds), **rate-limited** (the provider caps how many you can send), and **occasionally fail** (timeouts, 500s, overloaded). If your app naively makes one call and waits, a single hiccup at the provider becomes a broken feature for your users. Reliability engineering is about expecting those problems and handling them gracefully: retry the transient blips, fall back to another model when one is down, stop hammering a service that's clearly broken, and queue work so a traffic spike doesn't overwhelm you.

> 🧒 **Everyday analogy — a busy restaurant kitchen.**
> One chef (provider) can only cook so many dishes at once (rate limit). If an order takes too long, the waiter checks back instead of standing there forever (**timeout**). If a dish comes out wrong, they re-fire it once or twice (**retry**) — but if that station is on fire, they stop sending orders there and route to another station (**circuit breaker + fallback**). At the host stand, a waiting list keeps the dining room from overflowing (**queue**). The goal: diners still get fed even when one station struggles.

> 💡 **Punchline:** Reliable LLM systems assume failure. The toolkit is **timeouts + retries with backoff** (transient errors), **fallback chains** (provider/model failover), **circuit breakers** (stop calling a dead service), **load balancing** (spread across replicas/providers), and **queuing + rate limiting** (absorb spikes). Layer them so one failure never cascades.

---

## 1. Why This Matters

- 🐌 **LLMs are slow & flaky.** Multi-second latency, occasional timeouts and 5xx, and hard rate limits are normal — not exceptions.
- 📉 **Failures cascade.** Without isolation, one overloaded provider can hang every request and exhaust your connection pool, taking down the whole app.
- 📈 **Traffic spikes.** Bursts exceed rate limits instantly; you need to queue and shed load instead of erroring out.
- 💰 **Reliability ≠ infinite retries.** Naive retries amplify load and cost ([denial-of-wallet](05_Security_OWASP_LLM.md)). Patterns must be bounded.

> 🔑 **A production LLM app is a distributed system calling an unreliable, rate-limited dependency. Design for that reality, not the happy path.**

---

## 2. The Core Concept — The Reliability Toolkit

| Pattern | Solves | One-liner |
|---------|--------|-----------|
| **Timeout** | hung requests | give up after N seconds; never wait forever |
| **Retry + backoff** | transient errors (429, 5xx) | try again, waiting longer each time + jitter |
| **Fallback chain** | a model/provider is down | try B if A fails (GPT-4o → Claude → smaller model) |
| **Circuit breaker** | a service is *consistently* failing | stop calling it for a while; fail fast |
| **Load balancing** | capacity & rate limits | spread requests across replicas/keys/providers |
| **Queue + rate limit** | traffic spikes & provider caps | buffer work, release at a safe rate |
| **Graceful degradation** | everything's down | return a useful reduced experience, not an error |

```mermaid
graph LR
    R[Request] --> Q[Queue / rate limiter]
    Q --> LB[Load balancer]
    LB --> CB{Circuit breaker}
    CB -->|closed| P1[Primary provider<br/>timeout+retry]
    CB -->|open| F[Fallback chain]
    P1 -->|fail| F
    F -->|all fail| D[Graceful degradation]
```

> 💡 **Each pattern targets a different failure mode.** You don't pick one — you compose them into a single resilient request path.

---

## 3. How It Works — Each Pattern in Depth

### Timeouts
Always set a request timeout. A provider that hangs will otherwise hold your worker/connection indefinitely, and enough hung requests exhaust your pool → total outage. Set timeouts slightly above your p99 latency. For streaming, use a **time-to-first-token** timeout.

### Retries with Exponential Backoff + Jitter
Retry only **transient** errors (HTTP 429 rate-limit, 500/502/503, network blips) — **never** retry deterministic errors (400 bad request, 401 auth). Wait `base × 2^attempt` seconds, plus random **jitter** so many clients don't retry in sync (a "thundering herd"). Cap at 3–5 attempts. Honor the provider's `Retry-After` header when present ([rate-limit handling](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md)).

### Fallback Chains (Failover)
When the primary fails after retries, fall back to an alternative: another **provider** (OpenAI → Anthropic), another **model** (large → smaller/cheaper), or **cached/stale** results. This requires a [provider-agnostic interface](03_Deployment_Patterns.md) so you can swap `base_url`/client. Order fallbacks by quality, but accept "good enough" over "down."

### Circuit Breakers
If a service fails repeatedly, stop calling it — every call wastes a timeout and adds load. The breaker has three states:
- **Closed** (normal) — calls pass through; count failures.
- **Open** (tripped) — after N failures, *immediately fail/fallback* without calling, for a cooldown period.
- **Half-open** — after cooldown, allow one trial call; success → close, failure → re-open.

This gives the struggling provider time to recover and makes *your* app fail fast instead of hanging.

### Load Balancing
Spread requests to increase capacity and dodge per-key rate limits: across **self-hosted replicas** (a load balancer in front of [vLLM](03_Deployment_Patterns.md) instances), across **multiple API keys/regions**, or across **providers**. Strategies: round-robin, least-connections, or latency-aware.

### Queuing & Rate Limiting
A spike can exceed provider limits instantly. Put a **queue** in front: accept requests, process at a controlled rate (a token-bucket limiter sized to your provider quota). For long jobs, go **async** — return a job ID, process in a background worker, notify on completion. Apply **backpressure**: when the queue is full, shed load (reject with 503 + `Retry-After`) rather than melting down.

### Graceful Degradation
When all else fails, degrade instead of erroring: return a cached/stale answer, a smaller-model response, a templated fallback message, or a "try again shortly." A reduced experience beats a 500.

> 🔑 **Retry the blips, fail fast on the dead, spread the load, queue the spikes, and always have a degraded answer ready.**

---

## 4. The Mechanism — A Composed Resilient Request Path

```mermaid
sequenceDiagram
    participant U as User
    participant Q as Queue/Limiter
    participant CB as Circuit Breaker
    participant A as Provider A
    participant B as Provider B (fallback)
    U->>Q: request
    Q->>CB: dequeue at safe rate
    alt breaker closed
        CB->>A: call (timeout + retries+backoff)
        A-->>CB: 503 after retries
        CB->>CB: record failures - maybe OPEN
    end
    CB->>B: fallback
    B-->>CB: 200 OK
    CB-->>U: response
    Note over U,B: if B also fails - graceful degradation (cache / message)
```

The order matters: **rate-limit/queue first** (don't even start work you can't sustain), then **circuit breaker** (don't call known-dead services), then the call with **timeout + retry**, then **fallback**, then **degradation**. Wrap the whole thing in [tracing](02_Observability_And_Tracing.md) so you can see retry rates, breaker trips, and fallback frequency.

> 📐 **Backoff with jitter:** wait $t = \min(t_{max},\; \text{base} \cdot 2^{\,n}) \times (1 + \text{rand}(0,1))$ for attempt $n$. Exponential growth backs off fast; jitter de-synchronizes clients to avoid a thundering herd.

---

## 5. Code Example — Retry, Fallback, Circuit Breaker

```python
import time, random
from openai import OpenAI, APIStatusError, APITimeoutError, RateLimitError

oai = OpenAI(timeout=30)        # always set a timeout

# --- Retry with exponential backoff + jitter (transient errors only) ---
def call_with_retry(client, model, messages, max_attempts=4):
    for attempt in range(max_attempts):
        try:
            return client.chat.completions.create(
                model=model, messages=messages, max_tokens=500,
            ).choices[0].message.content
        except (RateLimitError, APITimeoutError, APIStatusError) as e:
            status = getattr(e, "status_code", 500)
            if status in (400, 401, 403) or attempt == max_attempts - 1:
                raise                                   # don't retry client errors
            wait = min(20, 1 * 2 ** attempt) * (1 + random.random())   # backoff+jitter
            print(f"  transient error ({status}); retry in {wait:.1f}s")
            time.sleep(wait)

# --- Simple circuit breaker ---
class CircuitBreaker:
    def __init__(self, threshold=3, cooldown=30):
        self.threshold, self.cooldown = threshold, cooldown
        self.failures, self.open_until = 0, 0
    def allow(self):
        return time.time() >= self.open_until          # half-open after cooldown
    def record(self, ok):
        if ok:
            self.failures = 0
        else:
            self.failures += 1
            if self.failures >= self.threshold:
                self.open_until = time.time() + self.cooldown   # trip OPEN
                print("  circuit OPEN — skipping primary")

# --- Fallback chain with the breaker in front ---
breaker = CircuitBreaker()
PROVIDERS = [("primary", oai, "gpt-4o-mini"),
             ("fallback", oai, "gpt-3.5-turbo")]       # swap clients/base_url in real use

def ask_resilient(messages):
    for name, client, model in PROVIDERS:
        if name == "primary" and not breaker.allow():
            continue                                    # breaker open → skip, fail fast
        try:
            out = call_with_retry(client, model, messages)
            if name == "primary": breaker.record(True)
            return out
        except Exception as e:
            if name == "primary": breaker.record(False)
            print(f"  {name} failed: {e}; trying next…")
    return "Sorry, the assistant is busy right now — please try again shortly."  # graceful degradation

print(ask_resilient([{"role": "user", "content": "Hello!"}]))
```

> 💡 In production, prefer battle-tested libraries: **`tenacity`** for retries, **`pybreaker`** for circuit breakers, an async queue/`asyncio.Semaphore` or a gateway like **LiteLLM** (built-in retries, fallbacks, load balancing across providers) instead of hand-rolling.

---

## 6. Common Pitfalls

- ⚠️ **No timeout.** A hung provider call holds workers forever → connection-pool exhaustion → total outage. Always set one.
- ⚠️ **Retrying non-transient errors.** Retrying a 400/401 just wastes time and money. Only retry 429/5xx/network.
- ⚠️ **Retries without jitter.** Synchronized retries create a thundering herd that re-overloads the recovering service.
- ⚠️ **Unbounded retries/fallbacks.** Amplifies load and cost ([denial-of-wallet](05_Security_OWASP_LLM.md)). Cap attempts.
- ⚠️ **No circuit breaker.** You keep calling a dead service, eating a full timeout each time and piling up latency.
- ⚠️ **Ignoring `Retry-After`.** Providers tell you how long to wait on 429 — honor it instead of guessing.
- ⚠️ **Synchronous long jobs.** Holding an HTTP request open for a 60s generation doesn't scale. Go async with a queue + job ID.
- ⚠️ **Silent fallback to worse quality.** Failing over to a weaker model is fine, but **log/trace it** so you know how often it happens.

---

## 7. When to Use / When NOT to Use

| Pattern | Use when | Skip / go light when |
|---------|----------|----------------------|
| Timeout | **always** | never skip |
| Retry + backoff | **always** (transient errors happen) | non-transient errors |
| Fallback chain | uptime matters; multi-provider feasible | prototype; single-model is acceptable |
| Circuit breaker | calling external/self-hosted services at scale | tiny internal tool with low traffic |
| Load balancing | hitting rate limits / need throughput | low volume under a single key's quota |
| Queue + async | spiky traffic, long jobs, strict rate caps | low, steady traffic with short calls |
| Graceful degradation | user-facing, availability-critical | internal batch job that can just fail & retry |

> 🔑 **Timeouts + bounded retries are non-negotiable for any production app; add fallback, circuit breakers, load balancing, and queuing as your traffic and uptime requirements grow.** Start simple, layer in resilience as scale demands — and trace everything so you can see what's failing.

---

## 8. Exercises 🧪

1. **Add backoff+jitter.** Take a naive `client.create()` call and wrap it with retry + exponential backoff + jitter. Simulate 429s and confirm it recovers.
2. **Build a fallback chain.** Configure a primary and a secondary model. Force the primary to fail and verify failover + that the switch is logged.
3. **Circuit breaker.** Use the `CircuitBreaker` above (or `pybreaker`). Make the primary fail repeatedly; confirm it trips OPEN and fails fast, then recovers half-open.
4. **Rate limiter.** Implement a token-bucket limiter and run 100 concurrent requests through it. Confirm you stay under a set requests/sec.
5. **Degrade gracefully.** Make *all* providers fail and verify the user gets a useful fallback message (or cached answer), never a raw 500.

---

## 9. Resources 🔗

- 🔗 [tenacity](https://tenacity.readthedocs.io/) (free) — Python retry library: backoff, jitter, stop conditions.
- 🔗 [LiteLLM](https://docs.litellm.ai/) (free, OSS) — unified gateway with built-in retries, fallbacks, and load balancing across 100+ providers.
- 🔗 [Martin Fowler — CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) (free) — the canonical explanation of the pattern.
- 🔗 [AWS — Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) (free) — why jitter matters, with data.

---

🎉 **You've finished Module 11!** You can now run a production LLM system: evaluate it ([01](01_LLM_Evaluation_Frameworks.md)), observe it ([02](02_Observability_And_Tracing.md)), deploy it ([03](03_Deployment_Patterns.md)), control its cost ([04](04_Cost_Optimization.md)), secure it ([05](05_Security_OWASP_LLM.md)), and keep it fast and available under load ([06](06_Scaling_And_Reliability.md)). That completes the operational backbone of GenAI engineering.

➡️ **Next module:** [01 · Project: RAG Chatbot](../12_Practical_Projects/01_Project_RAG_Chatbot.md) — time to put it all together and build real, end-to-end projects.
