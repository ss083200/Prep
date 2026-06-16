# 04 · Evaluation After Fine-Tuning

> **Goal**: Learn how to know whether your fine-tune actually *helped* — and didn't secretly break things. You'll learn to measure task improvement on a held-out test set, detect **catastrophic forgetting** (losing general abilities), guard against **benchmark regression**, and run **A/B tests** before trusting a fine-tuned model in production. Training is easy; *proving it worked* is the discipline that separates real wins from confident illusions.
> **Prerequisites**: [Data Preparation](03_Data_Preparation.md), [Fine-Tuning Methods](02_Fine_Tuning_Methods.md), [ML Fundamentals: Overfitting](../01_ML_Fundamentals/04_Overfitting_And_Evaluation.md).
> **Time**: ~40 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

You fine-tuned a model and it does your task better. 🎉 But did it get *worse* at everything else? Fine-tuning is a trade-off: by pushing the model hard toward your task, you can accidentally erode the broad competence it came with — like a doctor who specializes so narrowly they forget general medicine. The training loss going down tells you the model *memorized your examples*; it does **not** tell you the model is actually better, or that it's still good at the things you didn't train on. You need to *measure* — on data the model never saw, and across abilities you care about keeping.

> 🧒 **Everyday analogy — cramming for one exam.**
> A student crams intensely for a chemistry test and aces it. But did the cramming crowd out their math skills? And did they truly *learn* chemistry, or just memorize the practice questions (which they'd fail to apply to new ones)? To know, you give them a **fresh** chemistry test (not the practice set) *and* re-check their math. Evaluating a fine-tune is exactly this double check.

> 💡 **Punchline:** Low training loss ≠ a good model. Evaluate on a **held-out test set** (did the task improve?) *and* a **general benchmark** (did anything else break? — *catastrophic forgetting*), then **A/B test** before shipping. Measure what you trained for *and* what you might have lost.

---

## 1. Why This Matters

- 🎭 **Training loss lies.** It only shows the model fitting your examples — possibly by memorizing. It says nothing about generalization or side effects.
- 🧠 **Catastrophic forgetting is real and sneaky.** Aggressive fine-tuning can degrade reasoning, instruction-following, or safety the model previously had — and you won't see it unless you test for it.
- 📉 **Regressions hide.** A fine-tune that nails your task can quietly worsen edge cases, other tasks, or formatting you didn't include in training data.
- 🚦 **Production needs proof.** A better offline number doesn't guarantee a better user experience. A/B testing is how you confirm real-world impact.

> 🔑 **A fine-tune isn't "done" when training finishes — it's done when you've *proven* it improved your task without breaking everything else.**

---

## 2. The Core Concept — Two Questions, Two Evaluations

Every fine-tune evaluation answers two distinct questions:

```text
Q1: Did it get BETTER at the target task?   → evaluate on held-out TEST set
Q2: Did it get WORSE at anything else?       → evaluate on GENERAL benchmarks
                                                (catastrophic forgetting check)
```

| Question | What to measure | Tool |
|----------|-----------------|------|
| **Task improvement** | accuracy/quality on your task, on **unseen** examples | your test split + task metric (or [LLM-as-judge](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md)) |
| **No forgetting** | general ability vs the *base* model | standard benchmarks (MMLU, etc.) or a general probe set |
| **Real-world win** | user/business outcome | **A/B test** in production |

> 💡 **You must compare against the *base model*, not just against zero.** "85% accurate" is meaningless until you know the base model scored 80% (or 88%!). Always measure the **before vs after**.

---

## 3. How It Works — The Evaluation Workflow

```mermaid
graph TD
    A[Fine-tuned model] --> B[Eval on held-out TEST set]
    BASE[Base model] --> B
    B --> C{Task metric improved<br/>vs base?}
    C -->|no| X["Don't ship - revisit data/method"]
    C -->|yes| D[Eval on GENERAL benchmark]
    BASE --> D
    D --> E{General ability<br/>preserved?}
    E -->|dropped| Y["Forgetting - reduce epochs/LR,<br/>mix in general data"]
    E -->|preserved| F[A/B test in production]
    F --> G{Beats base with<br/>real users?}
    G -->|yes| H["✅ Ship"]
    G -->|no| X
```

The golden rules:
- **Held-out test set.** Evaluate on examples the model *never trained on* (your test split from [Note 03](03_Data_Preparation.md)). Evaluating on training data measures memorization, not skill.
- **Always vs the base model.** Run the *same* eval on the base and the fine-tune. Improvement is the *difference*.
- **Both task and general evals.** Task eval answers Q1; a general benchmark (or a fixed probe set of diverse prompts) answers Q2.
- **Then production.** Offline wins are necessary but not sufficient — confirm with A/B.

> 🔑 **Unseen data + base-model baseline + both task and general checks.** Skip any one and you can be fooled.

---

## 4. The Mechanism — Catastrophic Forgetting & A/B Testing

### 4.1 Catastrophic forgetting
When a neural network learns new patterns, the weight updates can overwrite knowledge encoded for *other* tasks — it "forgets" abilities it had. Fine-tuning too hard (too many epochs, too high a learning rate, too narrow a dataset) is the usual cause.

```text
Base model:        good at task + good at general reasoning
Over-fine-tuned:   great at task + WORSE at general reasoning  ← forgetting
```

**Why [LoRA/QLoRA help](02_Fine_Tuning_Methods.md):** because the base weights are *frozen* and only small adapters are trained, the original knowledge is largely preserved — PEFT methods are inherently more forgetting-resistant than full fine-tuning.

**Mitigations:**
- Fewer **epochs**, lower **learning rate** (stop before it over-specializes).
- **PEFT** (LoRA/QLoRA) instead of full fine-tuning.
- **Mix in general data** — include some diverse/general examples alongside task data so general ability is rehearsed.
- **Early stopping** on the validation set (stop when val loss stops improving).

### 4.2 A/B testing (the production proof)
Offline metrics can't capture everything users care about. Route a fraction of real traffic to the fine-tuned model and compare outcomes against the base:

```mermaid
graph LR
    U[Live traffic] --> S{Split}
    S -->|50%| A[Base model]
    S -->|50%| B[Fine-tuned model]
    A --> M[Compare metrics:<br/>quality, satisfaction,<br/>resolution, cost]
    B --> M
    M --> D[Ship the winner]
```

Measure the metric that *matters* (task success rate, user thumbs-up, deflection rate, cost/latency), with enough samples for statistical significance.

> 🔑 **Catastrophic forgetting is the hidden cost of fine-tuning; A/B testing is the only honest proof of real-world benefit.** Use PEFT + gentle training to avoid the former, and live experiments to confirm the latter.

---

## 5. Code Example — Evaluate Fine-Tune vs Base

```python
import json
from openai import OpenAI
oai = OpenAI()

def load_jsonl(path):
    return [json.loads(l) for l in open(path)]

test = load_jsonl("test.jsonl")          # held-out examples the model NEVER trained on

def generate(model, messages):
    return oai.chat.completions.create(
        model=model, messages=messages, temperature=0).choices[0].message.content

# --- 1. TASK eval: score both models on the SAME unseen test set ---
def task_score(model):
    correct = 0
    for ex in test:
        msgs = ex["messages"][:-1]                    # everything except the target
        expected = ex["messages"][-1]["content"].strip()
        got = generate(model, msgs).strip()
        if got == expected:                            # exact-match; use a judge for fuzzy tasks
            correct += 1
    return correct / len(test)

base_task = task_score("gpt-4o-mini")                  # BASELINE
ft_task   = task_score("ft:gpt-4o-mini:org::abc123")  # fine-tuned
print(f"Task accuracy — base: {base_task:.2%}  fine-tuned: {ft_task:.2%}  "
      f"Δ {ft_task - base_task:+.2%}")                 # the DIFFERENCE is what matters

# --- 2. FORGETTING check: run a fixed set of GENERAL prompts on both ---
general_probes = [
    {"q": "What's the capital of France?", "a": "Paris"},
    {"q": "Summarize photosynthesis in one sentence.", "a": None},  # judge manually
    # ... a diverse fixed probe set covering reasoning, general knowledge, formatting ...
]
for p in general_probes:
    b = generate("gpt-4o-mini", [{"role": "user", "content": p["q"]}])
    f = generate("ft:gpt-4o-mini:org::abc123", [{"role": "user", "content": p["q"]}])
    print(f"\nQ: {p['q']}\n  base: {b}\n  ft:   {f}")   # eyeball for regressions/forgetting

# --- 3. If task improved AND general preserved → A/B test in production next ---
```

> 💡 The pattern: **same eval on base and fine-tune**, report the **delta** on the task, and **probe general ability** to catch forgetting. Only after both pass do you risk production traffic (A/B).

---

## 6. Common Pitfalls

- ⚠️ **Trusting training loss.** Falling loss = fitting your examples, not real improvement. Always evaluate on unseen data.
- ⚠️ **Evaluating on training data.** Measures memorization. Use the held-out test split exclusively.
- ⚠️ **No base-model baseline.** A raw score is meaningless without the before/after comparison on the *same* eval.
- ⚠️ **Only testing the target task.** You'll miss catastrophic forgetting. Always run a general probe/benchmark too.
- ⚠️ **Over-training.** Too many epochs/high LR → memorization + forgetting. Use early stopping and PEFT.
- ⚠️ **Skipping production A/B.** Offline wins don't always translate to user wins. Confirm with live traffic before full rollout.
- ⚠️ **Exact-match for open-ended tasks.** For generative tasks, exact-match is too strict — use [LLM-as-judge](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md) or task-appropriate metrics.
- ⚠️ **Tiny test sets.** A handful of examples gives noisy, untrustworthy numbers. Reserve a meaningful test set.

---

## 7. When to Use / When NOT to Use (Eval Strategy)

| Goal | Evaluation |
|------|-----------|
| Did the task improve? | held-out **test set**, vs base, task metric / judge |
| Did general ability survive? | **general benchmark** or fixed probe set, vs base |
| Open-ended/generative output | **LLM-as-judge** or human eval, not exact-match |
| Ready to ship? | production **A/B test** on the metric that matters |
| Used PEFT, low risk of forgetting | still probe generally, but expect it preserved |

**Don't ship a fine-tune when:** ❌ you only looked at training loss; ❌ you evaluated on training data; ❌ there's no base-model comparison; ❌ you didn't check for forgetting; ❌ it hasn't beaten the base with real users.

> 🔑 **Prove improvement (vs base, on unseen data) AND non-regression (general ability), THEN confirm with A/B.** Skipping evaluation is how teams ship fine-tunes that are worse than the model they started with.

---

## 8. Exercises 🧪

1. **Baseline first.** Run the §5 `task_score` on the *base* model before fine-tuning. Without this number, your fine-tune's score is uninterpretable — explain why.
2. **Delta, not absolute.** Compute task accuracy for base and fine-tune. Is the *difference* meaningful given your test-set size?
3. **Forgetting probe.** Build a 15-prompt general probe set (knowledge, reasoning, formatting). Compare base vs fine-tune outputs. Any regressions?
4. **Tune to avoid forgetting.** If you find forgetting, re-train with fewer epochs / lower LR / mixed-in general data. Re-probe. Did it help?
5. **Design an A/B test.** For a support bot, specify the metric, traffic split, sample size, and success criterion you'd use to decide whether to ship the fine-tune.

---

## 9. Resources 🔗

- 🔗 [OpenAI — Evaluating fine-tuned models](https://platform.openai.com/docs/guides/fine-tuning) (free) — eval guidance in the fine-tuning guide.
- 🔗 [Catastrophic forgetting in LLMs (survey/papers)](https://arxiv.org/abs/2308.08747) (free) — what it is and how fine-tuning causes it.
- 🔗 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) (free) — run standard benchmarks (MMLU, etc.) on your model.
- 🔗 [Hugging Face — Evaluate library](https://huggingface.co/docs/evaluate) (free) — metrics for task evaluation.

---

🎉 **You've finished Module 10 · Fine-Tuning Theory!** You can now decide *whether* to fine-tune (behavior, not knowledge — after prompting & RAG), choose the *method* (LoRA/QLoRA over full FT), prepare *data* (quality > quantity, deduped, representative), and *evaluate* honestly (held-out test vs base, forgetting checks, A/B). You understand fine-tuning as an engineering trade-off, not a magic upgrade.

➡️ **Next module:** [11 · LLMOps & Production](../11_LLMOps_And_Production/01_LLM_Evaluation_Frameworks.md) — taking LLM systems to production reliably: evaluation frameworks, observability/tracing, deployment, and operating models at scale.
