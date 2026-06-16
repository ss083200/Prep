# 03 · Open Source & Local Models

> **Goal**: Learn how to run LLMs **yourself** — on your laptop or your own servers — using Ollama, llama.cpp, vLLM, and Hugging Face. Understand quantization, when self-hosting beats APIs, and how to keep the *same* code by using OpenAI-compatible endpoints.
> **Prerequisites**: [OpenAI API Mastery](01_OpenAI_API_Mastery.md), [Tokenization](../02_NLP_And_Language_Models/05_Tokenization.md).
> **Time**: ~50 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

So far you've *rented* a model from OpenAI/Anthropic — your text travels to their servers. **Open-source models** (like Meta's Llama, Mistral, Qwen, Google's Gemma) can be **downloaded and run on your own computer or servers**. You *own* the whole pipeline; nothing leaves your machine.

> 🧒 **Everyday analogy — renting vs. owning a coffee machine.**
> Using an API is like buying coffee from a café every day: zero maintenance, always great, but you pay per cup and the café sees your order. Running a local model is like buying your own espresso machine: bigger upfront effort (setup, hardware), you do the upkeep, but each cup is cheap, it works offline, and **no one else sees what you brew.**

The catch: big models need serious hardware (GPUs). The breakthrough is **quantization** — shrinking the model so smaller machines can run it, trading a little quality for a lot of accessibility. Tools like **Ollama** make running a local model as easy as installing an app.

> 💡 **Punchline:** Self-host when you need **privacy, low per-unit cost at scale, offline operation, or full control** — and accept that you now own the ops. Tools like Ollama/vLLM expose an OpenAI-compatible API, so your existing code barely changes.

---

## 1. Why This Matters

- 🔐 **Privacy/compliance:** sensitive data (health, legal, internal code) that *cannot* leave your infrastructure. The model runs where the data is.
- 💰 **Cost at scale:** APIs charge per token forever. At high, steady volume, self-hosting on your own GPUs can be far cheaper.
- 📴 **Offline / air-gapped:** edge devices, secure environments, no-internet deployments.
- 🎛️ **Control:** pin exact versions (no silent model changes), fine-tune freely ([Module 10](../10_Fine_Tuning_Theory/01_When_To_Fine_Tune.md)), customize decoding, no vendor lock-in.
- 🧪 **No rate limits** you don't impose yourself.

> 🔑 **The trade-off is always the same: APIs give convenience + top quality; self-hosting gives control + privacy + cost-at-scale, at the price of you running the infrastructure.**

---

## 2. The Core Concept — Weights, Runtimes, and Hardware

An open model ships as **weights** (the learned numbers). To use them you need:
1. The **weights** (download from [Hugging Face Hub](https://huggingface.co/models)).
2. A **runtime/inference engine** that loads the weights and generates tokens (Ollama, llama.cpp, vLLM, Transformers).
3. **Hardware** with enough memory — usually a **GPU** with enough VRAM, though small quantized models run on CPU/Apple Silicon.

```mermaid
graph LR
    H[Hugging Face: download weights] --> R[Inference runtime]
    R --> HW[Your hardware: GPU/CPU/Apple Silicon]
    HW --> API[Often exposes an OpenAI-compatible endpoint]
```

### The hardware reality: VRAM is the gatekeeper

Roughly, memory needed ≈ (number of parameters) × (bytes per parameter):

| Model size | Full precision (fp16, 2 bytes) | 4-bit quantized | Runs on |
|------------|-------------------------------|-----------------|---------|
| 7–8B | ~16 GB | ~4–5 GB | high-end laptop / 1 consumer GPU |
| 13B | ~26 GB | ~8 GB | 1 good GPU |
| 70B | ~140 GB | ~40 GB | multi-GPU / server |

> ⚠️ **You can't run a model that doesn't fit in memory.** This is the #1 practical constraint. Quantization (next) is how you make big models fit.

---

## 3. How It Works — Quantization (the key enabler)

**Quantization** stores each weight with **fewer bits** (e.g., 4-bit integers instead of 16-bit floats), shrinking the model ~4× with only a small quality drop. It's what lets a 70B model run on a single workstation, or a 7B model on a laptop.

```mermaid
graph LR
    F["fp16 weights<br/>16 bits each (big, precise)"] --> Q["4-bit weights<br/>~4× smaller (tiny quality loss)"]
```

| Precision | Size vs fp16 | Quality | Use |
|-----------|-------------|---------|-----|
| fp16/bf16 | 1× | best | servers with lots of VRAM |
| 8-bit (Q8) | ~½ | near-identical | good balance |
| 4-bit (Q4_K_M) | ~¼ | slight loss, usually fine | **most popular for local** |
| 3-bit / 2-bit | ⅛–⅜ | noticeable loss | only if desperate for size |

Common formats you'll see: **GGUF** (llama.cpp/Ollama, CPU+GPU), **GPTQ/AWQ** (GPU-optimized, used by vLLM), **bitsandbytes** (Transformers).

> 💡 **Rule of thumb:** start with a **4-bit (Q4_K_M)** quant — best size/quality trade-off for most local use. Go higher precision only if you measure a quality problem and have the VRAM.

---

## 4. The Tools

### 4.1 Ollama — easiest local start

One command to download + run a model, with a built-in OpenAI-compatible server. Best for laptops, prototyping, simple self-hosting.

```bash
# Install from ollama.com, then:
ollama run llama3.1            # downloads + chats in your terminal
ollama serve                  # runs a local API at http://localhost:11434
```

```python
# Your OpenAI code works unchanged — just change base_url + key:
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
r = client.chat.completions.create(
    model="llama3.1",
    messages=[{"role": "user", "content": "Hello from a local model!"}])
print(r.choices[0].message.content)
```

> 🔑 **The killer feature:** Ollama (and vLLM, LM Studio, etc.) speak the **OpenAI API format**. The code from [note 01](01_OpenAI_API_Mastery.md) runs against a local model by changing only `base_url` and `api_key`. Write once, run anywhere.

### 4.2 llama.cpp — the efficient C++ engine

The engine under Ollama and much of the ecosystem. Runs GGUF models on CPU, GPU, or Apple Silicon (Metal). Use directly when you want maximum control/efficiency or to embed inference in an app.

### 4.3 vLLM — production-grade serving

High-throughput GPU inference server with **PagedAttention** and continuous batching — serves many concurrent users efficiently. The standard for **self-hosting at scale** in production. OpenAI-compatible endpoint.

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct      # OpenAI-compatible at :8000
```

### 4.4 Hugging Face Transformers — the research/dev library

Maximum flexibility for experimentation, custom pipelines, and fine-tuning. Lower-level than the servers above.

```python
from transformers import pipeline
pipe = pipeline("text-generation", model="meta-llama/Llama-3.1-8B-Instruct",
                device_map="auto")
print(pipe("The capital of France is", max_new_tokens=20)[0]["generated_text"])
```

| Tool | Best for | Interface |
|------|----------|-----------|
| **Ollama** | laptops, prototyping, easy self-host | CLI + OpenAI-compatible API |
| **llama.cpp** | efficiency, edge, embedding in apps | CLI / C/Python bindings |
| **vLLM** | high-throughput production serving | OpenAI-compatible server |
| **Transformers** | research, fine-tuning, custom code | Python library |

---

## 5. Code Example — One Codebase, Any Backend

Because everything is OpenAI-compatible, you can make the backend a **config switch** and fail over or A/B between local and hosted models.

```python
from openai import OpenAI

BACKENDS = {
    "openai":  dict(base_url=None, api_key_env="OPENAI_API_KEY", model="gpt-4o-mini"),
    "local":   dict(base_url="http://localhost:11434/v1", api_key="ollama", model="llama3.1"),
    "vllm":    dict(base_url="http://gpu-server:8000/v1", api_key="x", model="meta-llama/Llama-3.1-8B-Instruct"),
}

def make_client(name):
    cfg = BACKENDS[name]
    import os
    key = cfg.get("api_key") or os.environ[cfg["api_key_env"]]
    return OpenAI(base_url=cfg["base_url"], api_key=key), cfg["model"]

def ask(name, prompt):
    client, model = make_client(name)
    r = client.chat.completions.create(
        model=model, messages=[{"role": "user", "content": prompt}])
    return r.choices[0].message.content

print(ask("local", "Summarize self-hosting in one line."))   # private, free
# Swap "local" → "openai" for top quality with zero code changes.
```

> 💡 Libraries like **LiteLLM** generalize this further, giving one interface over 100+ providers (OpenAI, Anthropic, local, Bedrock, etc.) with unified cost tracking and fallbacks.

---

## 6. Common Pitfalls

- ⚠️ **Model doesn't fit in VRAM.** It won't load (or crawls via CPU offload). Check memory math; pick a smaller model or stronger quant.
- ⚠️ **Expecting GPT-4 quality from a 7B model.** Small open models are great for many tasks but not frontier-level. Match model to task difficulty.
- ⚠️ **Using a base model where you need an instruct model.** "Instruct"/"chat" tuned variants follow instructions; raw base models just continue text. Pick the `-Instruct`/`-chat` version.
- ⚠️ **Wrong chat template.** Each model has a specific prompt format; servers usually handle it, but raw Transformers use may need the right template or you get garbage.
- ⚠️ **Underestimating ops cost.** Self-hosting means you handle scaling, uptime, GPU drivers, monitoring, security patches. "Free" model ≠ free system.
- ⚠️ **Over-quantizing.** 2-bit to save memory can tank quality. Prefer 4-bit; test before shipping.
- ⚠️ **Ignoring licenses.** Check each model's license (Llama, Gemma, etc. have terms) before commercial use.

---

## 7. When to Self-Host vs. Use an API

| Self-host (open models) when... | Use an API when... |
|---------------------------------|--------------------|
| ✅ Data can't leave your infra | ✅ You want best quality with zero ops |
| ✅ High, steady volume (cost) | ✅ Volume is modest/spiky |
| ✅ Offline/air-gapped/edge | ✅ Small team, ship fast |
| ✅ Need version pinning / fine-tuning / no lock-in | ✅ You need native vision/tools without setup |
| ✅ You have GPU access + ops capacity | ✅ You lack hardware/ops bandwidth |

> 💡 **Hybrid is common:** use a local model for cheap/high-volume/private tasks and fall back to a frontier API for the hardest queries. The OpenAI-compatible pattern makes this routing trivial.

---

## 8. Exercises 🧪

1. **Run a local model.** Install Ollama, `ollama run llama3.1`, chat in the terminal. Then hit its OpenAI-compatible endpoint from Python (§4.1).
2. **Quantization trade-off.** Pull two quants of the same model (e.g., Q4_K_M and Q8). Compare answer quality, speed (tokens/sec), and RAM use on the same prompt.
3. **VRAM math.** For a 13B model, compute approximate memory at fp16, 8-bit, and 4-bit. Decide which would fit your machine.
4. **Backend switch.** Implement the §5 `ask()` router. Run the *same* prompt against `local` and `openai`; compare quality and latency.
5. **Instruct vs. base.** Prompt a base model and its `-Instruct` sibling with the same instruction. Observe how the base model fails to "follow" it.

---

## 9. Resources 🔗

- 🔗 [Ollama](https://ollama.com/) (free) — the easiest way to run models locally; great model library.
- 🔗 [vLLM Docs](https://docs.vllm.ai/) (free) — production self-hosting and serving at scale.
- 🔗 [llama.cpp (GitHub)](https://github.com/ggerganov/llama.cpp) (free) — the efficient engine + GGUF quantization.
- 🔗 [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) (free) — compare open models before downloading.

---

➡️ **Next:** [04 · Streaming & Real-Time](04_Streaming_And_Real_Time.md) — deliver tokens as they're generated (SSE/WebSockets) for responsive, ChatGPT-style UIs.
