# 05 · Model Selection Strategy

> **Goal**: Build a practical decision framework for choosing the right model for each task — frontier vs. small, GPT vs. Claude vs. open, general vs. reasoning vs. fine-tuned — balancing quality, cost, latency, privacy, and context needs. Includes routing and evaluation patterns.
> **Prerequisites**: [OpenAI API Mastery](01_OpenAI_API_Mastery.md), [Anthropic Claude API](02_Anthropic_Claude_API.md), [Open Source & Local Models](03_Open_Source_And_Local_Models.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

There are dozens of models. Bigger/smarter ones cost more and are slower; smaller ones are cheap and fast but less capable. Picking the right one for each job is an **engineering trade-off**, not a quest for "the best model."

> 🧒 **Everyday analogy — picking the right vehicle.**
> You don't take a Formula-1 car to buy groceries, and you don't move house in a bicycle. A scooter is perfect for a quick errand; a truck for heavy loads. Models are the same: use a **small fast model** for easy, high-volume tasks (classify this email), and a **big powerful model** only for the hard stuff (reason through this tricky problem). Matching the vehicle to the trip saves time and money.

The pro move in production: **don't use one model for everything.** Route easy tasks to cheap models and hard tasks to expensive ones. This "model routing" can cut costs dramatically while keeping quality where it matters.

> 💡 **Punchline:** Match model power to task difficulty. Start cheap, measure on *your* data, escalate only when quality demands it. The "best" model is the cheapest one that reliably does *your* job.

---

## 1. Why This Matters

- 💰 **Cost:** frontier models can be 10–50× the price of small ones. Using a sledgehammer for every task burns money fast at scale.
- ⚡ **Latency:** bigger models are slower. Real-time UX may need a faster, smaller model.
- 🎯 **Quality:** too-small a model on a hard task = wrong answers, hallucinations, failures.
- 🔐 **Privacy:** some data must stay on local/self-hosted models regardless of quality.
- 🧩 **Context:** some tasks need huge context windows; not all models offer them.

> 🔑 **Model selection is one of the highest-leverage decisions in a GenAI system** — it sets your cost curve, latency, and quality ceiling simultaneously.

---

## 2. The Core Concept — The Selection Dimensions

Evaluate every task against these axes, then pick the cheapest/fastest model that clears the bar:

```mermaid
graph TD
    T[A task] --> Q[Quality needed?]
    T --> L[Latency budget?]
    T --> C["Cost per call × volume?"]
    T --> P[Privacy constraints?]
    T --> X[Context length needed?]
    T --> S[Special needs: vision? tools? reasoning?]
    Q --> M[Choose the cheapest model that clears every bar]
    L --> M
    C --> M
    P --> M
    X --> M
    S --> M
```

| Dimension | Question | Pushes you toward... |
|-----------|----------|----------------------|
| **Quality** | How costly is a wrong answer? | frontier / reasoning models |
| **Latency** | Is a human waiting? real-time? | small/fast models, streaming |
| **Cost × Volume** | Millions of calls? | small or self-hosted models |
| **Privacy** | Can data leave your infra? | local/self-hosted |
| **Context** | Huge documents? | long-context models |
| **Capabilities** | Vision? tools? structured output? | models that support them |

---

## 3. How It Works — The Model Tiers (2026 mental map)

Models cluster into tiers. Exact names change fast; the **categories** are stable.

| Tier | Examples (illustrative) | Use for |
|------|------------------------|---------|
| **Frontier (flagship)** | GPT-4o/5-class, Claude Opus, Gemini Ultra | hardest tasks, top quality, complex reasoning |
| **Balanced (workhorse)** | GPT-4o-mini, Claude Sonnet, Gemini Flash | most production tasks — the sweet spot |
| **Small/fast** | Llama-8B, Gemma, Ministral, Haiku | high-volume, simple, latency-critical |
| **Reasoning** | o-series, Claude extended thinking, DeepSeek-R1 | math, logic, planning, hard multi-step |
| **Open/self-hosted** | Llama, Mistral, Qwen, Gemma | privacy, cost-at-scale, control |
| **Fine-tuned** | your own tuned small model | a narrow, repeated task done your way |

```mermaid
graph LR
    E[Easy/high-volume] --> SM[Small/fast model]
    MED[Typical task] --> WK[Balanced workhorse]
    HARD[Hard reasoning] --> FR[Frontier / reasoning]
```

> 💡 **Start at the *balanced* tier** (e.g., gpt-4o-mini / Claude Sonnet) for most work. Drop to small/fast for easy bulk tasks; escalate to frontier/reasoning only for the genuinely hard ones. Most teams over-use flagship models out of habit.

---

## 4. The Decision Framework (step by step)

1. **Define the task and a success bar.** What does "good enough" mean? Write 10–50 test cases with expected outputs.
2. **Apply hard constraints first.** Privacy (→ local), context length, required capabilities (vision/tools). These *eliminate* options.
3. **Start cheap.** Try a small/balanced model. Measure quality on your test set.
4. **Escalate only if it fails.** Move up a tier; re-measure. Stop at the first model that clears the bar.
5. **Consider routing.** If 90% of tasks are easy and 10% hard, route: cheap model by default, escalate hard cases.
6. **Re-evaluate periodically.** New models ship monthly; prices drop. Today's frontier task may be tomorrow's small-model task.

> 🔑 **"Cheapest model that reliably passes your eval" is the answer — not the top of any leaderboard.** Leaderboards measure *general* ability; you care about *your* task.

---

## 5. Code Example — Model Routing & Cascade

**Routing:** classify difficulty, then dispatch. **Cascade:** try cheap first, escalate if low-confidence.

```python
from openai import OpenAI
client = OpenAI()

CHEAP, STRONG = "gpt-4o-mini", "gpt-4o"

def is_hard(task: str) -> bool:
    # A tiny, cheap classifier call (or a heuristic) decides difficulty.
    r = client.chat.completions.create(
        model=CHEAP, temperature=0, max_tokens=1,
        messages=[{"role": "system", "content":
                   "Reply 'Y' if this needs deep multi-step reasoning, else 'N'."},
                  {"role": "user", "content": task}])
    return r.choices[0].message.content.strip().upper().startswith("Y")

def route(task: str) -> str:
    model = STRONG if is_hard(task) else CHEAP        # send hard tasks to STRONG
    r = client.chat.completions.create(
        model=model, messages=[{"role": "user", "content": task}])
    return r.choices[0].message.content

# Cascade alternative: answer with CHEAP, and only re-ask STRONG if the cheap
# model signals uncertainty (e.g., asks for clarification or low self-rated confidence).
```

> 💡 Frameworks/services (LiteLLM, OpenRouter, RouteLLM, provider routers) productize this — unified API, automatic fallback, and cost-aware routing across providers. Worth adopting once you have multiple models in play.

---

## 6. Common Pitfalls

- ⚠️ **Defaulting to the flagship for everything.** The most common money leak. Most tasks run fine on a balanced/small model.
- ⚠️ **Choosing by leaderboard, not your task.** General benchmarks ≠ your workload. Build a small eval set and test.
- ⚠️ **Ignoring latency until production.** A model that's 2% better but 3× slower can ruin real-time UX.
- ⚠️ **Forgetting privacy is a hard gate.** No quality justifies sending regulated data to a disallowed provider.
- ⚠️ **Over-using reasoning models.** They're slower/pricier and can *hurt* simple tasks. Reserve for genuinely hard reasoning.
- ⚠️ **No re-evaluation cadence.** Pinning a model forever means missing big price/quality improvements. Recheck quarterly.
- ⚠️ **Skipping fine-tuning consideration.** For a narrow, very high-volume task, a fine-tuned small model can beat a prompted big one on cost *and* quality ([Module 10](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md)).

---

## 7. Quick Decision Guide

| Your situation | Reach for... |
|----------------|--------------|
| Simple, high-volume (classify/extract/route) | small/fast model (mini/Haiku/local 8B) |
| Most general production tasks | balanced workhorse (4o-mini / Sonnet) |
| Hard reasoning/math/planning | reasoning model (o-series / extended thinking) |
| Sensitive data, can't leave infra | self-hosted open model |
| Huge documents | long-context model |
| One narrow task at massive scale | fine-tuned small model |
| Need vision/tools | a model that natively supports them |
| Maximum quality, cost no object | frontier flagship |

> 💡 **Combine techniques first.** Often a *cheaper* model + good [prompting](../04_Prompt_Engineering/01_Prompting_Fundamentals.md)/[RAG](../07_RAG/01_RAG_Architecture.md) beats a *bigger* model used lazily — and costs less.

---

## 8. Exercises 🧪

1. **Build a mini-eval.** Pick a real task. Write 20 input→expected cases. You'll reuse this for every model decision.
2. **Tier comparison.** Run your eval on a small, a balanced, and a frontier model. Record accuracy, latency, and cost per call. Plot quality vs. cost.
3. **Find the floor.** Identify the *cheapest* model that still passes your bar. That's your default. Quantify the savings vs. the flagship.
4. **Implement routing.** Build the §5 router. On a mixed batch (80% easy, 20% hard), compare total cost/quality vs. always-flagship and always-cheap.
5. **Reasoning vs. not.** Take 5 hard logic problems. Compare a balanced model vs. a reasoning model on accuracy, latency, and cost. When is the reasoning model worth it?

---

## 9. Resources 🔗

- 🔗 [Artificial Analysis](https://artificialanalysis.ai/) (free) — side-by-side model quality, speed, and price comparisons.
- 🔗 [LMArena (Chatbot Arena) Leaderboard](https://lmarena.ai/) (free) — human-preference rankings across models.
- 🔗 [OpenRouter Models](https://openrouter.ai/models) (free to browse) — one API over many providers with live pricing; great for routing.
- 🔗 [LiteLLM Docs](https://docs.litellm.ai/) (free) — unified interface, fallback, and cost tracking across 100+ models.

---

➡️ **Next:** [06 · Cost, Rate Limits & Caching](06_Cost_Rate_Limits_Caching.md) — the token-economics and engineering tricks (caching, batching, fallbacks) that keep your bill and latency under control.
