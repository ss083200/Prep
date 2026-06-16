# 04 · How LLMs Are Built

> **Goal**: Understand the full training pipeline that turns raw internet text into a helpful AI assistant — pretraining, supervised fine-tuning (SFT), and alignment (RLHF/DPO) — and why each stage exists.
> **Prerequisites**: [Transformers Deep Dive](03_Transformers_Deep_Dive.md), [Types of Learning](../01_ML_Fundamentals/02_Types_Of_Learning.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Start here.*

How do you go from a blank neural network to something like ChatGPT that chats helpfully? You **raise it in three stages**, a bit like educating a person. The same model goes through all three:

> 🧒 **Analogy — educating a brilliant but clueless student:**
> 1. **Pretraining = read the entire library.** The model reads a huge chunk of the internet, playing endless "guess the next word" (the self-supervised trick from the [Types of Learning note](../01_ML_Fundamentals/02_Types_Of_Learning.md)). After this it knows a *staggering* amount of facts and language — but it's socially clueless. Ask it a question and it might reply with *more questions*, because it only learned to "continue text," not to "answer."
> 2. **Fine-tuning (SFT) = apprenticeship.** Humans show it thousands of examples of *good answers* to instructions. Now it learns to actually *respond helpfully* instead of just continuing text.
> 3. **Alignment (RLHF) = learning manners.** Humans rate its answers ("this one's better, that one's rude"), and the model adjusts to be helpful, honest, and safe. This is the polish that made ChatGPT pleasant to talk to.

Key things this explains (that confuse beginners):
- **Why LLMs "hallucinate" (make things up):** in stage 1 they're rewarded for *plausible-sounding* text, not *true* text. Sounding right ≠ being right.
- **Why there's a "knowledge cutoff":** the model only read the internet *up to a certain date* during stage 1.
- **Why a "base" model and a "chat" model behave so differently:** they stopped at different stages.

> 💡 You don't need to train one yourself — this note is about *understanding* the pipeline so the model's quirks stop being mysterious.

---

## 1. Why This Matters

When you call an LLM API, you're using the end product of a months-long, multi-million-dollar pipeline. Understanding that pipeline explains the model's strengths, quirks, and failure modes:

> 🔑 **A raw pretrained model is a brilliant but unruly "internet text autocompleter." It takes two more stages (SFT + RLHF) to become the polite, instruction-following assistant you interact with. Most of what people call "the model's personality" comes from these later stages.**

This explains *why* models hallucinate (pretraining optimizes plausibility, not truth), *why* they follow instructions (SFT taught them to), *why* they refuse harmful requests (RLHF), and *why* a "base" model behaves so differently from a "chat" model.

---

## 2. The Core Concept

Building an LLM is a three-stage assembly line, each stage using a different [learning paradigm](../01_ML_Fundamentals/02_Types_Of_Learning.md):

```mermaid
graph LR
    A["Stage 1: PRETRAINING<br/>Self-supervised<br/>📚 trillions of tokens"] --> B["Stage 2: SFT<br/>Supervised<br/>✍️ curated examples"]
    B --> C["Stage 3: ALIGNMENT<br/>RLHF / DPO<br/>👍 human preferences"]
    C --> D["✅ Deployed assistant"]
```

| Stage | Goal | Data | Cost | Result |
|-------|------|------|------|--------|
| **Pretraining** | Learn language & world knowledge | Trillions of tokens (web, books, code) | $$$$ (millions) | "Base model" — knows a lot, but just autocompletes |
| **SFT** | Learn to follow instructions | 10k–100k curated (prompt, response) pairs | $$ | Helpful, instruction-following |
| **Alignment (RLHF/DPO)** | Match human preferences (helpful, safe, honest) | Human preference rankings | $$ | The polished assistant |

---

## 3. How It Works (Stage by Stage)

### 3.1 Stage 1 — Pretraining: Learning the World by Autocompleting It

The model is trained on an enormous corpus (much of the readable internet, books, code) using **[next-token prediction](../01_ML_Fundamentals/02_Types_Of_Learning.md)**: given a span of text, predict the next token, measured by [cross-entropy loss](../00_Math_Foundations/04_Information_Theory_Basics.md).

```mermaid
graph LR
    T["'The Eiffel Tower is in ___'"] --> M["Transformer"]
    M --> P["P(Paris)=0.7, P(France)=0.2, ..."]
    P --> L["loss = -log P(actual next token)"]
    L -->|backprop, billions of times| M
```

To predict the next token well *across the whole internet*, the model is forced to implicitly learn grammar, facts, reasoning patterns, coding, translation, and more. **Knowledge is a side effect of compression** — to predict text efficiently, you must model the world that produced it.

🔑 **The base model that emerges is a pure text continuation engine.** Prompt it with "What is the capital of France?" and it might continue with *more questions* ("What is the capital of Germany?") because that's a plausible internet continuation — it hasn't yet learned that you want it to *answer*.

⚠️ **This is also the root of hallucination**: pretraining rewards *plausible-sounding* text, and a confident-but-false statement can be just as plausible as a true one. The model optimizes likelihood, not truth.

**Cost & scale**: thousands of GPUs, weeks to months, millions of dollars, trillions of tokens. Only large labs do this. The knowledge cutoff (e.g., "trained on data up to early 2025") comes from *when* this corpus was collected.

### 3.2 Stage 2 — Supervised Fine-Tuning (SFT): Learning to Be Helpful

Now we teach the base model to *behave like an assistant*. Human labelers (and increasingly AI assistance) write high-quality `(instruction, ideal response)` pairs:

```
Instruction: "Explain photosynthesis to a 10-year-old."
Ideal response: "Photosynthesis is how plants make food using sunlight..."
```

The model is fine-tuned ([supervised learning](../01_ML_Fundamentals/02_Types_Of_Learning.md)) on tens of thousands of these. It learns the *format* and *intent* of being helpful: answer the question, follow the instruction, adopt a helpful tone.

🔑 **SFT doesn't add much new knowledge — it unlocks and directs the knowledge already in the base model, teaching it to *respond* rather than merely *continue*.**

### 3.3 Stage 3 — Alignment (RLHF): Learning Human Preferences

SFT makes the model helpful, but which of two good answers is *better*? Which is safer, clearer, more honest? That's subjective and hard to specify with examples. Enter **RLHF (Reinforcement Learning from Human Feedback)**:

```mermaid
graph TD
    A["1. Model generates several responses<br/>to the same prompt"] --> B["2. Humans RANK them<br/>(best → worst)"]
    B --> C["3. Train a REWARD MODEL<br/>to predict human preferences"]
    C --> D["4. Use RL (PPO) to optimize the LLM<br/>toward high reward"]
    D --> E["5. KL penalty keeps it close to the SFT model<br/>(don't 'forget how to talk')"]
```

1. The model produces multiple candidate answers.
2. Humans rank them by quality/safety/helpfulness.
3. A **reward model** learns to score responses the way humans would.
4. **Reinforcement learning** (PPO) nudges the LLM to produce higher-reward responses.
5. A **[KL-divergence](../00_Math_Foundations/04_Information_Theory_Basics.md) penalty** prevents it drifting too far from the SFT model (otherwise it "reward-hacks" into gibberish).

🔑 **RLHF is what makes ChatGPT *pleasant, safe, and aligned with what humans actually want* — not just knowledgeable. It shapes behavior, tone, and refusal of harmful requests.** This is the secret sauce that made ChatGPT a phenomenon when GPT-3 (base) hadn't been.

**DPO (Direct Preference Optimization)** is a newer, simpler alternative that achieves similar alignment without training a separate reward model or running RL — increasingly popular because it's more stable and cheaper.

### 3.4 The Full Picture

```mermaid
graph TD
    Web["📚 Internet + books + code<br/>(trillions of tokens)"] -->|pretraining| Base["🧠 Base model<br/>knows a lot, just autocompletes"]
    Base -->|SFT on curated pairs| Inst["🙋 Instruct model<br/>follows instructions"]
    Inst -->|RLHF / DPO| Chat["✨ Aligned assistant<br/>helpful, harmless, honest"]
```

---

## 4. The Math Behind It (Light)

- **Pretraining objective**: minimize average cross-entropy `−Σ log P(tokenₜ | token₁...tₜ₋₁)` over the corpus.
- **SFT objective**: same cross-entropy loss, but only on the high-quality response tokens.
- **Reward model**: trained so that `reward(preferred) > reward(rejected)` for human-ranked pairs.
- **RLHF objective**: maximize `E[reward(response)] − β · KL(policy ‖ SFT_model)` — high reward, but stay close to the SFT model.

📐 You already understand every piece: cross-entropy (loss), expectation (RL reward), KL divergence (the leash). The pipeline is your Module 00 math applied at scale.

---

## 5. Code Example

We can't pretrain an LLM (millions of dollars), but we can illustrate the **conceptual difference** between a base "continuation" model and an "instruct" model with a thought experiment, plus show what a preference dataset looks like:

```python
# What the SAME prompt does to different model stages (illustrative behavior):
prompt = "What is the capital of France?"

base_model_output    = "What is the capital of Germany? What is the capital of Spain?"
# ^ base model just continues a plausible "list of questions" pattern

instruct_model_output = "The capital of France is Paris."
# ^ SFT taught it to ANSWER the question

aligned_model_output  = "The capital of France is Paris. It's also France's largest city. " \
                        "Would you like to know more about it?"
# ^ RLHF made it helpful, complete, and engaging


# A preference dataset (the fuel for RLHF/DPO) looks like this:
preference_example = {
    "prompt": "Explain recursion.",
    "chosen":   "Recursion is when a function calls itself to solve smaller "
                "subproblems, with a base case to stop. For example...",
    "rejected": "Recursion is recursion. It recurses.",   # unhelpful
}
# Humans (or AI) label which response is 'chosen' vs 'rejected'.
# The reward model learns: chosen should score higher than rejected.
print(preference_example["chosen"][:50], "...")
```

> 💡 The same underlying transformer produces all three behaviors — only the *training stage* differs. **When you pick a "base" vs "instruct"/"chat" model on Hugging Face, this is the difference you're choosing.**

---

## 6. Common Pitfalls

- ⚠️ **Expecting RLHF to fix factual errors.** Alignment shapes *behavior*, not knowledge. Hallucinations come from pretraining and are mitigated by retrieval ([RAG](../07_RAG/01_RAG_Architecture.md)), not by more RLHF.
- ⚠️ **Confusing base and chat models.** A base model won't follow instructions well. For app development, always use the instruct/chat variant.
- ⚠️ **Thinking the knowledge cutoff is a bug.** It reflects when pretraining data was gathered. The model literally hasn't seen anything after that date — another reason RAG exists.
- ⚠️ **Believing the model "wants" things.** RLHF optimizes a reward signal; the model has no goals or feelings. "Helpful, harmless, honest" is a training target, not intent.
- ⚠️ **Assuming fine-tuning your own model means redoing all this.** When *you* fine-tune (Module 10), you start from an already-aligned model and adjust it slightly — you don't redo pretraining.

---

## 7. When to Use / When NOT to Use

| Knowing this helps when... | Less relevant when... |
|----------------------------|-----------------------|
| Choosing base vs instruct models | Quick prototyping with a chat API |
| Explaining hallucination to stakeholders | — |
| Deciding RAG vs fine-tuning (Module 10) | — |
| Interpreting "knowledge cutoff" and model cards | — |
| Reasoning about why models refuse/comply | — |

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Describe each of the three training stages in one sentence, and what capability each adds.

🧪 **Exercise 2 (reasoning).** Why does a base model respond to "What is the capital of France?" with more *questions* instead of an answer? Which stage fixes this?

🧪 **Exercise 3 (conceptual).** Explain why RLHF *cannot* reliably teach the model new facts, and what technique you'd use instead to give it new knowledge.

🧪 **Exercise 4 (scenario).** Your LLM keeps confidently stating outdated information about your company's products. Which stage of the pipeline is "responsible," and what's the practical fix (without retraining)?

🧪 **Exercise 5 (design).** Write a small preference dataset: one prompt with a "chosen" and a "rejected" response. Explain what behavior you're teaching the reward model.

---

## 9. Resources

- 🔗 **OpenAI — "Aligning language models to follow instructions" (InstructGPT)** — the clearest first-party explanation of SFT + RLHF. *Free.*
- 🔗 **Hugging Face — "Illustrating Reinforcement Learning from Human Feedback (RLHF)"** — superb visual breakdown. *Free.*
- 🔗 **Andrej Karpathy — "Intro to Large Language Models" (1hr talk)** — covers the whole pipeline beautifully. *Free on YouTube.*
- 🔗 **"Direct Preference Optimization" (DPO) paper** + Hugging Face TRL docs — for the modern alignment approach. *Free.*

---

➡️ **Next:** [05 · Tokenization](05_Tokenization.md) — how text becomes the tokens models actually process, and why token counts control your bill.
