# 01 · LLM Evaluation Frameworks

> **Goal**: Learn how to *systematically measure* whether your LLM application is good — and whether changes make it better or worse. You'll learn the evals taxonomy (reference-based vs reference-free, automated vs human), the **LLM-as-judge** pattern that powers modern evaluation, how to build an eval dataset and a CI-style eval suite, and the metrics that matter. This is the foundation of *all* LLMOps: you can't operate what you can't measure.
> **Prerequisites**: [Evaluation After Fine-Tuning](../10_Fine_Tuning_Theory/04_Evaluation_After_FT.md), [RAG Evaluation](../07_RAG/06_RAG_Evaluation.md), [Prompt Engineering](../04_Prompt_Engineering/01_Prompting_Fundamentals.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

In normal software, you write tests: given this input, assert this exact output. LLMs break that model — they're **non-deterministic** (same input, different wording each time) and there's often no single "correct" answer ("summarize this" has infinitely many good summaries). So you can't use `assert output == "expected"`. Instead you need **evals**: a structured way to score *quality* — sometimes against reference answers, often by judging properties like "is it correct? grounded? helpful?" — across a dataset of test cases, so you can tell if version B is better than version A.

> 🧒 **Everyday analogy — grading essays vs grading math.**
> Grading a math test is easy: the answer is 42 or it isn't (like a normal unit test). Grading **essays** is different — there's no single right answer, so a teacher uses a **rubric** ("clear thesis? well-supported? grammatical?") and scores many essays consistently. LLM evaluation is essay-grading: define a rubric, apply it consistently across many examples, and compare scores over time.

> 💡 **Punchline:** Evals = a **test set** + a **scoring method** (exact-match, similarity, or an **LLM-as-judge** applying a rubric) + a **metric** aggregated over the set. Run them like CI: every prompt/model change is scored against the same suite so you catch regressions and prove improvements.

---

## 1. Why This Matters

- 🎲 **LLMs are non-deterministic & open-ended.** Traditional assert-based tests don't work; you need quality scoring, not equality checks.
- 📈 **You can't improve what you can't measure.** Every prompt tweak, model swap, or RAG change needs an objective before/after — or you're guessing ("vibes-based development").
- 🛡️ **Regressions are invisible without evals.** A change that fixes one case often breaks three others. A standing eval suite catches it.
- 🤖 **Manual checking doesn't scale.** Eyeballing 10 outputs is fine; evaluating 1,000 across every release needs automation — hence LLM-as-judge.

> 🔑 **Evaluation is the bedrock of LLMOps.** Observability, deployment, and cost work all assume you can *measure quality*. This note builds that capability.

---

## 2. The Core Concept — The Evals Taxonomy

Two axes organize every evaluation approach:

**Axis 1 — what you compare against:**
```text
REFERENCE-BASED                    REFERENCE-FREE
you have a "correct" answer        no gold answer exists
score = closeness to reference     score = intrinsic properties
e.g., classification, extraction   e.g., summaries, chat, open Q&A
```

**Axis 2 — who/what does the scoring:**
```text
AUTOMATED                          HUMAN
code or an LLM scores              people score
fast, cheap, scalable, CI-able     gold standard, slow, expensive
LLM-as-judge for quality           used to validate the automated judge
```

| Method | Reference? | Scorer | Good for |
|--------|-----------|--------|----------|
| **Exact / regex match** | yes | code | classification, format checks |
| **Similarity** (embedding/ROUGE/BLEU) | yes | code | translation, paraphrase-ish |
| **LLM-as-judge** | optional | LLM | open-ended quality, the workhorse |
| **Human eval** | optional | people | ground truth, judge calibration |

> 💡 **Most real apps are reference-free + open-ended → LLM-as-judge, validated periodically by humans.** Use cheap deterministic checks (format, exact-match) wherever the task allows.

---

## 3. How It Works — Building an Eval Suite

An eval suite mirrors a test suite, adapted for non-determinism:

```mermaid
graph LR
    A[Eval dataset<br/>inputs + optional refs] --> B[Run app on each input]
    B --> C[Score each output<br/>code check / LLM judge]
    C --> D[Aggregate metric<br/>e.g. % passing]
    D --> E[Compare vs baseline /<br/>previous version]
    E --> F{Regression?}
    F -->|yes| G[Block / investigate]
    F -->|no| H[Ship]
```

The pieces:
- **Eval dataset.** A curated set of representative inputs (and reference answers *if* applicable) — including edge cases and past failures. Quality and coverage matter as much as in [fine-tuning data](../10_Fine_Tuning_Theory/03_Data_Preparation.md).
- **Scorers.** A mix: deterministic checks (valid JSON? contains required field? under N tokens?) + LLM-judge scores (correct? grounded? helpful? safe?).
- **Metrics.** Aggregate per-example scores: pass rate, average rubric score, or task metrics (precision/recall for classification).
- **Baseline comparison.** Always score the *current* version too — improvement is the delta (same rule as [Note 10/04](../10_Fine_Tuning_Theory/04_Evaluation_After_FT.md)).
- **Run in CI.** Gate deploys on the eval suite so quality regressions are caught before users see them.

> 🔑 **Treat evals as code:** version the dataset, run on every change, block on regressions. "Vibes" don't scale; a standing suite does.

---

## 4. The Mechanism — LLM-as-Judge

Since most outputs are open-ended, the dominant technique is using a (usually strong) LLM to **score** another model's output against a rubric.

```mermaid
graph LR
    I[input] --> APP[your app] --> O[output]
    O --> J[Judge LLM<br/>+ rubric/criteria]
    CRIT[scoring criteria] --> J
    REF[reference answer<br/>optional] --> J
    J --> S[score + reasoning]
```

Two common modes:
- **Direct scoring** — judge rates one output on a criterion (1–5 or pass/fail): "Is this answer faithful to the context? Score 1–5 with reasoning."
- **Pairwise comparison** — judge picks the better of two outputs (A vs B). More reliable than absolute scores; great for comparing model/prompt versions.

**Why it works:** strong LLMs approximate human judgment well on many criteria, at a fraction of the cost and instantly. But it has **known biases** you must manage:

- ⚠️ **Position bias** — judges favor the first (or a specific) option in pairwise. Mitigate: randomize/swap order, average both orders.
- ⚠️ **Verbosity bias** — judges over-prefer longer answers. Control for length in the rubric.
- ⚠️ **Self-preference** — a model may favor its own outputs. Use a *different*/stronger model as judge where possible.
- ⚠️ **Vague rubrics** → noisy scores. Give precise, concrete criteria and ask for **reasoning before the score** (CoT improves judge reliability).

**Always calibrate the judge against humans:** periodically have humans score a sample and check the judge agrees. If it doesn't, fix the rubric.

> 🔑 **LLM-as-judge makes open-ended evaluation scalable — but it's a measurement instrument that must be *calibrated*.** Precise rubrics, bias mitigation, and human spot-checks keep it trustworthy.

---

## 5. Code Example — A Mini Eval Suite with LLM-as-Judge

```python
import json
from openai import OpenAI
oai = OpenAI()

# --- 1. Eval dataset: representative inputs (+ optional reference) ---
dataset = [
    {"input": "What is RAG?", "reference": "Retrieval-Augmented Generation: retrieve context, then generate."},
    {"input": "Capital of France?", "reference": "Paris"},
    # ... dozens of representative cases incl. edge cases & past failures ...
]

def my_app(question):                          # the system under test
    return oai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": question}]).choices[0].message.content

# --- 2a. Deterministic scorer (cheap, use where possible) ---
def format_ok(output):
    return len(output) < 2000 and output.strip() != ""

# --- 2b. LLM-as-judge scorer (for open-ended quality) ---
def judge(question, output, reference):
    prompt = f"""Score the ANSWER for correctness vs the REFERENCE.
Reason briefly first, then output JSON: {{"reasoning": "...", "score": 1-5}}.
QUESTION: {question}
REFERENCE: {reference}
ANSWER: {output}"""
    raw = oai.chat.completions.create(
        model="gpt-4o", temperature=0,            # strong model, deterministic
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"}).choices[0].message.content
    return json.loads(raw)["score"]

# --- 3. Run the suite + aggregate metrics ---
def run_evals():
    scores, fmt_pass = [], 0
    for ex in dataset:
        out = my_app(ex["input"])
        fmt_pass += format_ok(out)
        scores.append(judge(ex["input"], out, ex["reference"]))
    return {
        "avg_quality": sum(scores) / len(scores),       # rubric metric
        "format_pass_rate": fmt_pass / len(dataset),     # deterministic metric
        "n": len(dataset),
    }

results = run_evals()
print(results)
# In CI: compare results["avg_quality"] to the previous version; fail the build on a drop.
```

> 💡 The pattern: **deterministic checks where you can, LLM-judge where you must, aggregate into metrics, compare to baseline, gate CI.** Frameworks (next §) productionize this — but these are the moving parts.

---

## 6. Common Pitfalls

- ⚠️ **Vibes-based development.** Judging quality by eyeballing a few outputs. It doesn't catch regressions or scale. Build a dataset and metrics.
- ⚠️ **Exact-match on open-ended tasks.** Penalizes valid paraphrases. Use similarity or LLM-judge for generative outputs.
- ⚠️ **Uncalibrated judges.** Trusting LLM-judge scores without ever checking them against humans. Calibrate periodically.
- ⚠️ **Ignoring judge biases.** Position/verbosity/self-preference skew results. Randomize order, control length, use a different judge model.
- ⚠️ **Tiny/unrepresentative eval sets.** A few cherry-picked examples give noisy, misleading numbers. Cover real distribution + edge cases.
- ⚠️ **No baseline.** A score is meaningless without comparing to the current/previous version. Always measure the delta.
- ⚠️ **Eval set leakage into prompts/training.** Keep evals separate from anything the model sees during development, or scores are inflated.
- ⚠️ **Evaluating only the happy path.** Add adversarial, ambiguous, and failure cases — that's where regressions hide.

---

## 7. When to Use / When NOT to Use (Eval Strategy)

| Task type | Primary eval method |
|-----------|---------------------|
| Classification / extraction | exact-match / precision-recall (reference-based, code) |
| Format/schema compliance | deterministic checks (valid JSON, fields) |
| Summaries / chat / open Q&A | **LLM-as-judge** (reference-free) + human spot-check |
| Comparing two versions | **pairwise** LLM-judge (swap order) |
| High-stakes / final sign-off | **human evaluation** |
| RAG pipelines | RAG-specific metrics — see [RAG Evaluation](../07_RAG/06_RAG_Evaluation.md) |

**Keep it lightweight when:** ❌ a quick one-off experiment (a few manual checks are fine); ❌ the task is fully deterministic (normal unit tests suffice).

> 🔑 **Match the scorer to the task: deterministic where the answer is closed, LLM-judge where it's open, humans to calibrate and for high stakes.** Then run it like CI on every change.

---

## 8. Exercises 🧪

1. **Build a dataset.** Create 20 representative inputs for an app you care about, with references where they exist and notes where they don't.
2. **Deterministic + judge.** Implement one deterministic scorer (format) and one LLM-judge scorer (quality). Run both over your dataset.
3. **Expose position bias.** Run a pairwise judge on A vs B, then B vs A. Do scores flip? Average both orders to mitigate.
4. **Calibrate.** Score 10 outputs yourself (human), then with the LLM-judge. Measure agreement. Tighten the rubric if they diverge.
5. **CI gate.** Wrap `run_evals()` so it fails (non-zero exit) if `avg_quality` drops vs a saved baseline. This is a quality regression test.

---

## 9. Resources 🔗

- 🔗 [Hugging Face — Evaluation Guidebook](https://github.com/huggingface/evaluation-guidebook) (free) — comprehensive, practical evals guide.
- 🔗 [OpenAI Evals](https://github.com/openai/evals) (free) — framework + registry of evals.
- 🔗 [Judging LLM-as-a-Judge (Zheng et al., 2023)](https://arxiv.org/abs/2306.05685) (free) — biases and reliability of LLM judges (MT-Bench).
- 🔗 [Eugene Yan — Evaluating LLM apps](https://eugeneyan.com/writing/llm-evaluators/) (free) — pragmatic essays on building evaluators.

---

➡️ **Next:** [02 · Observability & Tracing](02_Observability_And_Tracing.md) — once you can score quality, you need to *see* what your app does in production: traces, logs, and metrics for LLM systems.
