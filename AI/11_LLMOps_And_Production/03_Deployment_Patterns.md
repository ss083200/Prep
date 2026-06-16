# 03 · Deployment Patterns

> **Goal**: Understand the architectural choices for *serving* LLM applications in production — the big fork between **API providers** and **self-hosting**, how serverless and GPU inference servers work, what an inference server (vLLM/TGI) actually does (batching, KV cache, paged attention), and how to choose. You'll learn the trade-offs of cost, control, latency, and ops so you can pick a deployment that fits your constraints.
> **Prerequisites**: [Open Source & Local Models](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md), [LLM APIs](../05_LLM_APIs_And_Integration/01_OpenAI_API_Mastery.md), [Observability](02_Observability_And_Tracing.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

There are two fundamentally different ways to run an LLM in your product. **Option 1: call someone else's** — OpenAI, Anthropic, etc. host the model; you make an API call. Simple, no GPUs, pay per token. **Option 2: host the model yourself** — you run an open model (Llama, Mistral) on your own GPUs. More control and privacy, potentially cheaper at scale, but now *you* own the hard problems of GPU serving. Most products start with Option 1 and move parts to Option 2 only when cost, privacy, or control demand it.

> 🧒 **Everyday analogy — ride-share vs owning a car.**
> **API provider** = ride-share (Uber): no car to buy or maintain, you pay per trip, someone else handles everything. Perfect to start. **Self-hosting** = owning a car: cheaper per mile if you drive a lot, full control over where you go and your privacy, but you handle insurance, fuel, parking, and repairs (the GPU ops). You buy a car when ride-share gets too expensive or doesn't go where you need.

> 💡 **Punchline:** The core decision is **API provider vs self-host**. APIs win on speed-to-ship and zero ops; self-hosting (via inference servers like **vLLM**/**TGI** on GPUs) wins on cost-at-scale, privacy, and control — at the price of running GPU infrastructure. Serverless sits in between for the non-GPU parts.

---

## 1. Why This Matters

- 💵 **Deployment choice dominates cost & latency.** Per-token API pricing vs GPU rental have very different economics at different scales.
- 🔐 **Data & compliance.** Some data can't leave your infrastructure; self-hosting (or a VPC/private deployment) may be mandatory ([Note 05](05_Security_OWASP_LLM.md)).
- 🎛️ **Control.** Self-hosting lets you run [fine-tuned](../10_Fine_Tuning_Theory/02_Fine_Tuning_Methods.md)/custom models, pin versions, and avoid provider deprecations.
- ⚙️ **Ops burden is real.** GPU serving (memory, batching, autoscaling, drivers) is genuinely hard. Choosing it has lasting engineering cost.

> 🔑 **There's no universally "right" deployment — only the right fit for your scale, data sensitivity, and team.** This note gives you the map to choose.

---

## 2. The Core Concept — The Deployment Spectrum

```text
MANAGED API ───────────► SERVERLESS GPU ───────► DEDICATED GPU (self-host)
OpenAI/Anthropic/etc.    on-demand GPU runtime    your own GPU instances
zero infra, per-token    pay-per-use, cold starts  always-on, max control
fastest to ship          mid control/cost          lowest $/token at scale
```

| Pattern | You manage | Pay for | Best when |
|---------|-----------|---------|-----------|
| **Managed API** | nothing (just calls) | tokens | starting out, variable load, no GPU team |
| **Serverless / on-demand GPU** | model + container | usage (per-second) | spiky traffic, open models, avoid idle cost |
| **Dedicated GPU serving** | full stack (GPUs, server, scaling) | reserved GPUs | high steady volume, privacy, custom models |

A second axis is **where the app logic runs** (separate from the model):
- **Serverless functions** (AWS Lambda, Cloud Run) — great for the *orchestration* code (RAG glue, API routing) since LLM calls are I/O-bound waits; scale to zero, pay per request. ⚠️ watch timeouts for long [streaming](../05_LLM_APIs_And_Integration/04_Streaming_And_Real_Time.md) responses.
- **Containers/servers** (always-on) — for steady traffic, websockets/streaming, or when you self-host the model.

> 💡 **Separate two decisions:** (1) how you run the *model* (API vs self-host), and (2) how you run your *app code* (serverless vs container). They're independent.

---

## 3. How It Works — Self-Hosting & The Inference Server

If you self-host, you don't just `python model.py` — you run a dedicated **inference server** that makes GPU serving efficient. Naive serving (one request at a time) wastes the GPU horribly; inference servers add the optimizations that make it economical.

```mermaid
graph LR
    R1[req 1] --> Q[Inference server<br/>vLLM / TGI]
    R2[req 2] --> Q
    R3[req 3] --> Q
    Q -->|continuous batching| G[GPU: model weights<br/>+ KV cache]
    G --> O[streamed tokens back per request]
```

What an inference server (vLLM, Hugging Face TGI, TensorRT-LLM, SGLang) provides:
- **Continuous (dynamic) batching** — merge many users' requests into one GPU batch, and swap requests in/out as they finish, keeping the GPU busy. This is the biggest throughput win.
- **KV-cache management & PagedAttention** — the model caches per-token attention state (KV cache); vLLM's *PagedAttention* manages it like OS paging so memory isn't wasted, enabling far more concurrent requests.
- **Streaming** — token-by-token output (SSE) for responsive UIs.
- **OpenAI-compatible API** — expose `/v1/chat/completions` so your app code is identical to calling OpenAI (just change `base_url`).
- **Quantization support** — serve [quantized](../05_LLM_APIs_And_Integration/03_Open_Source_And_Local_Models.md) models to fit bigger models on fewer GPUs.

```text
Why batching matters (intuition):
  1 request   → GPU ~5% utilized (mostly idle waiting on memory)
  32 batched  → GPU ~90% utilized → ~many× more tokens/sec/$  
```

> 🔑 **The inference server is what makes self-hosting viable.** Continuous batching + paged KV cache turn an idle, expensive GPU into a high-throughput one. Never self-host by looping a model call.

---

## 4. The Mechanism — Choosing a Deployment

```mermaid
graph TD
    A[Need to serve an LLM] --> B{Data must stay<br/>on your infra?}
    B -->|yes| SH[Self-host on GPUs<br/>vLLM/TGI in your VPC]
    B -->|no| C{High, steady volume<br/>where API $ hurts?}
    C -->|no / early stage| API["Managed API - ship fast"]
    C -->|yes| D{Have GPU/ML ops capacity?}
    D -->|no| API2[Managed API or<br/>managed open-model host]
    D -->|yes| E{Traffic spiky?}
    E -->|yes| SS[Serverless GPU<br/>scale-to-zero]
    E -->|steady| SH2[Dedicated GPU serving<br/>reserved instances]
```

The economic crossover (simplified):

$$\text{Self-host wins when } \underbrace{\text{GPU cost}/\text{month}}_{\text{fixed}} < \underbrace{\text{tokens}/\text{month} \times \text{API price}/\text{token}}_{\text{variable}}$$

Below the crossover, APIs are cheaper *and* simpler; above it (high steady volume), reserved GPUs amortize and self-hosting can be dramatically cheaper per token — *if* you achieve high GPU utilization via batching.

**Pragmatic middle grounds:** managed *open-model* hosts (Together, Fireworks, Anyscale, Bedrock, Vertex) and serverless GPU platforms (Modal, RunPod, Replicate) give you open/custom models **without** running raw GPU infra — often the best of both.

> 💡 **Start with a managed API. Move to (managed) self-hosting when volume, privacy, or model-control needs cross the line — and prefer managed open-model hosts before raw GPU ops.**

---

## 5. Code Example — Self-Hosting with vLLM (OpenAI-compatible)

The beauty: serve an open model with an OpenAI-compatible endpoint, then your app code barely changes.

```bash
# --- 1. Launch an inference server (vLLM) serving an open model ---
pip install vllm
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-3.1-8B-Instruct \
    --quantization awq \                 # quantized to fit on a smaller GPU
    --max-model-len 8192 \
    --port 8000
# vLLM now exposes an OpenAI-compatible API at http://localhost:8000/v1
# with continuous batching + PagedAttention handling concurrency for you.
```

```python
# --- 2. Your app code: identical to OpenAI, just point base_url at vLLM ---
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",   # ← the ONLY change vs hosted OpenAI
    api_key="not-needed-for-local",
)

resp = client.chat.completions.create(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[{"role": "user", "content": "Explain continuous batching in one line."}],
    stream=True,                            # streaming works the same way
)
for chunk in resp:
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

> 💡 Because vLLM speaks the OpenAI API, you can **develop against hosted OpenAI and switch to self-hosted by changing `base_url`** — and vice versa. This makes the API-vs-self-host decision reversible and lets you A/B providers easily.

---

## 6. Common Pitfalls

- ⚠️ **Self-hosting too early.** Running GPUs before you have the volume to justify it burns money and engineering time. Start with an API.
- ⚠️ **Naive self-hosting.** Looping a raw `model.generate()` per request wastes the GPU. Always use an inference server (vLLM/TGI) for batching.
- ⚠️ **Underestimating GPU ops.** Drivers, OOM errors, autoscaling cold starts, and capacity shortages are real, ongoing work. Budget for it or use a managed host.
- ⚠️ **Serverless timeouts on streaming.** Long LLM responses can exceed function timeouts/buffering. Use streaming-friendly runtimes or always-on containers for long generations.
- ⚠️ **Ignoring cold starts.** Loading a multi-GB model into GPU memory takes time; scale-to-zero serverless GPU adds latency on the first request. Keep warm instances for latency-sensitive paths.
- ⚠️ **No utilization monitoring.** Self-hosting is only cheap at *high GPU utilization*. Underused reserved GPUs are more expensive than the API. Measure it ([Note 02](02_Observability_And_Tracing.md)).
- ⚠️ **Vendor lock-in assumptions.** Build behind the OpenAI-compatible interface so you can switch providers/self-host without rewriting.

---

## 7. When to Use / When NOT to Use

| Situation | Deployment |
|-----------|-----------|
| Early stage / prototyping | **Managed API** |
| Variable or low volume | **Managed API** or serverless GPU |
| High steady volume, cost-sensitive | **Dedicated GPU** self-hosting (vLLM/TGI) |
| Strict data residency / privacy | **Self-host in your VPC** (or private API deployment) |
| Custom/fine-tuned open model | self-host or **managed open-model host** |
| Spiky traffic, want open model, no GPU team | **serverless GPU** / managed open-model host |

**Don't self-host raw GPUs when:** ❌ volume is low/variable; ❌ you lack ML-ops capacity; ❌ a managed open-model host meets your privacy needs with far less work.

> 🔑 **Default to managed APIs; graduate to (managed) self-hosting when economics, privacy, or model control justify it — and always serve open models through a real inference server behind an OpenAI-compatible interface.**

---

## 8. Exercises 🧪

1. **Crossover math.** Estimate your monthly tokens. Compare API cost vs renting a GPU that serves your model. Where's your crossover point?
2. **Run vLLM.** Serve a small open model with vLLM locally. Point the OpenAI SDK at it by changing `base_url`. Confirm streaming works.
3. **Batching effect.** Send 1 request, then 20 concurrent requests to your vLLM server. Observe throughput (tokens/sec) — does batching help?
4. **Reversibility.** Refactor an app so the model endpoint is a single config value. Switch between hosted OpenAI and local vLLM without code changes.
5. **Decide.** For (a) a weekend demo, (b) a healthcare app with PHI, (c) a high-traffic consumer app — pick a deployment pattern and justify it.

---

## 9. Resources 🔗

- 🔗 [vLLM Documentation](https://docs.vllm.ai/) (free, OSS) — PagedAttention, continuous batching, OpenAI-compatible serving.
- 🔗 [Hugging Face TGI](https://huggingface.co/docs/text-generation-inference) (free, OSS) — production inference server.
- 🔗 [vLLM: PagedAttention paper (Kwon et al., 2023)](https://arxiv.org/abs/2309.06180) (free) — why KV-cache paging boosts throughput.
- 🔗 [Modal / RunPod / Replicate docs](https://modal.com/docs) (free tiers) — serverless GPU deployment without raw infra.

---

➡️ **Next:** [04 · Cost Optimization](04_Cost_Optimization.md) — once it's deployed, make it cheap: prompt compression, caching layers, model routing, and the token economics of production LLM apps.
