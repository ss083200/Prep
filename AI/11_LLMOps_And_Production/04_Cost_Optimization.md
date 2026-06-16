# 04 · Cost Optimization

> **Goal**: Learn how to make production LLM apps dramatically cheaper *without* sacrificing quality. You'll learn the token economics that drive cost, and the main levers: **caching** (exact, semantic, and provider prompt caching), **model routing/cascades** (cheap model first), **prompt compression** (fewer tokens), batching, and output control. You'll build a mental model for *where the money goes* and how to cut each line item.
> **Prerequisites**: [Cost, Rate Limits & Caching](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md), [Model Selection Strategy](../05_LLM_APIs_And_Integration/05_Model_Selection_Strategy.md), [Observability](02_Observability_And_Tracing.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

LLM apps charge you **per token** — every word in and out costs money. At prototype scale it's pennies and you don't care. At production scale (millions of requests) it becomes your biggest bill, and small inefficiencies multiply into huge numbers. The good news: most LLM apps are *wildly* wasteful by default — sending the same big prompts repeatedly, using an expensive model for trivial tasks, and re-answering identical questions from scratch. A handful of techniques can cut costs 50–90% while keeping quality the same.

> 🧒 **Everyday analogy — a phone bill that charges per word.**
> Imagine every word you say or hear on a call costs money. You'd stop repeating yourself, you'd use a cheap line for quick chats and the premium line only for important calls, and you'd keep a notepad of answers to common questions instead of asking again. Those exact instincts — **don't repeat, right-size the call, reuse answers** — are LLM cost optimization.

> 💡 **Punchline:** Cost = tokens × price. Cut it by (1) **caching** repeated work (don't pay twice for the same answer or the same prompt prefix), (2) **routing** easy requests to cheap models and only escalating hard ones, and (3) **compressing** prompts to send fewer tokens. Measure first, then attack the biggest line item.

---

## 1. Why This Matters

- 💸 **Cost scales with usage and can dominate.** A few cents per request × millions of requests = a budget line that can dwarf your infra bill.
- 🪙 **Defaults are wasteful.** Most apps resend identical context, over-use top-tier models, and never cache — leaving 50–90% savings on the table.
- ⚡ **Cost and latency often move together.** Smaller prompts and cheaper/cached responses are usually *faster too* — a double win.
- 📊 **You can only optimize what you measure.** Per-request token/cost data ([Note 02](02_Observability_And_Tracing.md)) tells you where to focus.

> 🔑 **Cost optimization is mostly about *not doing redundant or oversized work*.** The levers are simple; the discipline is measuring and applying them where the spend actually is.

---

## 2. The Core Concept — Where the Money Goes

$$\text{Cost} = (\text{input tokens} \times P_{\text{in}}) + (\text{output tokens} \times P_{\text{out}})$$

Three facts shape every optimization:
1. **Output tokens cost more than input** (often 3–5×). Controlling response length matters a lot.
2. **Input tokens add up via repetition** — long system prompts, few-shot examples, and RAG context are resent on *every* call.
3. **Model price varies ~100×** across tiers (a frontier model vs a small one). Using the right-sized model per request is the biggest single lever.

```text
A typical wasteful request:
  [huge system prompt + 10 few-shot examples + big RAG context] → frontier model → long answer
Optimized:
  [cached prefix + compressed context] → cheap model (escalate only if needed) → length-capped answer
```

| Lever | Attacks | Typical savings |
|-------|---------|-----------------|
| **Caching** | repeated answers / prompt prefixes | huge for repetitive traffic |
| **Model routing/cascade** | over-powered model use | very large (100× price gap) |
| **Prompt compression** | bloated input tokens | moderate–large |
| **Output control** | expensive output tokens | moderate |
| **Batching** | per-call overhead / throughput | large for bulk/offline |

> 💡 **Measure your token breakdown first.** Is your cost in input (big prompts) or output (long answers)? In repeated queries or unique ones? The answer tells you which lever to pull.

---

## 3. How It Works — Caching (Three Kinds)

Caching = never pay twice for the same work. There are three distinct kinds:

```mermaid
graph TD
    Q[Incoming request] --> E{Exact same request seen?}
    E -->|yes| EC["Exact cache: return stored answer ($0)"]
    E -->|no| S{Semantically similar to a past one?}
    S -->|yes| SC["Semantic cache: return stored answer"]
    S -->|no| P[Call LLM with prompt-cached prefix]
    P --> PC["Provider prompt cache: cheaper input tokens"]
```

- **Exact-match cache (response cache).** Hash the full request; if identical, return the stored response. Free and instant for repeated identical queries (FAQs, popular questions). ⚠️ Set TTLs; don't cache user-specific or time-sensitive answers wrongly.
- **Semantic cache.** Embed the query; if a past query is *similar enough* (cosine above a threshold), reuse its answer. Catches paraphrases ("reset my password" ≈ "how do I change my password"). ⚠️ Tune the threshold — too loose returns wrong answers.
- **Provider prompt caching.** Providers (OpenAI, Anthropic, Google) cache a **static prompt prefix** (big system prompt, few-shot, long doc) so re-sending it costs a fraction (e.g., ~10–90% off those input tokens) and is faster. Put the *stable* content at the front, variable content at the end.

> 🔑 **Layer all three:** exact cache for identical requests, semantic cache for paraphrases, provider prompt caching for the repeated prefix of everything else. (See [Module 05/06](../05_LLM_APIs_And_Integration/06_Cost_Rate_Limits_Caching.md) for depth.)

---

## 4. The Mechanism — Routing, Compression & Output Control

### 4.1 Model routing & cascades
Not every request needs your most expensive model. **Route by difficulty:**
- **Routing** — a cheap classifier (or rules) sends easy queries to a small model, hard ones to a frontier model.
- **Cascade** — try the cheap model first; only **escalate** to the expensive one if the cheap answer fails a quality/confidence check.

```mermaid
graph LR
    Q[query] --> CH[cheap model]
    CH --> V{good enough?}
    V -->|yes| DONE["return - cheap"]
    V -->|no| EX[escalate to frontier model]
    EX --> DONE2["return - only when needed"]
```

Because the price gap is ~100×, handling even half your traffic on a small model slashes cost. This is often the **single biggest lever**.

### 4.2 Prompt compression
Send fewer input tokens for the same meaning:
- **Trim the obvious** — remove redundant instructions, dead few-shot examples, verbose boilerplate.
- **Retrieve less, better** — [rerank](../07_RAG/04_Retrieval_And_Reranking.md) and pass only the top few chunks instead of stuffing context.
- **Compression tools** — methods like LLMLingua use a small model to drop low-information tokens from prompts.
- **Bake instructions into a [fine-tune](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md)** — so you stop paying for a giant system prompt every call.

### 4.3 Output control & batching
- **Cap output** — set `max_tokens`, ask for concise/structured answers (output tokens are the pricey ones).
- **Batch offline work** — provider **Batch APIs** offer ~50% off for non-urgent bulk jobs; [continuous batching](03_Deployment_Patterns.md) maximizes self-hosted throughput.

> 🔑 **Right-size the model (routing), shrink the input (compression), and limit the output (caps) — then batch anything non-interactive.** Routing usually saves the most; caching saves on repetition; compression saves on every call.

---

## 5. Code Example — A Cost-Optimized Request Path

Combines exact cache + semantic cache + cascade routing.

```python
import hashlib
from openai import OpenAI
import numpy as np
oai = OpenAI()

exact_cache = {}                      # request hash -> answer
sem_queries, sem_answers, sem_vecs = [], [], []   # semantic cache stores

def embed(t): return np.array(oai.embeddings.create(
    model="text-embedding-3-small", input=t).data[0].embedding)

def ask(question, judge_ok):
    # --- 1. EXACT cache: identical question → free ---
    key = hashlib.md5(question.encode()).hexdigest()
    if key in exact_cache:
        return exact_cache[key], "exact-cache"

    # --- 2. SEMANTIC cache: similar question → reuse ---
    qv = embed(question)
    if sem_vecs:
        sims = np.array([qv @ v for v in sem_vecs])
        i = int(sims.argmax())
        if sims[i] > 0.95:            # tuned threshold
            return sem_answers[i], "semantic-cache"

    # --- 3. CASCADE: cheap model first, escalate only if needed ---
    cheap = oai.chat.completions.create(
        model="gpt-4o-mini", max_tokens=300,        # output cap
        messages=[{"role": "user", "content": question}]).choices[0].message.content
    if judge_ok(cheap):
        answer = cheap; route = "cheap-model"
    else:
        answer = oai.chat.completions.create(       # escalate
            model="gpt-4o", max_tokens=300,
            messages=[{"role": "user", "content": question}]).choices[0].message.content
        route = "frontier-model"

    # --- 4. Populate caches ---
    exact_cache[key] = answer
    sem_queries.append(question); sem_answers.append(answer); sem_vecs.append(qv)
    return answer, route

ans, how = ask("What is RAG?", judge_ok=lambda a: len(a) > 20)
print(how, "→", ans[:60])
# Repeated/paraphrased questions now return from cache; easy ones stay on the cheap model.
```

> 💡 The path tries the **cheapest option first at every stage**: exact cache (free) → semantic cache (one embed) → cheap model → frontier only as a last resort. Provider prompt caching (putting stable prefixes first) layers on top automatically.

---

## 6. Common Pitfalls

- ⚠️ **Optimizing before measuring.** Guessing where cost is wastes effort. Pull token/cost breakdowns from [tracing](02_Observability_And_Tracing.md) first.
- ⚠️ **Caching the wrong things.** Caching user-specific, personalized, or time-sensitive answers returns stale/wrong results. Scope cache keys (per-user, per-tenant) and set TTLs.
- ⚠️ **Loose semantic-cache threshold.** Too permissive → returns a *different* question's answer. Tune and monitor for false hits.
- ⚠️ **Always using the frontier model.** The 100× price gap means this is usually your biggest waste. Route/cascade easy traffic to small models.
- ⚠️ **Variable content before stable content.** Provider prompt caching only helps if the *prefix* is stable. Put system prompt/few-shot first, user input last.
- ⚠️ **Ignoring output length.** Unbounded, verbose answers burn the most expensive tokens. Cap and request concision.
- ⚠️ **Over-compressing.** Stripping too much context hurts quality. Compress with eval guardrails, not blindly.
- ⚠️ **No cost guardrails.** A bug or abuse can spike spend. Add budget limits/alerts (ties to [agent budget limits](../08_AI_Agents/06_Agent_Safety.md) and [scaling](06_Scaling_And_Reliability.md)).

---

## 7. When to Use / When NOT to Use

| Your cost is in… | Pull this lever |
|------------------|-----------------|
| Repeated identical queries | **exact cache** |
| Paraphrased repeated queries | **semantic cache** |
| Repeated big prompt prefix | **provider prompt caching** |
| Over-powered model use | **routing / cascade** |
| Bloated input context | **prompt compression / better retrieval** |
| Long expensive answers | **output caps / concision** |
| Non-urgent bulk jobs | **Batch API** |

**Don't over-optimize when:** ❌ you're pre-product-market-fit at low volume (ship first, optimize later); ❌ a lever would hurt quality more than it saves; ❌ the spend is already negligible.

> 🔑 **Measure, then attack the biggest line item — usually model choice (routing) and repetition (caching).** Apply caps and compression broadly, but never trade away quality you can't afford to lose; validate with [evals](01_LLM_Evaluation_Frameworks.md).

---

## 8. Exercises 🧪

1. **Find the spend.** From your traces, compute cost split: input vs output tokens, and repeated vs unique queries. Where's the money?
2. **Add caching.** Implement an exact-match cache for a FAQ-style endpoint. Measure the hit rate and cost reduction.
3. **Semantic cache threshold.** Build a semantic cache and sweep the similarity threshold. Find the point where false hits start appearing.
4. **Build a cascade.** Route easy queries to a small model and escalate failures to a frontier model. What fraction stays cheap, and what's the cost cut?
5. **Compress a prompt.** Take a bloated RAG prompt and cut its tokens 40% (trim instructions, fewer/better chunks). Verify quality holds via an eval.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Prompt caching](https://platform.openai.com/docs/guides/prompt-caching) (free) & [Batch API](https://platform.openai.com/docs/guides/batch) — provider-side savings.
- 🔗 [Anthropic — Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) (free) — cache stable prefixes.
- 🔗 [LLMLingua (Microsoft)](https://github.com/microsoft/LLMLingua) (free) — prompt compression for fewer tokens.
- 🔗 [GPTCache](https://github.com/zilliztech/GPTCache) (free, OSS) — semantic caching for LLM apps.

---

➡️ **Next:** [05 · Security — OWASP LLM Top 10](05_Security_OWASP_LLM.md) — production isn't just cheap and fast, it must be safe: the OWASP LLM Top 10, PII handling, and data governance.
