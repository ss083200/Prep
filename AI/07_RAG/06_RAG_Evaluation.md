# 06 · RAG Evaluation

> **Goal**: Learn how to *measure* whether your RAG actually works — so you tune it with data instead of vibes. You'll learn the core metrics (faithfulness, answer relevance, context precision/recall), the "RAG triad," LLM-as-judge, and how to build an evaluation set with tools like RAGAS.
> **Prerequisites**: [RAG Architecture](01_RAG_Architecture.md), [Retrieval & Reranking](04_Retrieval_And_Reranking.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

Every previous note had a knob to tune: chunk size, `k`, hybrid weights, reranking, advanced patterns. How do you know if a change *helped*? You can't eyeball three answers and call it good — that's how you ship a RAG that quietly fails on the questions you didn't try. **Evaluation** gives you numbers, so "did this change help?" has a real answer.

> 🧒 **Everyday analogy — a report card, not a gut feeling.**
> Imagine grading a student only by skimming one essay — you'd miss that they're failing math. Evaluation is the **full report card**: it tests across many questions and grades specific skills (did they use the source? did they answer the actual question? did they find the right material?). Without it, you're guessing whether your tweaks made things better or worse.

> 💡 **Punchline:** RAG evaluation measures retrieval *and* generation separately, across a test set, using specific metrics. "It looks fine" is not evaluation. Numbers let you improve systematically.

---

## 1. Why This Matters

- 🎛️ **Tuning needs feedback.** Chunk size, `k`, reranker, patterns — you can't optimize what you don't measure.
- 🕵️ **Locate the failure.** Separate metrics tell you *whether retrieval or generation* is the problem — so you fix the right stage.
- 🚫 **Catch silent regressions.** A prompt or model change can quietly degrade quality; an eval suite catches it before users do.
- 📊 **Justify decisions.** "Hybrid + rerank raised faithfulness 0.71 → 0.89" is a real argument; "feels better" isn't.

> 🔑 **Evaluate retrieval and generation *separately*.** A bad answer can come from bad retrieval (didn't find it) or bad generation (had it, ignored it). Different fixes — so measure both.

---

## 2. The Core Concept — The RAG Triad

Three relationships between **Query**, **Context** (retrieved chunks), and **Answer**:

```mermaid
graph TD
    Q[Query] -->|Context Relevance:<br/>are retrieved chunks relevant?| C[Context]
    C -->|Faithfulness / Groundedness:<br/>is the answer supported by context?| A[Answer]
    Q -->|Answer Relevance:<br/>does the answer address the query?| A
```

| Metric | Question it answers | Catches |
|--------|--------------------|---------|
| **Context relevance** (retrieval) | Are the retrieved chunks relevant to the query? | retrieval pulling junk |
| **Faithfulness / groundedness** (generation) | Is every claim supported by the context? | **hallucination** |
| **Answer relevance** (generation) | Does the answer actually address the question? | evasive / off-topic answers |

> 🔑 **The "RAG triad" (Query↔Context↔Answer) is the mental model.** If all three hold, you have a relevant, grounded, on-point answer. Each weak edge points at a specific fix.

---

## 3. How It Works — Retrieval vs Generation Metrics

**Retrieval metrics** (need to know which chunks are the "gold" ones):

- **Context Precision** — of the chunks you retrieved, what fraction are relevant? (low = retrieving noise)
- **Context Recall** — of all the relevant chunks that exist, what fraction did you retrieve? (low = missing the answer)
- **Hit Rate** — did *any* relevant chunk make the top-k?
- **MRR / NDCG** — rank-aware: is the best chunk near the *top*? (matters because of "lost in the middle")

**Generation metrics** (judge the produced answer):

- **Faithfulness** — fraction of answer claims entailed by the context (the anti-hallucination metric).
- **Answer Relevance** — does the answer address the query, without padding/evasion?
- **Answer Correctness** — does it match a known ground-truth answer (if you have one)?

```mermaid
graph LR
    subgraph Retrieval
        CP[Context Precision] --- CR[Context Recall] --- HR[Hit Rate / MRR]
    end
    subgraph Generation
        F[Faithfulness] --- AR[Answer Relevance] --- AC[Answer Correctness]
    end
```

> 💡 **Diagnosis table:** low context recall → fix chunking/retrieval ([03](03_Chunking_Strategies.md)/[04](04_Retrieval_And_Reranking.md)); high recall but low faithfulness → fix the prompt/grounding instruction or model ([Note 01 §4](01_RAG_Architecture.md)).

---

## 4. The Mechanism — LLM-as-Judge

Most RAG metrics can't be computed by string-matching ("is this claim supported?" is semantic). The modern approach: **use an LLM as the grader.**

**Faithfulness**, for example, is computed by decomposing the answer into atomic claims and checking each against the context:

$$\text{Faithfulness} = \frac{\text{\# answer claims supported by context}}{\text{\# total answer claims}}$$

An LLM extracts the claims and judges support for each. **Answer relevance** is often estimated by asking an LLM to generate questions the answer *would* answer, then measuring similarity to the original query.

⚠️ **LLM-as-judge is powerful but imperfect:** judges have biases (verbosity, position, self-preference) and cost money/latency. Mitigate by: using a strong judge model, giving it a clear rubric, validating judge scores against *some* human labels, and keeping a small human-reviewed gold set.

> 🔑 **LLM-as-judge makes semantic metrics computable at scale — but calibrate it against human judgment on a sample.** Don't treat judge scores as ground truth without checking.

---

## 5. Code Example — Evaluating RAG with RAGAS

[RAGAS](https://docs.ragas.io) computes the triad metrics for you. `pip install ragas datasets`.

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision, context_recall
from datasets import Dataset

# Build an eval set: each row = question, retrieved contexts, generated answer, ground truth
eval_data = Dataset.from_dict({
    "question":     ["How do I reset my password?"],
    "contexts":     [["To reset your password, go to Settings → Security → Reset."]],
    "answer":       ["Go to Settings → Security → Reset Password to reset it."],
    "ground_truth": ["Open Settings → Security → Reset Password."],
})

result = evaluate(
    eval_data,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall],
)
print(result)
# → {'faithfulness': 1.0, 'answer_relevancy': 0.97,
#    'context_precision': 1.0, 'context_recall': 1.0}
```

A minimal **LLM-as-judge faithfulness** check, by hand (to see the idea):

```python
from openai import OpenAI
oai = OpenAI()

def faithfulness_score(answer, context):
    prompt = (f"Context:\n{context}\n\nAnswer:\n{answer}\n\n"
              "List each factual claim in the Answer. For each, say SUPPORTED or "
              "NOT_SUPPORTED based ONLY on the Context. End with a fraction "
              "supported/total.")
    return oai.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]).choices[0].message.content
```

> 💡 Build an **evaluation set of 50–200 representative question→answer pairs** for your domain (mine real user questions; have humans verify answers). Run it on every change. Tools: RAGAS, TruLens, DeepEval, LangSmith, Arize Phoenix.

---

## 6. Common Pitfalls

- ⚠️ **Eyeballing a few examples.** Three good answers tell you nothing about the long tail. Use a real test set.
- ⚠️ **One blended score.** A single "quality" number hides whether retrieval or generation failed. Keep metrics separate.
- ⚠️ **No ground-truth set.** Without curated question→answer pairs you can't measure recall or correctness. Invest in building one.
- ⚠️ **Blindly trusting the LLM judge.** Judges are biased and noisy. Validate against human labels on a sample; use a strong judge + clear rubric.
- ⚠️ **Evaluating only generation.** If you never measure retrieval, you'll "fix" the prompt when the real problem is the retriever.
- ⚠️ **Static eval set forever.** Add the failures you discover in production back into the eval set so they're caught next time.
- ⚠️ **Optimizing one metric.** Pushing faithfulness can hurt answer completeness. Watch the whole triad together.

---

## 7. When to Use / When NOT to Use

**Invest in evaluation when:** ✅ RAG is going to production or users; ✅ you're iterating on chunking/retrieval/prompts and need to compare; ✅ correctness is business-critical; ✅ you need to catch regressions over time.

**Keep it light when:**
- ❌ A one-off **throwaway demo** — a handful of manual spot-checks may be enough (but know its limits).
- ❌ The corpus and question space are **tiny and fixed** — exhaustive manual review is feasible.

> 💡 Even for prototypes, a small **20-question** eval set pays for itself the first time it catches a change that *felt* like an improvement but wasn't. Build it early; grow it over time.

---

## 8. Exercises 🧪

1. **Build an eval set.** Write 20 question→ground-truth pairs for a small corpus. Note which chunk(s) are the "gold" context for each.
2. **Run RAGAS.** Evaluate your [Note 01](01_RAG_Architecture.md) RAG on the set. Record all four triad metrics.
3. **Diagnose.** Find one low-faithfulness and one low-context-recall example. For each, state whether the fix is retrieval- or generation-side and why.
4. **A/B a change.** Add reranking ([Note 04](04_Retrieval_And_Reranking.md)) and re-run the eval. Did context precision and faithfulness move? By how much?
5. **Judge calibration.** Hand-label faithfulness for 10 answers, compare to the LLM judge, and compute agreement. Where does the judge disagree?

---

## 9. Resources 🔗

- 🔗 [RAGAS Documentation](https://docs.ragas.io/) (free, OSS) — the standard RAG metrics library.
- 🔗 [TruLens — RAG Triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/) (free) — clear explanation of the triad.
- 🔗 [DeepEval](https://github.com/confident-ai/deepeval) (free, OSS) — "pytest for LLMs," many RAG metrics.
- 🔗 [Arize Phoenix](https://github.com/Arize-ai/phoenix) (free, OSS) — tracing + evaluation for RAG.

---

➡️ **Next:** [07 · Production RAG](07_Production_RAG.md) — incremental indexing, versioning, multi-tenancy, caching, and observability to run RAG reliably at scale.
