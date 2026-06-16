# 04 · Multimodal Embeddings

> **Goal**: Extend "meaning is geometry" beyond text to **images, audio, and video**. Understand how models like **CLIP** put pictures and their captions into the *same* vector space, how this enables search-by-meaning across modalities, and where it's used in real backend systems.
> **Prerequisites**: [What Are Embeddings](01_What_Are_Embeddings.md), [Text Embedding Models](02_Text_Embedding_Models.md), [Similarity Search Algorithms](03_Similarity_Search_Algorithms.md).
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this first.*

So far, embeddings turned *text* into points on a meaning-map. **Multimodal** embeddings do the same for **images, sounds, and video** — and the clever part is they can put *different kinds of things on the same map.*

> 🧒 **Everyday analogy — one shared map for words and pictures.**
> Imagine a single map where the **word** "golden retriever," a **photo** of a golden retriever, and the **bark sound** of one all land in the *same spot*. Now you can search a pile of photos by *typing words*, because the words and the photos live on the same map — you just look for photos near where the words landed.

That's the superpower: **text can search images, images can search text, audio can search video** — all because they share one vector space where *closeness = same meaning*, regardless of whether something is a word or a picture.

> 💡 **Punchline:** A multimodal model learns to place a thing and its description at the *same location*, no matter the format. "A photo of a cat" (text) and an actual cat photo become neighbors — so cross-format search becomes plain old nearest-neighbor search.

---

## 1. Why This Matters

Most real-world data isn't text — it's images, scanned PDFs, screenshots, audio, video. Multimodal embeddings unlock backend features that pure-text systems can't touch:

- 🖼️ **Text→image search** — "find product photos that look like a *red leather handbag*" with no manual tags.
- 🔎 **Image→image search** — "find visually similar products / duplicate images / this defect."
- 📄 **Multimodal RAG** — answer questions over documents that contain charts, diagrams, and screenshots (not just text).
- 🏷️ **Zero-shot classification** — label images by comparing them to text prompts, *no training needed*.
- 🎧 **Audio/video retrieval** — search a video library by describing a scene in words.

> 🔑 **The same primitive again — embed, then find nearest neighbors — but now the "things" can be any modality.** Everything you learned about [similarity search](03_Similarity_Search_Algorithms.md) applies unchanged.

---

## 2. The Core Concept — A Shared Embedding Space

A multimodal model has **separate encoders** (one per modality) that output into **one shared space**. The training goal: a matching image–text pair should embed to *nearby* points; mismatched pairs to *far* points.

```mermaid
graph LR
    I["🖼️ Image"] --> IE["Image Encoder<br/>(Vision Transformer)"]
    T["📝 'a photo of a dog'"] --> TE["Text Encoder<br/>(Transformer)"]
    IE --> S(("Shared<br/>vector space"))
    TE --> S
    S -.matching pair = close.-> S
```

The breakthrough model is **CLIP** (Contrastive Language–Image Pre-training, OpenAI 2021). Once an image and text live in the same space, comparing them is just **cosine similarity** — exactly like text-to-text.

> ⚠️ **Shared space only exists *within one model family*.** A CLIP image vector and an OpenAI text vector are NOT comparable — they're different spaces. To compare across modalities, both encoders must come from the *same* multimodal model.

---

## 3. How It Works — Contrastive Training (CLIP)

CLIP trained on ~400M (image, caption) pairs scraped from the web. The recipe:

1. Take a **batch** of $N$ image–text pairs.
2. Encode all images → $N$ image vectors; encode all texts → $N$ text vectors.
3. Compute the $N \times N$ similarity matrix (every image vs. every text).
4. The **diagonal** (correct pairs) should be high; everything **off-diagonal** (wrong pairings) should be low.

```mermaid
graph TD
    B["Batch of N image-text pairs"] --> M["N×N similarity matrix"]
    M --> D["✅ Maximize diagonal (true pairs)"]
    M --> O["❌ Minimize off-diagonal (mismatches)"]
```

This is **contrastive learning** (same idea as text embedders in [note 02](02_Text_Embedding_Models.md), §2) but *across modalities*. Each row and column becomes an $N$-way classification: "which text matches this image?" and vice versa. With huge, diverse data, the model learns a general space where visual and linguistic meaning align.

**The payoff — zero-shot classification:** to classify an image among labels {cat, dog, car}, embed the prompts *"a photo of a cat/dog/car"* and the image, then pick the label with highest cosine similarity. **No task-specific training** — hence "zero-shot."

---

## 4. The Math Behind It

CLIP's training loss is a **symmetric cross-entropy** over the similarity matrix. With image embeddings $\mathbf{i}_k$ and text embeddings $\mathbf{t}_k$ (both L2-normalized) and a learned temperature $\tau$:

$$
s_{jk} = \frac{\mathbf{i}_j \cdot \mathbf{t}_k}{\tau}
$$

The image→text loss treats row $j$ as a softmax classification whose correct class is the matching caption $j$:

$$
\mathcal{L}_{\text{i}\to\text{t}} = -\frac{1}{N}\sum_{j=1}^{N} \log \frac{e^{\,s_{jj}}}{\sum_{k=1}^{N} e^{\,s_{jk}}}
$$

The text→image loss is the same over columns, and the total is their average:

$$
\mathcal{L} = \tfrac{1}{2}\left(\mathcal{L}_{\text{i}\to\text{t}} + \mathcal{L}_{\text{t}\to\text{i}}\right)
$$

> 💡 At inference you ignore all this — you just **encode and take cosine similarity**, identical to text embeddings. The fancy loss is only about *how the space was learned*.

---

## 5. Code Example — Zero-Shot Image Search & Classification

`pip install open_clip_torch torch pillow` (or use Hugging Face `transformers`).

```python
import torch, open_clip
from PIL import Image

model, _, preprocess = open_clip.create_model_and_transforms(
    "ViT-B-32", pretrained="laion2b_s34b_b79k")
tokenizer = open_clip.get_tokenizer("ViT-B-32")
model.eval()

# --- Zero-shot classification: which label matches the image? ---
labels = ["a photo of a cat", "a photo of a dog", "a photo of a car"]
image = preprocess(Image.open("mystery.jpg")).unsqueeze(0)
text  = tokenizer(labels)

with torch.no_grad():
    img_vec  = model.encode_image(image)
    txt_vecs = model.encode_text(text)
    img_vec  = img_vec / img_vec.norm(dim=-1, keepdim=True)   # normalize
    txt_vecs = txt_vecs / txt_vecs.norm(dim=-1, keepdim=True)
    sims = (img_vec @ txt_vecs.T).squeeze(0)                  # cosine sims

print(labels[int(sims.argmax())])   # predicted label, no training!

# --- Text -> image search over a gallery ---
# Embed every image in your gallery ONCE (store the vectors in a vector DB),
# embed the text query, then nearest-neighbor search — same as text RAG.
```

> 🔑 **Notice:** image vectors and text vectors are multiplied together directly (`img_vec @ txt_vecs.T`). That only works because CLIP put them in the *same* space. This is the whole point of multimodal embeddings.

---

## 6. The Broader Multimodal Landscape

| Model | Modalities | Notes |
|-------|-----------|-------|
| **CLIP** (OpenAI) / **OpenCLIP** (LAION) | image ↔ text | The foundational one; OpenCLIP is open weights/data. |
| **SigLIP** (Google) | image ↔ text | Sigmoid loss; stronger and more efficient than CLIP. |
| **BLIP-2** | image ↔ text | Adds captioning/VQA via a bridge to an LLM. |
| **ImageBind** (Meta) | image, text, audio, depth, thermal, IMU | **One** space binding *six* modalities. |
| **CLAP** | audio ↔ text | "CLIP for sound" — search audio by description. |
| **Voyage / Cohere multimodal embed** | image ↔ text (API) | Hosted multimodal embeddings for production RAG. |
| **ColPali / ColQwen** | document-page images ↔ text | Embed *rendered PDF pages* directly — great for visual-doc RAG. |

> 💡 **Trend to watch:** for document RAG, **vision-based document embeddings** (ColPali-style) embed the *page image* rather than extracted text — capturing layout, tables, and figures that OCR mangles. Increasingly important for real enterprise docs.

---

## 7. Common Pitfalls

- ⚠️ **Cross-model comparison.** CLIP image vector vs. a *different* model's text vector = meaningless. Same model family only.
- ⚠️ **Prompt phrasing for zero-shot.** CLIP is sensitive to wording. *"a photo of a {label}"* usually beats the bare label. Try **prompt ensembling** (average several phrasings) for accuracy.
- ⚠️ **Domain gap.** CLIP was trained on web images. Medical scans, satellite imagery, or technical diagrams may need a domain-specific or fine-tuned model.
- ⚠️ **Resolution/preprocessing mismatch.** You must use the model's own `preprocess` (resize, normalize). Feeding raw pixels silently degrades quality.
- ⚠️ **Expecting fine detail or text-in-image reading.** CLIP captures *gist*, not OCR. It won't reliably read the text printed inside an image (use a dedicated OCR/vision model).
- ⚠️ **Bias & safety.** Web-trained multimodal models inherit dataset biases. Audit before high-stakes use.

---

## 8. When to Use / When NOT to Use

**Use multimodal embeddings when:**
- ✅ You need to search/match *across* formats (text→image, image→image, audio→text).
- ✅ You want zero-shot image classification/tagging without labeled training data.
- ✅ Building RAG over documents rich in charts, screenshots, or scanned pages.

**Don't reach for them when:**
- ❌ Your data is pure text — a dedicated text embedder will be better and cheaper.
- ❌ You need precise OCR, object coordinates, or pixel-level detail — use specialized vision models.
- ❌ The task needs *generation* (describe/answer about an image) rather than *matching* — that's a vision-language *LLM* (GPT-4o, Gemini, LLaVA), not an embedding model.

---

## 9. Exercises 🧪

1. **Zero-shot classifier.** Run the §5 code on 5 of your own images with 4–5 candidate labels. How many does it get right? Note any confident mistakes.
2. **Prompt sensitivity.** Classify the same image with labels as bare words (`"cat"`) vs. templated (`"a photo of a cat"`) vs. ensembled (average of 3 phrasings). Compare accuracy.
3. **Text→image gallery search.** Embed 20 images, store vectors, then query with text like *"something red"* or *"an outdoor scene."* Inspect the top 3 results.
4. **Image→image dedup.** Embed a set including 2 near-duplicate images. Use cosine similarity to detect the duplicate pair. What threshold separates dupes from merely similar?
5. **Cross-model failure.** Embed an image with CLIP and text with a *text-only* model (e.g., MiniLM). Try to compare them. Observe the nonsense — explaining *why* cements the shared-space concept.

---

## 10. Resources 🔗

- 🔗 [The Illustrated CLIP / OpenAI CLIP blog](https://openai.com/research/clip) (free) — clear intro to the model and zero-shot idea.
- 🔗 [OpenCLIP (GitHub)](https://github.com/mlfoundations/open_clip) (free) — open models + weights you can run today.
- 🔗 [CLIP Paper (Radford et al., 2021)](https://arxiv.org/abs/2103.00020) (free) — the original contrastive image-text method.
- 🔗 [ImageBind (Meta AI)](https://imagebind.metademolab.com/) (free) — six modalities, one space; great for intuition on "binding" senses.

---

🎉 **You've finished Module 03!** You now understand embeddings end-to-end: what they are (meaning → geometry), which models produce them, how to search millions of them fast (HNSW/IVF/PQ), and how to extend the idea across images, audio, and video. These are the building blocks of every retrieval system.

➡️ **Next module:** [04 · Prompt Engineering](../04_Prompt_Engineering/01_Prompting_Fundamentals.md) — now that you can *retrieve* the right context, learn to *instruct* the LLM effectively to use it.
