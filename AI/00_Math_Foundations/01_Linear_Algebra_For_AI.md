# 01 · Linear Algebra for AI

> **Goal**: Understand vectors, matrices, dot products, and cosine similarity well enough that the rest of AI feels like applied geometry — not magic.
> **Prerequisites**: High-school algebra. That's it.
> **Time**: ~45 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? Read this section first. No math background needed.*

Imagine you want a computer to understand the **meaning** of words. Computers only understand numbers, so we have to turn each word into a list of numbers. That list of numbers is called a **vector**. For example, the word "cat" might become `[0.2, -0.5, 0.9, ...]`.

Here's the beautiful trick: we arrange these number-lists so that **words with similar meanings get similar numbers**. "Cat" and "kitten" end up with number-lists that are close together; "cat" and "helicopter" end up far apart.

> 🧒 **Everyday analogy:** Think of a map. Every city has GPS coordinates (two numbers: latitude and longitude). Cities that are *close on the map* have *similar coordinates*. AI does the same thing — except instead of 2 numbers for places on Earth, it uses hundreds of numbers to place *meanings* in an imaginary space. Similar meanings sit close together.

**The one idea to take away:** *Meaning becomes geometry.* "How similar are these two things?" becomes "How close are their number-lists?" That single idea powers search engines, recommendations, ChatGPT's memory of your conversation, and almost everything else in this course. This note teaches you the simple math for measuring that closeness.

Don't worry about memorizing formulas. Focus on the *pictures and the intuition*. The formulas are just a precise way to write down what the pictures already show you.

---

## 1. Why This Matters

Everything in modern AI is **numbers arranged in arrays**. A word becomes a list of numbers. An image becomes a grid of numbers. A neural network is a stack of multiplications between arrays of numbers. The branch of math that deals with arrays of numbers is **linear algebra**.

When you read these phrases later, they're *all* linear algebra:

- "The **embedding** of 'cat' is a 1536-dimensional **vector**." → a list of 1536 numbers.
- "We compute the **cosine similarity** between the query and each document." → an angle between two lists of numbers.
- "The attention mechanism is a **weighted sum** of **value vectors**." → multiply and add arrays.
- "The model has 7 **billion parameters**." → 7 billion numbers inside **matrices**.

🔑 **Key intuition**: If you can picture a vector as an arrow in space and understand that "similar things point in similar directions," you already understand 80% of why semantic search and RAG work.

---

## 2. The Core Concept

### 2.1 Scalars, Vectors, Matrices, Tensors

| Name | What it is | Example | Shape |
|------|-----------|---------|-------|
| **Scalar** | a single number | `5.0` | `()` |
| **Vector** | an ordered list of numbers | `[2, 0, 3]` | `(3,)` |
| **Matrix** | a 2D grid of numbers | `[[1, 2], [3, 4]]` | `(2, 2)` |
| **Tensor** | an N-dimensional array | a batch of images | `(N, H, W, C)` |

A **vector** is the star of the show. Picture `[2, 3]` as an arrow starting at the origin `(0,0)` and ending at the point `(2, 3)`:

```
  y
  3 |        • (2,3)
  2 |       /
  1 |      /
  0 +-----------> x
    0  1  2  3
```

A vector has two intuitive properties:
- **Direction** — which way the arrow points (this is where *meaning* lives in embeddings).
- **Magnitude (length)** — how long the arrow is.

### 2.2 Dimensions = Features

A 2D vector lives on a flat plane. A 3D vector lives in space. An **embedding** vector lives in *1536-dimensional space* — you can't picture it, but the math is identical. Each dimension is a "feature" the model learned. You don't need to picture 1536 dimensions; you only need to trust that the same rules (direction, length, angle) apply.

> 💡 Whenever someone says "high-dimensional space," just think: *a vector with a lot of numbers in it, where the same geometry rules hold.*

---

## 3. How It Works (The Operations That Matter)

There are only a handful of operations you'll see over and over.

### 3.1 Vector Addition & Scaling

```mermaid
graph LR
    A["a = [2, 1]"] -->|add| C["a + b = [3, 4]"]
    B["b = [1, 3]"] -->|add| C
```

- **Addition**: add element-by-element. `[2,1] + [1,3] = [3,4]`. Geometrically, put arrows tip-to-tail.
- **Scaling**: multiply every element by a number. `2 * [2,1] = [4,2]`. The arrow gets longer/shorter, same direction.

Famous example: `king − man + woman ≈ queen`. Word embeddings made this literally true with vector arithmetic. That's the "aha" that kicked off modern NLP.

### 3.2 The Dot Product — The Single Most Important Operation

The **dot product** takes two vectors and returns one number:

$$\mathbf{a} \cdot \mathbf{b} = \sum_{i} a_i b_i = a_1 b_1 + a_2 b_2 + \dots + a_n b_n$$

Example: `[2, 0, 3] · [1, 4, 5] = (2)(1) + (0)(4) + (3)(5) = 2 + 0 + 15 = 17`.

**Why you should care**: the dot product measures *how aligned* two vectors are.

- Large positive → they point in similar directions (similar meaning).
- Zero → they're perpendicular (unrelated).
- Negative → they point in opposite directions (opposite meaning).

🔑 **Attention in transformers is literally millions of dot products** measuring "how relevant is each word to each other word."

### 3.3 Vector Length (Norm)

The **length** (or "L2 norm") of a vector is the Pythagorean theorem extended to N dimensions:

$$\|\mathbf{a}\| = \sqrt{a_1^2 + a_2^2 + \dots + a_n^2}$$

Example: `||[3, 4]|| = √(9 + 16) = √25 = 5`.

### 3.4 Cosine Similarity — The Workhorse of Search

Here's the problem with the raw dot product: a long vector can have a big dot product just by being *long*, even if its direction isn't that similar. For comparing **meaning**, we only care about **direction**, not length.

**Cosine similarity** fixes this by dividing the dot product by both lengths — it returns the cosine of the angle between the vectors:

$$\text{cosine\_sim}(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\,\|\mathbf{b}\|}$$

The result is always between **-1 and 1**:

| Cosine similarity | Angle | Meaning |
|-------------------|-------|---------|
| **1.0** | 0° | identical direction → "same meaning" |
| **0.0** | 90° | perpendicular → "unrelated" |
| **-1.0** | 180° | opposite direction → "opposite meaning" |

```mermaid
graph TD
    subgraph "Cosine similarity = how aligned are the arrows?"
    A["'dog'"] -.->|sim 0.8| B["'puppy'"]
    A -.->|sim 0.1| C["'spreadsheet'"]
    end
```

🔑 **This is the entire foundation of semantic search, RAG retrieval, and recommendation systems.** "Find similar documents" = "find vectors with the highest cosine similarity to my query vector."

### 3.5 Matrix Multiplication — How Networks Compute

A neural network layer takes an input vector, multiplies it by a **weight matrix**, and produces an output vector. That's it — a transformation from one space to another.

```
input (3 numbers)  ×  weight matrix (3×2)  =  output (2 numbers)
   [x1 x2 x3]          [[w11 w12]
                        [w21 w22]
                        [w31 w32]]
```

Rule: `(rows × inner) · (inner × cols) = (rows × cols)`. The inner dimensions must match. You don't need to multiply matrices by hand often — but you DO need to recognize that **"the model is just chained matrix multiplications with a squiggle (non-linearity) in between."**

---

## 4. The Math Behind It (Worked Example)

Let's compute cosine similarity between a query and two documents, fully by hand.

- Query `q = [1, 2, 0]`
- Doc A `a = [2, 4, 0]` (proportional to q → should be very similar)
- Doc B `b = [0, 0, 5]` (perpendicular → should be unrelated)

**Query vs Doc A:**
- dot: `(1)(2) + (2)(4) + (0)(0) = 2 + 8 + 0 = 10`
- `||q|| = √(1+4+0) = √5 ≈ 2.236`
- `||a|| = √(4+16+0) = √20 ≈ 4.472`
- cosine = `10 / (2.236 × 4.472) = 10 / 10.0 = 1.0` ✅ perfectly similar

**Query vs Doc B:**
- dot: `(1)(0) + (2)(0) + (0)(5) = 0`
- cosine = `0 / (something) = 0.0` ✅ completely unrelated

This is *exactly* what a vector database does when you search — except over millions of vectors with 1536 dimensions each.

---

## 5. Code Example

```python
import numpy as np

def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    """Cosine similarity between two vectors. Returns a value in [-1, 1]."""
    dot = np.dot(a, b)
    norm_a = np.linalg.norm(a)
    norm_b = np.linalg.norm(b)
    return dot / (norm_a * norm_b)

query = np.array([1, 2, 0])
doc_a = np.array([2, 4, 0])   # same direction
doc_b = np.array([0, 0, 5])   # perpendicular
doc_c = np.array([-1, -2, 0]) # opposite direction

print(cosine_similarity(query, doc_a))  # 1.0   -> identical meaning
print(cosine_similarity(query, doc_b))  # 0.0   -> unrelated
print(cosine_similarity(query, doc_c))  # -1.0  -> opposite

# How a vector DB ranks results: sort docs by similarity, highest first
docs = {"A": doc_a, "B": doc_b, "C": doc_c}
ranked = sorted(docs.items(),
                key=lambda kv: cosine_similarity(query, kv[1]),
                reverse=True)
print(ranked)  # [('A', ...), ('B', ...), ('C', ...)]
```

> 💡 In real systems you never write this by hand — `numpy`, FAISS, or the vector DB does it in optimized C. But knowing what's under the hood means you'll never be confused about *why* a search returned what it did.

---

## 6. Common Pitfalls

- ⚠️ **Confusing dot product with cosine similarity.** Dot product is affected by vector length; cosine is not. For "which is more *similar in meaning*," use cosine (or normalize your vectors first, after which dot product == cosine).
- ⚠️ **Forgetting to normalize.** Many embedding models return *already-normalized* vectors (length 1). For those, dot product == cosine similarity and is faster. Check your model's docs.
- ⚠️ **Dimension mismatch.** You can only compare vectors of the *same* dimensionality. You can't cosine-compare a 1536-dim OpenAI embedding with a 768-dim BGE embedding. Pick one model and stick with it for an index.
- ⚠️ **Thinking high dimensions behave like 2D/3D.** In very high dimensions, almost all random vectors are nearly perpendicular ("the curse of dimensionality"). This is why learned embeddings — which deliberately cluster related concepts — are so valuable.

---

## 7. When to Use / When NOT to Use

| Use this knowledge when... | You can mostly ignore it when... |
|---------------------------|----------------------------------|
| Debugging why semantic search returns weird results | Just calling a high-level RAG framework that hides the math |
| Choosing a distance metric (cosine vs dot vs euclidean) | Doing pure prompt engineering with no retrieval |
| Reasoning about embedding dimensions and storage cost | — |
| Understanding attention, neural nets, and model size | — |

You will *not* be doing matrix multiplication by hand in your job. But you **will** make better decisions (and debug faster) because you understand what the libraries are doing.

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** Two embedding vectors have a cosine similarity of `0.0`. In plain English, what does that say about the meaning of the two pieces of text?

🧪 **Exercise 2 (by hand).** Compute the cosine similarity between `a = [1, 0]` and `b = [1, 1]`. (Hint: the answer is `1/√2 ≈ 0.707`, which corresponds to a 45° angle. Verify it.)

🧪 **Exercise 3 (coding).** Using the `cosine_similarity` function above, create 4 small "word vectors" by hand (e.g., make "dog" and "puppy" point in similar directions, "car" point elsewhere). Confirm the rankings match your intuition.

🧪 **Exercise 4 (coding).** Modify the code to use **Euclidean distance** (`np.linalg.norm(a - b)`) instead of cosine similarity. Note that with distance, *smaller = more similar* (opposite of cosine). Re-rank the docs and observe whether the order changes.

🧪 **Exercise 5 (reasoning).** An embedding model outputs vectors that are already normalized to length 1. Prove to yourself that for such vectors, the dot product equals the cosine similarity. (Hint: what is the denominator in the cosine formula when both lengths are 1?)

---

## 9. Resources

- 🔗 **3Blue1Brown — "Essence of Linear Algebra"** (YouTube series) — the single best visual intuition for vectors, matrices, and dot products. Watch episodes 1-4 and 9. *Free.*
- 🔗 **Khan Academy — Linear Algebra** — for working through problems. *Free.*
- 🔗 **"Mathematics for Machine Learning"** (Deisenroth et al.) — free PDF at [mml-book.github.io](https://mml-book.github.io). Chapter 2-3 cover exactly this. *Free.*
- 🔗 **NumPy documentation** — `np.dot`, `np.linalg.norm` — your practical tools.

---

➡️ **Next:** [02 · Probability & Statistics](02_Probability_And_Statistics.md) — how models deal with uncertainty and why "temperature" is a thing.
