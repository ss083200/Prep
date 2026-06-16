# 01 · When to Fine-Tune

> **Goal**: Build a clear decision framework for the most misunderstood question in applied GenAI: *should I fine-tune at all?* You'll learn what fine-tuning **is** and **isn't**, why it's usually the *last* tool to reach for (after prompting and RAG), the specific problems it actually solves, and a concrete decision tree so you never waste weeks training a model when a better prompt would have done.
> **Prerequisites**: [Prompt Engineering](../04_Prompt_Engineering/01_Prompting_Fundamentals.md), [RAG Architecture](../07_RAG/01_RAG_Architecture.md), [ML Fundamentals](../01_ML_Fundamentals/01_What_Is_Machine_Learning.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A pretrained LLM already "knows" an enormous amount. There are three ways to make it do *your* task better: tell it what you want (**prompting**), give it the right documents at the time you ask (**RAG**), or actually **retrain its internal weights** on examples of your task (**fine-tuning**). Fine-tuning sounds the most powerful, so beginners reach for it first — but it's the most expensive, the slowest, and it solves a *narrower* problem than people think. Most of the time, a better prompt or RAG wins.

> 🧒 **Everyday analogy — teaching a new employee.**
> - **Prompting** = giving clear instructions for a task ("format the report like this"). Instant, cheap, change anytime.
> - **RAG** = handing them the reference binder to consult while they work. They get facts they didn't have.
> - **Fine-tuning** = sending them to a months-long training course so a *skill* becomes second nature. Powerful for changing *how* they work, but slow, costly, and you can't un-teach it easily.

> 💡 **Punchline:** Fine-tuning changes **behavior and style** (the *how*), not **knowledge** (the *what*). For new facts, use RAG. For new instructions, use prompting. Fine-tune only when you need consistent *form/skill* that prompting can't reliably produce — and you have the data to teach it.

---

## 1. Why This Matters

- 💸 **Fine-tuning is expensive in every dimension** — data labeling, GPU compute, expertise, and ongoing maintenance (re-tune when the base model updates). Reaching for it prematurely burns weeks.
- 🧭 **The wrong tool fails silently.** Trying to inject *facts* via fine-tuning produces a model that *sounds* confident but hallucinates — because fine-tuning teaches *patterns*, not a reliable fact store.
- 🪜 **There's a correct order.** Prompting → RAG → fine-tuning is a ladder of increasing cost and effort. Climb only as high as you must.
- 🎯 **When it's right, nothing else works as well.** For consistent output format, a specialized tone/style, or distilling a big model into a cheap small one, fine-tuning is unmatched.

> 🔑 **The single most valuable skill here is knowing when *not* to fine-tune.** Most "we need to fine-tune" instincts are better solved by prompting or RAG.

---

## 2. The Core Concept — Knowledge vs Behavior

The key mental model: separate **what a model knows** from **how it behaves**.

```text
KNOWLEDGE (the "what")            BEHAVIOR / SKILL (the "how")
──────────────────────            ────────────────────────────
facts, data, documents            format, tone, structure
changes often                     style, task-specific patterns
→ best handled by RAG             → best handled by fine-tuning
(retrieve at query time)          (bake into weights via training)
```

| You want… | Reach for | Why |
|-----------|-----------|-----|
| The model to know your latest docs/data | **RAG** | facts change; retrieval stays current, cites sources |
| The model to follow a one-off instruction | **Prompting** | instant, free, editable |
| The model to *always* output a rigid format/tone | **Fine-tuning** | bakes the pattern in so you don't re-specify it |
| A cheap small model to mimic a big one | **Fine-tuning (distillation)** | trains the small model on the big one's outputs |

> ⚠️ **The classic mistake:** "Our model doesn't know our product, let's fine-tune it on our docs." Fine-tuning on documents teaches *style*, not reliable recall — it will still hallucinate facts. Use **RAG** for product knowledge.

> 🔑 **Fine-tuning is for behavior; RAG is for knowledge.** Mixing these up is the #1 cause of wasted fine-tuning projects.

---

## 3. How It Works — The Three-Rung Ladder

Always climb in order; only go up a rung when the one below genuinely can't meet your need.

```mermaid
graph TD
    A[Need better model behavior] --> B[Rung 1: Prompt engineering<br/>instructions, few-shot, structure]
    B -->|not enough?| C[Rung 2: RAG<br/>inject relevant knowledge]
    C -->|still not enough?| D[Rung 3: Fine-tuning<br/>retrain weights on examples]
    B -->|enough| E["✅ Done - cheapest"]
    C -->|enough| E
    D --> E
```

- **Rung 1 — Prompting.** Try better instructions, few-shot examples, structured output, chain-of-thought. Solves a *huge* fraction of "the model isn't doing X" problems. Cost: minutes.
- **Rung 2 — RAG.** If the gap is *missing knowledge*, give it the documents. Cost: days.
- **Rung 3 — Fine-tuning.** If the gap is *consistent behavior/skill* that prompting can't reliably produce, train on examples. Cost: weeks + ongoing.

> 💡 **Each rung is ~10× more effort than the last.** The discipline is to *exhaust the cheaper rung* before climbing. Often few-shot prompting alone closes the gap you thought needed fine-tuning.

---

## 4. The Mechanism — What Fine-Tuning Actually Does (and Its Costs)

Fine-tuning continues the model's training on **your** dataset of input→output examples, nudging its weights so your desired patterns become more likely. (The *methods* — full FT, LoRA, QLoRA — are [Note 02](02_Fine_Tuning_Methods.md).)

What it **does well**:
- ✅ **Consistent format/structure** — always emit valid JSON in your schema, a specific report layout, etc.
- ✅ **Tone & style** — a brand voice, a terse legal style, a particular persona, reliably.
- ✅ **Narrow specialized tasks** — classification, extraction, or a domain task where you have many examples.
- ✅ **Distillation / cost reduction** — teach a small cheap model to imitate a large expensive one for your task → lower latency & cost.
- ✅ **Shorter prompts** — bake instructions into weights so you stop paying for a giant system prompt every call.

What it **does badly / costs**:
- ❌ **Adding factual knowledge reliably** — it learns patterns, not a queryable fact store; still hallucinates. (Use RAG.)
- ❌ **Keeping facts current** — weights are frozen at training time; new facts mean re-tuning. (RAG updates instantly.)
- ⚠️ **Catastrophic forgetting** — over-tuning can degrade general abilities ([Note 04](04_Evaluation_After_FT.md)).
- ⚠️ **Maintenance treadmill** — base model upgrades, data drift → repeat the whole pipeline.
- ⚠️ **Upfront cost** — quality labeled data (hundreds–thousands of examples), GPU compute, and eval infrastructure.

$$\text{Fine-tune if: } \underbrace{(\text{value of better behavior})}_{\text{benefit}} > \underbrace{(\text{data + compute + maintenance})}_{\text{cost}} \;\text{AND}\; \text{prompting/RAG already tried}$$

> 🔑 **Fine-tuning shines for *form and skill at scale*; it's the wrong tool for *facts and freshness*.** And it's only worth it once the cheaper rungs are genuinely exhausted.

---

## 5. Decision Tree — Should You Fine-Tune?

```mermaid
graph TD
    A[Model output not good enough] --> B{Is the gap missing FACTS/knowledge?}
    B -->|yes| C["Use RAG - not fine-tuning"]
    B -->|no| D{Tried strong prompting<br/>+ few-shot examples?}
    D -->|no| E["Do that first - cheapest"]
    D -->|yes, still failing| F{Is it about consistent<br/>FORMAT / STYLE / SKILL?}
    F -->|no| G[Reconsider: maybe a different<br/>model or better prompt]
    F -->|yes| H{"Do you have 100s-1000s of<br/>quality input-output examples?"}
    H -->|no| I[Gather/synthesize data first<br/>see Note 03]
    H -->|yes| J{Worth the compute +<br/>ongoing maintenance?}
    J -->|yes| K["✅ Fine-tune - likely LoRA/QLoRA"]
    J -->|no| L[Stick with prompting + RAG]
```

**Concrete "yes, fine-tune" cases:** rigid structured output a prompt can't guarantee; a distinct brand voice across thousands of calls; distilling GPT-4-class quality into a small self-hosted model; a narrow classification/extraction task with abundant labeled data; cutting a massive few-shot prompt down to save tokens at scale.

**Concrete "no, don't" cases:** "teach it our docs/product" (→ RAG); "make it follow this one instruction" (→ prompt); you have <100 examples; facts change weekly; you haven't seriously tried few-shot prompting yet.

> 💡 **Combine, don't choose.** The strongest systems often **fine-tune for behavior AND use RAG for knowledge** together — e.g., a fine-tuned model that always answers in your format, fed fresh facts via retrieval.

---

## 6. Common Pitfalls

- ⚠️ **Fine-tuning to add knowledge.** The cardinal error. Produces confident hallucinations. Use RAG for facts.
- ⚠️ **Skipping the cheaper rungs.** Jumping to fine-tuning before exhausting prompting/RAG wastes weeks for a result a few-shot prompt may match.
- ⚠️ **Underestimating maintenance.** A fine-tune isn't done at deploy — base-model updates and data drift force re-tuning. Budget for it.
- ⚠️ **Too little / low-quality data.** Fine-tuning amplifies whatever's in your data, including its biases and errors. Quality > quantity ([Note 03](03_Data_Preparation.md)).
- ⚠️ **No eval plan.** Without a held-out benchmark you can't tell if the tune helped or caused [regressions/forgetting](04_Evaluation_After_FT.md).
- ⚠️ **Ignoring cost of ownership.** Self-hosting a fine-tuned model means GPUs, serving, and ops — sometimes a prompted API call is cheaper end-to-end.

---

## 7. When to Use / When NOT to Use

| Situation | Best tool |
|-----------|-----------|
| New/changing facts, need citations | **RAG** |
| One-off or evolving instructions | **Prompting** |
| Consistent format/tone at scale | **Fine-tuning** |
| Narrow task, lots of labeled data | **Fine-tuning** |
| Make a small model act like a big one | **Fine-tuning (distillation)** |
| Both fresh facts *and* fixed format | **Fine-tuning + RAG together** |

**Don't fine-tune when:** ❌ the real need is knowledge → RAG; ❌ you haven't tried serious prompting; ❌ you lack ~hundreds of quality examples; ❌ facts change faster than you can re-tune; ❌ the cost of data+compute+maintenance exceeds the benefit.

> 🔑 **Default to prompting, add RAG for knowledge, and fine-tune only for behavior you can't otherwise get — ideally combined with RAG, not instead of it.**

---

## 8. Exercises 🧪

1. **Classify the need.** For each: (a) "answer questions about our 2026 pricing," (b) "always reply as valid JSON in our schema," (c) "use a friendly British tone," (d) "know our internal API docs" — pick prompting / RAG / fine-tuning and justify.
2. **Ladder a real problem.** Take a task your current LLM does poorly. Write what you'd try at Rung 1, then 2, then 3. Could a few-shot prompt fix it?
3. **Cost estimate.** For a hypothetical fine-tune, list every cost: data labeling, compute, eval, and re-tuning when the base model updates. Compare to a prompt+RAG approach.
4. **Combine.** Design a customer-support bot that *fine-tunes* for format/tone and *retrieves* for product facts. Sketch the data flow.
5. **Spot the trap.** Find an online tutorial that says "fine-tune on your documents to add knowledge." Explain why that's misleading and what they should do instead.

---

## 9. Resources 🔗

- 🔗 [OpenAI — When to use fine-tuning](https://platform.openai.com/docs/guides/fine-tuning/when-to-use-fine-tuning) (free) — official guidance, "try prompting first."
- 🔗 [Anthropic — Fine-tuning vs other approaches](https://docs.anthropic.com/en/docs/build-with-claude/fine-tuning) (free) — when it helps.
- 🔗 [Hugging Face — RAG vs Fine-tuning](https://huggingface.co/blog) (free) — practical comparisons.
- 🔗 [RAG vs Fine-tuning (paper, Balaguer et al. 2024)](https://arxiv.org/abs/2401.08406) (free) — empirical study of both on the same task.

---

➡️ **Next:** [02 · Fine-Tuning Methods](02_Fine_Tuning_Methods.md) — once you've decided to fine-tune, *how*: full fine-tuning vs the parameter-efficient methods (LoRA, QLoRA) that make it affordable.
