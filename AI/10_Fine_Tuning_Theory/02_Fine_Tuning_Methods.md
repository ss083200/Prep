# 02 · Fine-Tuning Methods

> **Goal**: Understand *how* fine-tuning works mechanically and the spectrum of methods — **full fine-tuning**, **LoRA**, and **QLoRA** — plus where SFT, instruction tuning, and preference tuning (RLHF/DPO) fit. You'll learn why full fine-tuning is rarely practical, how LoRA shrinks the cost by 100–1000× by training tiny adapter matrices, and how QLoRA lets you fine-tune a big model on a single consumer GPU.
> **Prerequisites**: [When to Fine-Tune](01_When_To_Fine_Tune.md), [Gradient Descent](../00_Math_Foundations/03_Calculus_For_ML.md), [Transformers](../02_NLP_And_Language_Models/04_The_Transformer.md), [Quantization](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

A model's "knowledge" lives in billions of numbers called **weights**. Fine-tuning adjusts those numbers using examples of your task. The obvious way — adjust *all* of them (**full fine-tuning**) — works but is brutally expensive: you need enough GPU memory to hold and update every weight, and you end up with a full copy of a giant model. The clever insight behind **LoRA** is that you don't need to touch most weights — you can freeze the original model and train a tiny "patch" of extra numbers that nudges its behavior. **QLoRA** goes further: it also *compresses* the frozen model (quantization) so the whole thing fits on a single gaming GPU.

> 🧒 **Everyday analogy — editing a printed book.**
> - **Full fine-tuning** = reprinting the entire book to change a few chapters — accurate but enormously wasteful.
> - **LoRA** = adding sticky-note annotations on top of the original pages. The book stays as-is; your small notes change how it reads. Cheap, and you can keep many different note-sets for different purposes.
> - **QLoRA** = first photocopying the book at slightly lower resolution (smaller, fits on your desk), *then* adding sticky notes. You lose a hair of quality but can now work on a normal desk instead of a warehouse.

> 💡 **Punchline:** Full FT updates all weights (expensive, full copy). **LoRA** freezes the model and trains small low-rank **adapter** matrices (~0.1–1% of params) — 100–1000× cheaper, tiny artifacts. **QLoRA** = LoRA on top of a **4-bit quantized** base, enabling fine-tuning huge models on one consumer GPU.

---

## 1. Why This Matters

- 💰 **Full fine-tuning is out of reach for most.** Updating all weights of a 70B model needs hundreds of GB of GPU memory (weights + gradients + optimizer states) — data-center scale.
- 🪶 **PEFT (parameter-efficient fine-tuning) democratized it.** LoRA/QLoRA bring fine-tuning to a single GPU and produce **MB-sized** adapters instead of GB-sized model copies.
- 🔌 **Adapters are swappable & composable.** One frozen base + many small adapters = many specialized models without storing many full models.
- 🧪 **The method affects quality, cost, and ops.** Knowing the trade-offs lets you pick the cheapest method that hits your quality bar.

> 🔑 **For 95% of fine-tuning today the answer is LoRA or QLoRA, not full fine-tuning.** Understanding why is the core of this note.

---

## 2. The Core Concept — The Fine-Tuning Spectrum

Two orthogonal questions: **which weights** do you update, and **what objective** do you train toward?

**Which weights (the cost axis):**
```text
FULL FINE-TUNING ───────────────► LoRA ───────────► QLoRA
update ALL weights              freeze base,        LoRA + 4-bit
max memory & cost               train tiny adapters quantized base
full model copy per task        MB adapter per task fits 1 consumer GPU
highest quality ceiling         ~matches full FT    ~matches LoRA
```

**What objective (the goal axis):**
| Stage | Trains the model to… | Data shape |
|-------|----------------------|------------|
| **SFT** (supervised fine-tuning) | imitate good input→output examples | (prompt, ideal completion) pairs |
| **Instruction tuning** | follow instructions broadly (a kind of SFT) | (instruction, response) pairs |
| **Preference tuning** (RLHF / **DPO**) | prefer human-preferred answers | (prompt, chosen, rejected) triples |

Most applied fine-tuning is **SFT via LoRA/QLoRA**. Preference tuning (DPO is the simple modern variant) is a further step to align *tone/safety/preference* once SFT is done.

> 💡 **Two dials:** *method* (full/LoRA/QLoRA) controls cost; *objective* (SFT/DPO) controls what behavior you're teaching. You usually pick **SFT + LoRA** first.

---

## 3. How It Works — Full Fine-Tuning vs The Memory Wall

Standard training, applied to your data: for each example, compute the model's output, measure the **loss** (how wrong), backpropagate **gradients**, and nudge weights via [gradient descent](../00_Math_Foundations/03_Calculus_For_ML.md). (Same mechanics as [Module 01](../01_ML_Fundamentals/03_Training_A_Model.md), just continuing from a pretrained checkpoint.)

The killer is **memory**. To update a weight you must store, per parameter:

```text
For each parameter you train, GPU must hold (~, mixed precision):
  • the weight              (2 bytes)
  • its gradient            (2 bytes)
  • optimizer state (Adam)  (~8 bytes: momentum + variance)
  ≈ 12–16 bytes PER PARAMETER
```

$$\text{Full-FT memory} \approx N_{\text{params}} \times \sim16 \text{ bytes}$$

For a 7B model that's ~**112 GB** just for training state (before activations) — multiple high-end GPUs. For 70B it's data-center territory. **This memory wall is why full fine-tuning is impractical** for most teams, and exactly what LoRA sidesteps.

> 🔑 **Full FT's cost isn't the math — it's the memory to update billions of parameters.** Reduce the number of trained parameters and the wall collapses.

---

## 4. The Mechanism — LoRA & QLoRA

### 4.1 LoRA (Low-Rank Adaptation)
**Key insight:** the *update* a fine-tune applies to a big weight matrix is **low-rank** — it can be approximated by the product of two much smaller matrices. So instead of learning a full update $\Delta W$ (size $d \times d$), LoRA learns two thin matrices $A$ ($d \times r$) and $B$ ($r \times d$) with a small **rank** $r$ (e.g. 8–64):

$$W_{\text{new}} = \underbrace{W_0}_{\text{frozen}} + \underbrace{B A}_{\text{trained, low-rank}}, \qquad r \ll d$$

```mermaid
graph LR
    X[input] --> W0[W0 frozen<br/>original weights]
    X --> A["A: d×r small"]
    A --> B["B: r×d small"]
    W0 --> S((+))
    B --> S
    S --> Y[output]
```

- The **base model is frozen** — no gradients/optimizer state for it (the expensive part vanishes).
- You train only $A$ and $B$ — often **<1%** of total parameters.
- The result is a tiny **adapter** (a few MB) you load *on top of* the base at inference; you can keep many adapters for many tasks.

**Why it works:** training state scales with the *trained* params (the small $A,B$), not the frozen billions — cutting memory 3–10× and storage 100–1000×, while quality usually matches full FT.

### 4.2 QLoRA (Quantized LoRA)
QLoRA adds one idea: **quantize the frozen base model to 4-bit** (see [quantization](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md)), drastically shrinking the memory just to *hold* it, then train LoRA adapters in higher precision on top.

```text
QLoRA = [ 4-bit frozen base (tiny footprint) ] + [ LoRA adapters (trained, 16-bit) ]
Result: fine-tune a 65B model on a SINGLE 48GB GPU (or 7B on a 16GB consumer card)
```

- Base weights stored 4-bit → ~4× less memory to hold the model.
- Adapters trained normally → negligible quality loss vs LoRA.
- This is what made "fine-tune a big model on one GPU" real.

> 🔑 **LoRA freezes the giant and trains a small patch; QLoRA also compresses the giant so it fits on one GPU.** Together they turn a data-center job into a single-GPU job with ~the same quality.

| Method | Trains | Memory | Artifact | Quality |
|--------|--------|--------|----------|---------|
| **Full FT** | all weights | very high (multi-GPU) | full model copy (GBs) | ceiling |
| **LoRA** | tiny adapters | moderate | adapter (MBs) | ≈ full FT |
| **QLoRA** | tiny adapters + 4-bit base | low (1 GPU) | adapter (MBs) | ≈ LoRA |

---

## 5. Code Example — LoRA/QLoRA SFT with Hugging Face

`pip install transformers peft trl bitsandbytes datasets`. Fine-tune a small model with QLoRA.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig
from trl import SFTTrainer, SFTConfig
from datasets import load_dataset
import torch

model_id = "meta-llama/Llama-3.2-1B"

# --- 1. Load the base model QUANTIZED to 4-bit (the "Q" in QLoRA) ---
bnb = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4",
                         bnb_4bit_compute_dtype=torch.bfloat16)
model = AutoModelForCausalLM.from_pretrained(model_id, quantization_config=bnb,
                                             device_map="auto")
tok = AutoTokenizer.from_pretrained(model_id)

# --- 2. Configure LoRA: only train small low-rank adapters ---
lora = LoraConfig(
    r=16,                      # rank — size of the adapter (8–64 typical)
    lora_alpha=32,             # scaling of the adapter's contribution
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],   # which weight matrices get adapters
    task_type="CAUSAL_LM",
)

# --- 3. Your SFT data: prompt→completion examples (see Note 03) ---
data = load_dataset("json", data_files="train.jsonl", split="train")
# each row e.g.: {"text": "### Instruction: ...\n### Response: ..."}

# --- 4. Train — TRL handles the SFT loop; PEFT injects the LoRA adapters ---
trainer = SFTTrainer(
    model=model, train_dataset=data, peft_config=lora,
    args=SFTConfig(output_dir="./adapter", num_train_epochs=3,
                   per_device_train_batch_size=2, learning_rate=2e-4),
)
trainer.train()
trainer.save_model("./adapter")     # saves only the tiny adapter (MBs), not the base

# --- 5. Inference: load base + adapter ---
from peft import PeftModel
ft = PeftModel.from_pretrained(model, "./adapter")
```

> 💡 Notice what's saved: **just the adapter** (a few MB). The base model is reused as-is — so one base can serve dozens of task-specific adapters. `r`, `lora_alpha`, and `target_modules` are your main LoRA knobs.

---

## 6. Common Pitfalls

- ⚠️ **Reaching for full fine-tuning by default.** Almost always use LoRA/QLoRA first — comparable quality, a fraction of the cost.
- ⚠️ **Rank too high or too low.** Tiny `r` may underfit a complex task; huge `r` wastes memory and can overfit. Start `r=8–16` and adjust on eval.
- ⚠️ **Learning rate confusion.** LoRA tolerates/needs higher LRs (~1e-4–2e-4) than full FT (~1e-5). Copying full-FT LRs into LoRA undertrains.
- ⚠️ **Wrong `target_modules`.** Adapting too few matrices limits capacity; the attention projections (`q_proj`,`v_proj`, sometimes all linear) are common choices — check your model.
- ⚠️ **Expecting QLoRA = free quality.** 4-bit base loses a little precision; for the highest-stakes tasks, LoRA on a 16-bit base may edge it out.
- ⚠️ **Forgetting you still need data & eval.** The method is the easy part; [data quality](03_Data_Preparation.md) and [evaluation](04_Evaluation_After_FT.md) decide success.
- ⚠️ **Over-training (forgetting).** Too many epochs/high LR causes [catastrophic forgetting](04_Evaluation_After_FT.md). Few epochs, watch held-out loss.

---

## 7. When to Use / When NOT to Use

| Need | Method |
|------|--------|
| Most fine-tuning, limited GPUs | **QLoRA** (single GPU) or **LoRA** |
| Best possible quality, ample compute | **LoRA on 16-bit base** (or full FT if justified) |
| Many task variants, one base | **LoRA adapters** (swap per task) |
| Teach behavior from examples | **SFT** objective |
| Align tone/preference after SFT | **DPO** (simple modern preference tuning) |

**Avoid full fine-tuning unless:** ✅ you have data-center compute **and** LoRA/QLoRA demonstrably miss your quality bar; ✅ you're changing the model deeply (rare for app teams).

> 🔑 **Start with QLoRA + SFT.** Move to LoRA-on-16-bit for more quality, add DPO for preference alignment, and only consider full FT when PEFT genuinely falls short. Use a **managed fine-tuning API** (OpenAI/together/etc.) if you'd rather not run GPUs at all.

---

## 8. Exercises 🧪

1. **Memory math.** Estimate full-FT training memory for a 7B model (~16 bytes/param). Now estimate LoRA's trained params at `r=16` on the attention projections. Compare.
2. **Run QLoRA.** Use the §5 script on a tiny model (e.g., Llama-3.2-1B) with ~100 examples. Confirm the saved adapter is only a few MB.
3. **Rank sweep.** Train with `r=4`, `r=16`, `r=64`. Compare eval quality and training memory. Where's the sweet spot for your task?
4. **Adapter swapping.** Train two adapters (e.g., "formal" and "casual" tone) on the same base. Load each and compare outputs — note you stored one base, two small adapters.
5. **SFT vs DPO.** Read the DPO paper's abstract. In one paragraph, explain when you'd add DPO *after* SFT.

---

## 9. Resources 🔗

- 🔗 [LoRA paper (Hu et al., 2021)](https://arxiv.org/abs/2106.09685) (free) — the low-rank adaptation idea.
- 🔗 [QLoRA paper (Dettmers et al., 2023)](https://arxiv.org/abs/2305.14314) (free) — 4-bit + LoRA, fine-tune 65B on one GPU.
- 🔗 [Hugging Face PEFT docs](https://huggingface.co/docs/peft) (free) — LoRA/QLoRA in code.
- 🔗 [TRL — SFT & DPO Trainers](https://huggingface.co/docs/trl) (free) — supervised and preference fine-tuning.

---

➡️ **Next:** [03 · Data Preparation](03_Data_Preparation.md) — the method is easy; the *data* makes or breaks a fine-tune. Formats, quality-over-quantity, and synthetic data.
