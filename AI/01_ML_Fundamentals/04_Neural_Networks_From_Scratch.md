# 04 · Neural Networks from Scratch

> **Goal**: Open the black box. Understand neurons, layers, weights, biases, activation functions, and how forward + backward passes turn a pile of numbers into a learning machine — the foundation every transformer and LLM is built on.
> **Prerequisites**: [Module 00](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) (dot products, gradients), [03 · Training & Evaluation](03_Training_Evaluation_Pipeline.md).
> **Time**: ~55 min

---

## 0. In Plain English (Start Here) 🌱

*New to this? "Neural network" sounds scary. It isn't. Here's the gentle version.*

A **neural network** is just a big math function that takes numbers in and gives numbers out — built by connecting up lots of tiny, simple units called **neurons**. Each neuron does something almost laughably simple: it takes some numbers, multiplies each by a "weight" (how much it cares about that input), adds them up, and decides whether to "fire" (pass a signal on).

Stack thousands of these simple units in layers, and — surprisingly — the whole thing can learn to recognize faces, translate languages, or write text.

> 🧒 **Everyday analogy:** Think of a panel of advisors making a decision. Each advisor (neuron) listens to some information, weighs it by how much they trust it, and passes their opinion to the next panel. By the time the opinion reaches the final panel, a complex decision has been made — even though each individual advisor did something simple. A neural network is layers of these "advisors."

The "learning" part is just **adjusting the weights** — how much each neuron trusts each input. At first the weights are random (the network guesses nonsense). Then, using the "rolling downhill" idea from the [Calculus note](../00_Math_Foundations/03_Calculus_And_Optimization.md), we nudge every weight slightly to make the answers less wrong, over and over, until the network is good.

Key words you'll meet, in plain terms:
- **Weights & biases** = the adjustable knobs the network tunes while learning.
- **Activation function** = the little "should I fire or not?" decision in each neuron (what lets networks learn complicated, curvy patterns instead of just straight lines).
- **Forward pass** = feeding input through to get an answer.
- **Backward pass (backpropagation)** = figuring out how to adjust every knob to improve.

This is the foundation that **every** transformer and LLM is built on, so it's worth getting comfortable here.

---

## 1. Why This Matters

A Large Language Model is, at its heart, a very big neural network. If "neural network" is a mysterious phrase to you, every explanation of transformers and attention will feel like magic. After this note, you'll see them as what they are:

> 🔑 **A neural network is just a stack of matrix multiplications interleaved with simple non-linear "squiggle" functions, trained by gradient descent. Nothing more mysterious than that.**

You'll understand *why* networks need non-linearity, what "depth" buys you, what "parameters/weights" physically are, and how the forward pass (predict) and backward pass (learn) work together.

---

## 2. The Core Concept

### 2.1 The Neuron — A Weighted Sum Plus a Squiggle

Inspired loosely by biological neurons, an artificial neuron does three things:

1. **Multiply** each input by a **weight** (importance).
2. **Sum** them up and add a **bias** (a baseline shift).
3. **Squash** the result through an **activation function** (the non-linearity).

$$\text{output} = \sigma\!\left(\sum_i w_i x_i + b\right)$$

```mermaid
graph LR
    x1["x₁"] -->|w1| S(("Σ + b"))
    x2["x₂"] -->|w2| S
    x3["x₃"] -->|w3| S
    S --> A["activation σ"]
    A --> O["output"]
```

The weighted sum `Σ wᵢxᵢ + b` is exactly the [dot product](../00_Math_Foundations/01_Linear_Algebra_For_AI.md) from linear algebra plus a bias. **The weights and biases are the "parameters" the model learns.** When you hear "GPT has 175 billion parameters," those are 175 billion `w` and `b` values.

### 2.2 Layers — Neurons Working in Parallel

Stack many neurons side-by-side and you get a **layer**. Chain layers and you get a **network**:

```mermaid
graph LR
    subgraph Input
    I1(("x₁"))
    I2(("x₂"))
    end
    subgraph "Hidden Layer 1"
    H1(("●"))
    H2(("●"))
    H3(("●"))
    end
    subgraph "Hidden Layer 2"
    G1(("●"))
    G2(("●"))
    end
    subgraph Output
    O1(("ŷ"))
    end
    I1 --> H1
    I1 --> H2
    I1 --> H3
    I2 --> H1
    I2 --> H2
    I2 --> H3
    H1 --> G1
    H1 --> G2
    H2 --> G1
    H2 --> G2
    H3 --> G1
    H3 --> G2
    G1 --> O1
    G2 --> O1
```

- **Input layer**: your features (e.g., pixel values, token embeddings).
- **Hidden layers**: where the "learning" happens — each layer transforms the representation. "Deep" learning = many hidden layers.
- **Output layer**: the prediction (a class probability, a number, the next-token distribution).

This fully-connected structure is called a **Multi-Layer Perceptron (MLP)** or "feed-forward network." 🔑 **Transformers are mostly MLPs with attention layers sprinkled in** — so this *is* the core building block.

### 2.3 Why Non-Linearity Is Essential

Here's a subtle but crucial point: if neurons only did weighted sums (linear operations), stacking 100 layers would be **mathematically equivalent to a single layer** — because a chain of linear functions is just another linear function. You'd gain nothing from depth.

The **activation function** (the squiggle) breaks linearity, letting the network model complex, curvy relationships.

```mermaid
graph TD
    subgraph "Without activation"
    A["Linear → Linear → Linear<br/>= still just a straight line<br/>(can't learn complex patterns)"]
    end
    subgraph "With activation"
    B["Linear → squiggle → Linear → squiggle<br/>= can bend, curve, model anything<br/>(universal approximator)"]
    end
```

Common activation functions:

| Function | Shape | Notes |
|----------|-------|-------|
| **ReLU** `max(0, x)` | flat then linear | The workhorse — fast, simple, default for most layers |
| **Sigmoid** `1/(1+e⁻ˣ)` | S-curve 0→1 | Squashes to a probability; used in old nets & gates |
| **Tanh** | S-curve −1→1 | Like sigmoid but centered at 0 |
| **GELU** | smooth ReLU | Used inside transformers/GPT |
| **Softmax** | normalizes to a distribution | Final layer for classification & next-token (see [Probability note](../00_Math_Foundations/02_Probability_And_Statistics.md)) |

🔑 **ReLU is the default because it's dead simple (`max(0,x)`), computationally cheap, and avoids the "vanishing gradient" problem that plagued sigmoid/tanh in deep networks.**

---

## 3. How It Works (Forward Pass + Backward Pass)

Training a neural network is a loop of two passes:

```mermaid
graph LR
    A["FORWARD PASS<br/>input → layers → prediction"] --> B["Compute LOSS<br/>(how wrong?)"]
    B --> C["BACKWARD PASS (backprop)<br/>compute gradients layer by layer"]
    C --> D["UPDATE weights<br/>(gradient descent step)"]
    D --> A
```

### 3.1 Forward Pass — Making a Prediction

Data flows left to right. Each layer computes `activation(weights · inputs + bias)` and passes the result to the next layer. The final layer emits a prediction. This is just repeated matrix multiplication and activation — fast and parallelizable (hence GPUs).

### 3.2 Backward Pass — Learning from the Mistake

1. Compute the **loss** (e.g., [cross-entropy](../00_Math_Foundations/04_Information_Theory_Basics.md)) comparing prediction to the true answer.
2. **Backpropagation** ([the chain rule](../00_Math_Foundations/03_Calculus_And_Optimization.md)) computes how much each weight contributed to the error — working backward from output to input.
3. **Gradient descent** nudges every weight in the direction that reduces loss.

Repeat over many batches and epochs, and the weights converge to values that make good predictions. 🔑 **Forward = predict, Backward = learn. That two-step loop, repeated billions of times, is all of deep learning.**

### 3.3 What "Depth" Buys You

Each layer learns increasingly abstract features. In an image network:
- Layer 1: edges and colors.
- Layer 2: textures and corners.
- Layer 3: shapes (eyes, wheels).
- Layer 4: whole objects (faces, cars).

In a language model, deeper layers capture increasingly abstract linguistic structure — from word forms, to syntax, to meaning, to reasoning patterns. **Depth = hierarchy of abstraction.**

---

## 4. The Math Behind It (One Neuron, Concretely)

Consider one neuron with two inputs, ReLU activation:
- Inputs: `x = [1.0, 2.0]`, weights `w = [0.5, -1.0]`, bias `b = 0.5`.
- Weighted sum: `(1.0)(0.5) + (2.0)(-1.0) + 0.5 = 0.5 - 2.0 + 0.5 = -1.0`.
- ReLU: `max(0, -1.0) = 0`. → This neuron outputs **0** (it's "off" for this input).

Change the input to `x = [3.0, 0.5]`:
- Weighted sum: `(3.0)(0.5) + (0.5)(-1.0) + 0.5 = 1.5 - 0.5 + 0.5 = 1.5`.
- ReLU: `max(0, 1.5) = 1.5`. → This neuron "fires" with strength 1.5.

🔑 **A neuron is a tiny pattern detector: it fires when its particular weighted combination of inputs is positive enough.** Millions of these, layered, can detect arbitrarily complex patterns.

---

## 5. Code Example

A complete, tiny neural network in pure NumPy that learns **XOR** — a problem famously *impossible* for a single linear neuron, which proves why we need hidden layers + non-linearity.

```python
import numpy as np
np.random.seed(0)

# XOR: output is 1 only when inputs differ. NOT linearly separable!
X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=float)
y = np.array([[0], [1], [1], [0]], dtype=float)

def sigmoid(z):  return 1 / (1 + np.exp(-z))
def dsigmoid(a): return a * (1 - a)   # derivative, given the activation

# Network: 2 inputs -> 4 hidden neurons -> 1 output
W1 = np.random.randn(2, 4); b1 = np.zeros((1, 4))
W2 = np.random.randn(4, 1); b2 = np.zeros((1, 1))
lr = 0.5

for epoch in range(5000):
    # ---- forward pass ----
    h = sigmoid(X @ W1 + b1)          # hidden layer activations
    out = sigmoid(h @ W2 + b2)        # output prediction

    # ---- loss (mean squared error) ----
    loss = np.mean((out - y) ** 2)

    # ---- backward pass (backprop via chain rule) ----
    d_out = (out - y) * dsigmoid(out)
    d_h   = (d_out @ W2.T) * dsigmoid(h)

    # ---- gradient descent update ----
    W2 -= lr * h.T @ d_out;  b2 -= lr * d_out.sum(0, keepdims=True)
    W1 -= lr * X.T @ d_h;    b1 -= lr * d_h.sum(0, keepdims=True)

    if epoch % 1000 == 0:
        print(f"epoch {epoch:4d}  loss={loss:.4f}")

print("\nPredictions (should be ~0,1,1,0):")
print(np.round(sigmoid(sigmoid(X @ W1 + b1) @ W2 + b2), 2).ravel())
```

Output:
```
epoch    0  loss=0.2806
epoch 1000  loss=0.1402
epoch 2000  loss=0.0103
epoch 3000  loss=0.0035
epoch 4000  loss=0.0019
Predictions (should be ~0,1,1,0):
[0.04 0.96 0.96 0.04]
```

> 💡 This ~25-line network contains *everything*: weights, biases, forward pass, a non-linear activation, a loss, backpropagation, and gradient descent. An LLM is the same machinery scaled up by a factor of a billion and with attention layers added. **You now understand the core of deep learning.**

---

## 6. Common Pitfalls

- ⚠️ **Forgetting non-linearity.** Without activation functions, depth is pointless — the whole network collapses to a single linear transform.
- ⚠️ **Vanishing/exploding gradients.** In very deep nets, gradients can shrink to ~0 or blow up. ReLU, normalization layers, and residual connections (used in transformers!) fix this.
- ⚠️ **Bad weight initialization.** Start all weights at 0 and every neuron learns the same thing ("symmetry"). Random initialization breaks symmetry.
- ⚠️ **Learning rate too high/low.** Same as in [the optimization note](../00_Math_Foundations/03_Calculus_And_Optimization.md) — too high diverges, too low crawls.
- ⚠️ **Thinking more layers always = better.** Deeper networks need more data and are harder to train. Depth helps only up to a point for a given problem.

---

## 7. When to Use / When NOT to Use

| Understand this deeply when... | You can stay high-level when... |
|-------------------------------|--------------------------------|
| Fine-tuning models (you'll set learning rates, watch loss) | Only calling inference APIs |
| Debugging why training won't converge | Pure prompt/RAG work |
| Reading the transformer paper (next module) | — |
| Explaining to stakeholders what "parameters" are | — |
| Reasoning about model size, cost, and latency | — |

You won't implement backprop at work (frameworks do it). But this mental model makes transformers — and every "the model learned X" claim — concrete instead of mystical.

---

## 8. Exercises

🧪 **Exercise 1 (conceptual).** In one sentence each: what is a weight, a bias, and an activation function?

🧪 **Exercise 2 (by hand).** A neuron has weights `[2, -1]`, bias `1`, ReLU activation. Compute its output for input `[1, 1]` and for input `[0, 3]`.

🧪 **Exercise 3 (reasoning).** Explain why a single neuron (no hidden layer) cannot solve XOR, but a network with one hidden layer can. (Hint: linear separability.)

🧪 **Exercise 4 (coding).** Modify the XOR network to use **ReLU** in the hidden layer instead of sigmoid (keep sigmoid on the output). Does it still learn XOR? Compare convergence speed.

🧪 **Exercise 5 (scenario).** Someone says "we made the model better by adding 50 more layers." Give two reasons this might *not* help, and one thing you'd check first.

---

## 9. Resources

- 🔗 **3Blue1Brown — "Neural Networks" series (4 episodes)** — *the* canonical visual explanation. Watch all four. *Free.*
- 🔗 **Andrej Karpathy — "Neural Networks: Zero to Hero" (micrograd & makemore)** on YouTube — builds neural nets and backprop from absolute scratch in Python. *Free, world-class.*
- 🔗 **TensorFlow Playground** ([playground.tensorflow.org](https://playground.tensorflow.org)) — interactively train a neural net in your browser; watch it learn. *Free, do this!*
- 🔗 **"Neural Networks and Deep Learning"** by Michael Nielsen — free online book. *Free.*

---

➡️ **Next:** [05 · Deep Learning Architectures](05_Deep_Learning_Architectures.md) — CNNs, RNNs, LSTMs, and why their limitations set the stage for transformers.
