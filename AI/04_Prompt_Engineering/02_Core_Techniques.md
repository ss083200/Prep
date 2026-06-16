# 02 · Core Techniques

> **Goal**: Master the four foundational, named prompting patterns every GenAI engineer must know cold — **zero-shot, few-shot, chain-of-thought (CoT), and self-consistency** — including when each helps, why it works, and how to apply it in code.
> **Prerequisites**: [Prompting Fundamentals](01_Prompting_Fundamentals.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

There are a handful of reusable "moves" that dramatically improve LLM answers. Think of them as **named recipes** — once you know them, you'll recognize and reach for them constantly.

> 🧒 **Everyday analogy — teaching someone a new task.**
> - **Zero-shot** = just *tell* them what to do ("sort these emails into spam/not-spam"). Works if the task is familiar.
> - **Few-shot** = *show them a few worked examples* first ("here are 3 emails I already sorted — now you do the rest"). They copy the pattern.
> - **Chain-of-thought** = ask them to *think out loud, step by step*, instead of blurting an answer. People (and models) make fewer mistakes when they show their work.
> - **Self-consistency** = ask *several* people the same hard question and take the **majority answer**. Reduces the chance of one unlucky wrong guess.

That's the whole module in four sentences. The rest is detail, code, and knowing *when* to use each.

> 💡 **Punchline:** These four techniques are your everyday toolkit. Zero-shot for easy tasks, few-shot to lock in a format/pattern, CoT for reasoning, self-consistency when correctness really matters.

---

## 1. Why This Matters

These patterns are the **named vocabulary** of prompt engineering. They appear in every paper, framework, and production system. Knowing them means you can:

- 🎯 **Pick the right tool fast** instead of randomly tweaking words.
- 📈 **Boost accuracy measurably** — CoT alone can turn a model that fails grade-school math into one that passes.
- 💬 **Communicate with other engineers** ("let's add a few-shot example" is precise and shared).
- 🧱 **Build on them** — advanced patterns ([note 03](03_Advanced_Patterns.md)) and agents are combinations of these primitives.

> 🔑 **80% of practical prompt improvements come from correctly applying these four techniques.** Learn them deeply before chasing exotic tricks.

---

## 2. Zero-Shot Prompting

**Definition:** ask the model to do a task with **no examples** — just an instruction. The model relies entirely on knowledge from pretraining.

```python
prompt = "Classify the sentiment of this review as Positive, Negative, or Neutral:\n" \
         "'The battery lasts forever but the screen is dim.'"
# → "Neutral" (mixed signals)
```

- ✅ **Use when:** the task is common/well-understood (translation, summarization, simple classification), and the model clearly "gets it."
- ⚠️ **Fails when:** the task is niche, the output format is specific, or the model guesses wrong about what you want.

> 💡 Always **try zero-shot first** — it's the cheapest (fewest tokens). Only add examples if it underperforms.

---

## 3. Few-Shot Prompting

**Definition:** include a few **input→output examples** ("shots") in the prompt before the real input. The model infers the pattern and continues it. This is **in-context learning** — the model "learns" from examples *without any weight updates*.

```text
Classify sentiment as Positive / Negative / Neutral.

Review: "Best purchase I've made all year!"   → Positive
Review: "It broke after two days."             → Negative
Review: "It's fine, does the job."             → Neutral
Review: "The battery lasts forever but the screen is dim."   →
```

The model continues with `Neutral`, matching your exact label set and format.

```mermaid
graph LR
    E["2-5 examples<br/>(input → output)"] --> M["Model infers the pattern"]
    M --> N["Applies it to new input"]
```

**Why it works:** examples do three jobs at once — they (1) clarify the *task*, (2) pin down the exact *output format/labels*, and (3) demonstrate edge-case handling. It makes "produce output that looks like these" the most probable continuation.

**Practical tips:**
- **2–5 examples** is usually the sweet spot; more rarely helps and costs tokens.
- **Cover the variety** you expect (include a tricky/edge case, not just easy ones).
- **Keep format identical** across examples — the model copies formatting precisely.
- **Order can matter** — for classification, avoid putting all of one class together; mix them. Models can be biased toward the *last* example's label (recency).

- ✅ **Use when:** you need a **specific output format**, a custom label set, or the task is ambiguous zero-shot.
- ⚠️ **Cost:** examples consume context tokens on every call. For high volume, consider [fine-tuning](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md) instead.

---

## 4. Chain-of-Thought (CoT) Prompting

**Definition:** prompt the model to **reason step-by-step before answering** rather than jumping straight to the conclusion. This dramatically improves performance on **multi-step** problems (math, logic, planning).

### Zero-shot CoT (the famous one-liner)

Just append **"Let's think step by step."**

```text
Q: A shop had 23 apples. They sold 17 and bought 12 more. How many now?
A: Let's think step by step.
   - Start: 23 apples
   - Sold 17: 23 - 17 = 6
   - Bought 12: 6 + 12 = 18
   The answer is 18.
```

Without the magic phrase, models often blurt a wrong number. With it, they lay out intermediate steps — and each correct step makes the final answer more likely correct.

### Few-shot CoT

Provide examples whose answers **include the reasoning**, not just the final result. The model imitates the reasoning style.

```mermaid
graph LR
    Q[Hard question] --> R["Generate reasoning steps"]
    R --> A["Final answer (grounded in steps)"]
    Q -.->|without CoT| W["Guess (often wrong)"]
```

**Why it works:** the model has a fixed amount of "compute per token." Forcing it to **write out intermediate steps** gives it more tokens — more "thinking room" — to work through the problem, and each step conditions the next. It externalizes a scratchpad.

> ⚠️ **Modern caveat:** newer **reasoning models** (OpenAI o-series, DeepSeek-R1, Claude with extended thinking) do CoT *internally* and are often *hurt* by you forcing extra "think step by step" instructions. For those, ask directly. For standard models (gpt-4o, Claude Sonnet, Llama), CoT still helps a lot. Know which you're using.

- ✅ **Use when:** arithmetic, logic, multi-step reasoning, planning, "why" questions.
- ❌ **Skip when:** simple lookups/classification (wastes tokens), or when using a dedicated reasoning model.
- 💡 If you only need the final answer (not the reasoning) in production, let it reason then ask it to put the final answer in a tagged form (e.g., `Answer: X`) you can parse.

---

## 5. Self-Consistency

**Definition:** run **CoT multiple times** with temperature > 0 (so reasoning paths differ), then take the **majority-vote answer**. Trades extra compute for higher accuracy on hard problems.

```mermaid
graph TD
    Q[Question + CoT] --> P1["Path 1 → 18"]
    Q --> P2["Path 2 → 18"]
    Q --> P3["Path 3 → 16"]
    Q --> P4["Path 4 → 18"]
    P1 --> V["Majority vote → 18 ✅"]
    P2 --> V["Majority vote → 18 ✅"]
    P3 --> V["Majority vote → 18 ✅"]
    P4 --> V["Majority vote → 18 ✅"]
```

```python
from collections import Counter

def self_consistent_answer(client, prompt, n=5):
    answers = []
    for _ in range(n):
        r = client.chat.completions.create(
            model="gpt-4o-mini", temperature=0.8,   # variety across runs
            messages=[{"role": "user", "content": prompt + "\nReason step by step, "
                       "then end with 'Answer: <value>'."}],
        )
        text = r.choices[0].message.content
        answers.append(text.split("Answer:")[-1].strip())
    return Counter(answers).most_common(1)[0][0]
```

**Why it works:** a single reasoning chain can take a wrong turn. Different chains make *different* mistakes, but the *correct* answer tends to be the most common across many tries. Voting cancels out random errors.

- ✅ **Use when:** correctness is critical and a single CoT is unreliable (hard math, tricky logic).
- ⚠️ **Cost:** N× the calls/latency/$$. Reserve for high-value, error-sensitive tasks.

---

## 6. Quick Comparison & Decision Guide

| Technique | Adds | Best for | Cost |
|-----------|------|----------|------|
| **Zero-shot** | nothing | common, clear tasks | 💲 lowest |
| **Few-shot** | examples | specific format / label set / ambiguous tasks | 💲💲 (token cost per call) |
| **Chain-of-thought** | "think step by step" | multi-step reasoning, math, logic | 💲💲 (longer output) |
| **Self-consistency** | N× CoT + vote | high-stakes correctness | 💲💲💲💲 (N× calls) |

```mermaid
graph TD
    S{Task type?} -->|simple/common| Z[Zero-shot]
    S -->|needs exact format| F[Few-shot]
    S -->|multi-step reasoning| C[Chain-of-thought]
    C -->|must be very accurate| SC[+ Self-consistency]
```

> 🔑 **They stack.** Real prompts often combine them: *few-shot examples that each contain chain-of-thought reasoning*, optionally run with self-consistency. Start simple, add only what measurably helps.

---

## 7. Common Pitfalls

- ⚠️ **Few-shot examples with inconsistent formatting.** The model copies your inconsistency. Keep them uniform.
- ⚠️ **Biased example distribution.** All-positive examples bias the model toward "Positive." Balance and shuffle.
- ⚠️ **Forcing CoT on reasoning models.** Hurts o-series / R1 / extended-thinking models. Ask directly instead.
- ⚠️ **Using CoT but parsing the whole output as the answer.** Tag the final answer (`Answer: ...`) so you can extract it.
- ⚠️ **Self-consistency at temperature 0.** Identical runs = no diversity = pointless. Use temperature > 0.
- ⚠️ **Too many few-shot examples.** Diminishing returns and wasted tokens/latency; 2–5 is usually enough.

---

## 8. When to Use / When NOT to Use

**Use these techniques when:** ✅ a plain instruction underperforms; ✅ you need consistent format (few-shot); ✅ the task requires reasoning (CoT); ✅ correctness is high-stakes (self-consistency).

**Reconsider when:**
- ❌ You're sending the *same* large few-shot block on millions of calls — [fine-tune](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md) to bake the pattern in and save tokens.
- ❌ Latency/cost is critical and self-consistency's N× calls aren't justified.
- ❌ The model is a dedicated reasoner — let it do its own thinking.

---

## 9. Exercises 🧪

1. **Zero vs. few-shot format lock.** Ask a model to classify 5 reviews zero-shot, then with 3 examples using labels `POS/NEG/NEU`. Confirm few-shot makes it use *your exact* labels.
2. **CoT rescue.** Find a word problem the model gets wrong with a direct ask. Add "Let's think step by step." Does it now get it right? Show both transcripts.
3. **Recency bias.** Build a few-shot classifier where the last 3 examples are all "Negative." Feed a clearly Positive input. Does the model lean Negative? Fix by shuffling.
4. **Self-consistency gain.** Take a hard reasoning question. Run single-CoT 10× and record accuracy. Then run self-consistency (n=5, majority vote) 10× and compare.
5. **Stacking.** Write a prompt that uses *few-shot CoT* (2 examples, each with reasoning) for a multi-step task. Compare to plain few-shot (answers only).

---

## 10. Resources 🔗

- 🔗 [Chain-of-Thought Prompting (Wei et al., 2022)](https://arxiv.org/abs/2201.11903) (free) — the paper that started CoT.
- 🔗 [Self-Consistency (Wang et al., 2022)](https://arxiv.org/abs/2203.11171) (free) — majority-vote over reasoning paths.
- 🔗 [Prompting Guide — Techniques](https://www.promptingguide.ai/techniques) (free) — clear write-ups of each pattern with examples.
- 🔗 [OpenAI Cookbook](https://cookbook.openai.com/) (free) — runnable recipes applying these techniques.

---

➡️ **Next:** [03 · Advanced Patterns](03_Advanced_Patterns.md) — ReAct, tree-of-thought, prompt chaining, and meta-prompting: combining the primitives into powerful workflows.
