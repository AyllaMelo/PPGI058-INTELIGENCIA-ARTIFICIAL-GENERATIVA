# Ch. 4 · Implementing a GPT model from scratch

How the pieces from the previous chapters — token and positional embeddings (ch. 2) and multi-head attention (ch. 3) — are assembled into a complete **GPT-2** that generates text. We build the architecture layer by layer: normalization, the feed-forward network, shortcut connections, the Transformer block, and finally the full model.

> The figures on this page are from the book (Raschka, *Build a Large Language Model (From Scratch)*). The concrete shapes and parameter counts come from the 124M-parameter configuration used in the [notebook](../practice/03-gpt-and-generation.md).

![A GPT model: on top of the embedding layers, it consists of one or more transformer blocks containing the masked multi-head attention module from chapter 3](figures/fig-4-2-gpt-model-overview.png)

## The GPT-2 configuration

Everything is driven by a small configuration dictionary. These are the values for the smallest GPT-2:

```python
GPT_CONFIG_124M = {
    "vocab_size": 50257,     # BPE vocabulary (tiktoken "gpt2")
    "context_length": 1024,  # maximum number of tokens
    "emb_dim": 768,          # embedding dimension
    "n_heads": 12,           # attention heads
    "n_layers": 12,          # Transformer blocks
    "drop_rate": 0.1,        # dropout
    "qkv_bias": False,       # bias in the Q/K/V projections
}
```

The whole GPT-2 family is the *same* architecture with these numbers scaled up:

| Model | `emb_dim` | `n_layers` | `n_heads` | Parameters |
|---|---|---|---|---|
| Small | 768 | 12 | 12 | 124M |
| Medium | 1024 | 24 | 16 | 355M |
| Large | 1280 | 36 | 20 | 774M |
| XL | 1600 | 48 | 25 | 1558M |

## The big picture

A GPT forward pass is a stack: the token IDs become vectors, flow through `n_layers` identical Transformer blocks that **never change the shape**, and a final linear layer projects each vector back to the vocabulary.

```mermaid
flowchart TB
  A["Token IDs<br/>(batch, tokens)"] --> B["Token embedding + Positional embedding<br/>(batch, tokens, 768)"]
  B --> C["Dropout"]
  C --> D["12 × Transformer block<br/>(shape preserved)"]
  D --> E["Final LayerNorm"]
  E --> F["Linear output head<br/>(batch, tokens, 50257)"]
  F --> G["Logits → next-token probabilities"]
```

Because every block keeps the shape `(batch, tokens, 768)`, the blocks stack like identical Lego pieces — that is what makes the model easy to scale.

The **Dropout** steps (`drop_rate = 0.1`) randomly zero out 10% of the activations *during training only*. This stops the model from relying too much on any single feature and reduces overfitting; it is turned off at inference (`model.eval()`), so it never changes the shape.

## Layer normalization

Deep networks train badly when activations drift to very different scales. **Layer normalization** rescales each token's vector to mean 0 and variance 1, then applies two *learnable* parameters, `scale` and `shift`, so the model can undo the normalization when it helps.

```text
mean = x.mean(dim=-1)
var  = x.var(dim=-1, unbiased=False)
norm = (x - mean) / sqrt(var + eps)     # eps = 1e-5 avoids division by zero
out  = scale * norm + shift
```

Normalizing over the **last** dimension (the 768 features) means each token is normalized independently of the others in the sequence.

![Layer normalization: the outputs (activations) of a layer are rescaled to have a mean of 0 and a variance of 1](figures/fig-4-5-layer-normalization.png)

A tiny worked example on a 3-feature vector:

```text
x    = [2, 4, 6]
mean = 4
var  = ((2−4)² + (4−4)² + (6−4)²) / 3 = 8/3 ≈ 2.667
norm = [(2−4), (4−4), (6−4)] / √2.667 ≈ [−1.22, 0, 1.22]
```

The values keep their relative order but now have mean 0 and variance 1. `scale` (initialized to 1) and `shift` (initialized to 0) then let training adjust this if a different scale works better.

## GELU and the feed-forward network

Inside each block, after attention, every token passes through a small **feed-forward network** (FFN): a linear layer that expands the dimension by 4×, a non-linearity, and a linear layer that projects back.

```text
768 → 3072 → GELU → 3072 → 768
```

![The feed forward network expands the embedding dimension by a factor of 4 and then contracts it back](figures/fig-4-9-feed-forward.png)

The non-linearity is **GELU** (Gaussian Error Linear Unit), not the classic ReLU:

```mermaid
flowchart LR
  subgraph ReLU
    direction TB
    r["Hard cut at 0:<br/>negatives → 0"]
  end
  subgraph GELU
    direction TB
    g["Smooth curve:<br/>lets a little of the<br/>negatives through"]
  end
```

GELU is smooth (differentiable everywhere) and does not kill negative inputs abruptly, which helps gradients flow during training. The approximation GPT-2 uses is:

```text
GELU(x) ≈ 0.5 · x · (1 + tanh[ √(2/π) · (x + 0.044715 · x³) ])
```

Side by side, the difference is clearest for negative inputs — ReLU flattens them all to 0, while GELU lets a little through:

| x | ReLU(x) | GELU(x) |
|---|---|---|
| −2 | 0 | −0.05 |
| −1 | 0 | −0.16 |
| 0 | 0 | 0 |
| 1 | 1 | 0.84 |
| 2 | 2 | 1.95 |

## Shortcut (residual) connections

As a network gets deeper, gradients shrink as they travel back to the early layers — the **vanishing gradient** problem, and the network stops learning. A **shortcut connection** adds the input of a sub-layer back to its output:

```text
x = x + sublayer(x)
```

This gives the gradient a direct path backward and lets the sub-layer learn only the *residual* (the change) instead of the whole transformation. Every Transformer block uses two of them.

The book makes this concrete with a 5-layer network: it measures the average gradient reaching each layer, once without shortcuts and once with them.

| Layer | Mean gradient **without** shortcut | Mean gradient **with** shortcut |
|---|---|---|
| 1 (earliest) | 0.0002 | 0.22 |
| 2 | 0.0001 | 0.21 |
| 3 | 0.0007 | 0.33 |
| 4 | 0.0014 | 0.27 |
| 5 (latest) | 0.0050 | 1.33 |

Without shortcuts the gradient reaching layer 1 is about **1000× smaller** than the one reaching layer 5: the early layers barely learn. With shortcuts the gradient stays healthy all the way back. This is why a 12- or 48-layer GPT is trainable at all.

![A deep network without shortcut connections (left) and with them (right): the shortcut adds a layer's input to its output, keeping the gradients large even in early layers](figures/fig-4-12-shortcut-connections.png)

## The Transformer block

The block wires together everything above. GPT-2 uses **pre-LayerNorm**: normalization comes *before* each sub-layer, and the shortcut carries the un-normalized input. The output keeps the same shape as the input, so blocks can be stacked directly.

The original transformer did the opposite — **post-LayerNorm**, normalizing *after* each sub-layer — which tends to give worse, less stable training dynamics. Moving the normalization to the front is one of the small changes that makes deep GPTs train reliably.

![A transformer block: LayerNorm 1 → masked multi-head attention → dropout → shortcut, then LayerNorm 2 → feed forward → dropout → shortcut](figures/fig-4-13-transformer-block.png)

In code:

```python
# Attention sub-layer, with shortcut
shortcut = x
x = self.norm1(x)
x = self.att(x)
x = self.drop_shortcut(x)
x = x + shortcut
# Feed-forward sub-layer, with shortcut
shortcut = x
x = self.norm2(x)
x = self.ff(x)
x = self.drop_shortcut(x)
x = x + shortcut
```

## Assembling the GPT model and counting parameters

The full model is: the two embedding tables, dropout, the stack of blocks, the final LayerNorm, and the output head.

![The full GPT model: tokenized text → token + positional embeddings → 12 stacked transformer blocks → final LayerNorm → linear output layer](figures/fig-4-15-gpt-architecture.png)

Counting the parameters of the 124M configuration gives a surprise:

| Component | Parameters |
|---|---|
| Token embedding | 38,597,376 |
| Positional embedding | 786,432 |
| 12 × Transformer block | 85,026,816 |
| Final LayerNorm | 1,536 |
| Output head | 38,597,376 |
| **Total** | **163,009,536** |

The model is known as **GPT-2 124M**, but it actually has **163M** parameters. The difference is exactly the output head (38.6M), the same size as the token embedding. In the original GPT-2 these two layers **share their weights** (*weight tying*), so they count only once: `163M − 38.6M ≈ 124M`. The book leaves the two layers separate in the chapter code.

At 4 bytes per parameter (float32), those 163M parameters take about **622 MB** of memory (`163,009,536 × 4 / 1024² ≈ 621.83 MB`) — a sense of how much even the *smallest* GPT-2 weighs.

## Generating text

The untrained model already *generates* — the point here is the **mechanism**, not the quality. Generation is autoregressive: predict the next token, append it, feed the longer sequence back in, repeat.

```mermaid
flowchart LR
  A["Context tokens"] --> B["Model → logits"]
  B --> C["Take the last token's logits"]
  C --> D["argmax → next token id"]
  D --> E["Append to the context"]
  E --> A
```

```python
for _ in range(max_new_tokens):
    idx_cond = idx[:, -context_size:]          # crop to the context window
    logits = model(idx_cond)[:, -1, :]         # logits of the last position
    idx_next = torch.argmax(logits, dim=-1)    # greedy: most likely token
    idx = torch.cat((idx, idx_next), dim=1)    # append and repeat
```

![Generating text one token at a time: starting from "Hello, I am", each iteration predicts the next token and appends it to the context](figures/fig-4-16-text-generation.png)

With random weights the output is word salad (`"Hello, I am Featureiman Byes…"`). Teaching the model to produce meaningful text is the job of **pretraining**, in [chapter 5](05-pretraining.md).

> **In practice:** [notebook 03](../practice/03-gpt-and-generation.md) builds `GPTModel` block by block, generates text without pretraining, and runs architecture ablations — removing LayerNorm, removing the FFN, ReLU instead of GELU, 12 vs. 24 layers.

## The path of a token

To see the full architecture in motion, from text to next-token prediction, open the interactive demo: [The path of a token](https://ll-ms-from-scratch-gray.vercel.app/web/v4/index.html).
