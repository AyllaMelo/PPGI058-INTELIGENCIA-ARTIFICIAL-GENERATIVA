# Extra · Parameters, scale and other families

Where GPT-2's configuration numbers come from, how parameters and memory scale from GPT-2 Small (124M) to GPT-3 (175B), the three meanings of "bias" alongside gradients, and how the same decoder-only foundation evolves into Llama, Qwen3, Gemma 3, and modern frontier models.

**Main topics**

- The four GPT-2 sizes (Small, Medium, Large, XL) and why 124M is actually 163M without weight tying.
- Where each hyperparameter and parameter lives: attention (`4·d²`) vs. the feed-forward network (`8·d²`).
- Width vs. depth scaling, memory budgets (`float32` vs. AdamW training), and Chinchilla scaling laws.
- Bias (linear `+ b`, data/social bias) and gradients (`∇L`).
- From GPT-2 to modern families: RMSNorm, RoPE, SwiGLU, GQA, MoE, and closed models.

> This extra note bridges the architecture in [chapter 4](04-implementing-a-gpt-model.md) and pretraining in [chapter 5](05-pretraining.md) of Sebastian Raschka's *Build a Large Language Model (From Scratch)* with the experiments in [notebook 07](../practice/07-parameters.md).

## The four GPT-2 sizes

In chapters 4 and 5 of the book, the entire GPT-2 family uses the exact same `GPTModel` code — only four configuration numbers change (`emb_dim`, `n_layers`, `n_heads`, and therefore parameter count), while `vocab_size = 50,257` and `context_length = 1,024` stay fixed:

| Model | `emb_dim` | `n_layers` | `n_heads` | `head_dim` | Total params (no tying) | Tied params (official name) | Embeddings | Transformer blocks | `float32` weights | Adam training (approx.) |
|---|---|---|---|---|---|---|---|---|---|---|
| GPT-2 Small | 768 | 12 | 12 | 64 | 163.0M | **124.4M** | 39.4M | 85.0M | 0.7 GB | 2.6 GB |
| GPT-2 Medium | 1,024 | 24 | 16 | 64 | 406.2M | **354.7M** | 52.5M | 302.2M | 1.6 GB | 6.5 GB |
| GPT-2 Large | 1,280 | 36 | 20 | 64 | 838.2M | **773.9M** | 65.6M | 708.2M | 3.4 GB | 13.4 GB |
| GPT-2 XL | 1,600 | 48 | 25 | 64 | 1,637.8M | **1,557.4M** | 82.0M | 1,475.3M | 6.6 GB | 26.2 GB |

Three patterns stand out immediately:

1. **Weight tying explains the names:** as introduced in [chapter 4](04-implementing-a-gpt-model.md#assembling-the-gpt-model-and-counting-parameters), the original GPT-2 shares weights between the token embedding table (`tok_emb`) and the final output projection (`out_head`). Subtracting `out_head` turns `163.0M` into `124.4M`, `406.2M` into `354.7M`, `838.2M` into `773.9M`, and `1,637.8M` into `1,557.4M`.
2. **`head_dim` is always 64:** OpenAI scaled width (`emb_dim`) and depth (`n_layers`) together while keeping `emb_dim / n_heads = 64` across every model (`768 / 12`, `1024 / 16`, `1280 / 20`, `1600 / 25`).
3. **Embeddings shrink as a share of the model:** in GPT-2 Small, embeddings account for ~30% of the tied model (`39.4M / 124.4M`). In GPT-2 XL, they are only ~5% (`82.0M / 1,557.4M`) — almost all parameters live inside the stacked Transformer blocks.

## Where do these numbers come from?

GPT-2's hyperparameters are not arbitrary magic numbers; they are engineering choices inherited from earlier Transformers and constrained by 2019 GPU memory:

| Hyperparameter | Value | Origin and rationale |
|---|---|---|
| `vocab_size` | `50,257` | `256` raw byte tokens + `50,000` BPE merges + `1` special `<|endoftext|>` token (ch. 2). |
| `context_length` | `1,024` | Double GPT-1's `512`; self-attention memory grows as `O(n²)` with sequence length `n`, so `1,024` was what fit comfortably on 2019 hardware. |
| `emb_dim`, `n_layers`, `n_heads` | `768`, `12`, `12` | Inherited from GPT-1 and BERT-base (scaled up from the original Transformer base width of `512`). |
| FFN hidden size | `4 × emb_dim` | Ratio from the original 2017 Transformer (`512 → 2,048`), giving `768 → 3,072` in GPT-2 Small. |
| Step-up sizes | 355M, 774M, 1.5B | Chosen empirically to study scaling (~2–3× parameters per step) while holding `head_dim = 64`. |

Later **scaling laws** formalized how to balance model size and dataset size under a fixed compute budget: Kaplan et al. (2020) studied power-law loss scaling, and Hoffmann et al. (2022, **Chinchilla**) showed that compute-optimal pretraining uses roughly **20 training tokens per parameter** (for example, a 7B model trained on ~140B tokens, though modern models often over-train far beyond Chinchilla-optimal ratios to keep inference cheap).

### Parameter anatomy of GPT-2 Small

Inside each Transformer block of width `d = emb_dim`, almost every parameter sits in dense matrix multiplications:

- **Multi-head attention (`≈ 4·d²` per block):** four `d × d` projections — `W_Q`, `W_K`, `W_V`, and `out_proj`. For `d = 768`, that is `4 × 768² ≈ 2.36M` parameters per block (`28.3M` across 12 blocks).
- **Feed-forward network (`≈ 8·d²` per block):** an expansion `d → 4d` plus a contraction `4d → d`. For `d = 768`, that is `2 × 768 × 3072 ≈ 4.72M` parameters per block (`56.7M` across 12 blocks) — **twice the size of attention**. Most of a Transformer's factual "memory" lives in these FFN layers.
- **LayerNorms (`4·d` per block + `2·d` final):** just `scale` and `shift` vectors (`1,536` parameters in `final_norm`), negligible compared to the linear layers.

```mermaid
flowchart LR
  M["GPT-2 Small<br/>(163.0M untied / 124.4M tied)"] --> E["Token + Pos Embeddings<br/>39.4M (shared w/ out_head)"]
  M --> B["12 × Transformer Blocks<br/>85.0M (~7.09M per block)"]
  M --> O["Output Head<br/>38.6M (tied in original)"]
  B --> A["Attention: ~4·d²<br/>2.36M / block"]
  B --> F["FFN: ~8·d²<br/>4.72M / block"]
```

Counting a single block (`≈ 12·d²`) gives a fast mental rule for any dense decoder Transformer:

```text
total_params ≈ 12 · n_layers · d² + vocab_size · d
GPT-2 Small  ≈ 12 · 12 · 768² + 50,257 · 768 ≈ 84.9M + 38.6M ≈ 123.5M   (124.4M exact with pos_emb + biases)
```

## Scaling: width vs. depth and reaching GPT-3

From the block formula `12 · n_layers · d²`, scaling **width** and scaling **depth** behave very differently:

- **Multiplying depth (`n_layers`) by `k`** multiplies block parameters by **`k`** (linear growth).
- **Multiplying width (`emb_dim` and `n_heads`) by `k`** multiplies block parameters by **`k²`** (quadratic growth, because every weight matrix is `d × d` or `d × 4d`).

If you take GPT-2 Small (`124.4M` tied / `163.0M` untied) and scale dimensions by **3×**:

| Configuration | Total params (no tying) | Tied params | `float32` weights | Adam training (approx.) |
|---|---|---|---|---|
| GPT-2 Small (baseline) | 163.0M | 124.4M | 0.7 GB | 2.6 GB |
| `n_layers × 3` (36 layers) | 333.1M | 294.5M | 1.3 GB | 5.3 GB |
| `emb_dim × 3` (2,304 dims, 36 heads) | 998.6M | 882.8M | 4.0 GB | 16.0 GB |
| Both `× 3` | 2,528.0M | 2,412.2M | 10.1 GB | 40.4 GB |
| **GPT-3 175B** (`emb_dim=12,288`, `96` layers, `96` heads, `ctx=2,048`) | **175,218.3M** | **174,600.7M** | **700.9 GB** | **2,803.5 GB** |

### Why training needs ~4× more memory than inference

Storing weights in standard `float32` takes **4 bytes per parameter**. During training with `AdamW`, however, each trainable parameter requires roughly **16 bytes** before even counting batch activations:

1. **Weights:** 4 bytes (`float32`)
2. **Gradients:** 4 bytes (computed by `loss.backward()`)
3. **Adam first moment (`m`, running mean of gradients):** 4 bytes
4. **Adam second moment (`v`, running mean of squared gradients):** 4 bytes

That is why GPT-3 175B needs **~700 GB** just to hold its weights in `float32` and **~2.8 TB** for optimizer states alone (which is why large-scale training relies on mixed precision like `bfloat16` and distributed sharding across hundreds or thousands of GPUs). On a laptop, we can still inspect GPT-3's exact tensor shapes and parameter counts using PyTorch's `meta` device, which tracks shapes without allocating RAM:

```python
with torch.device("meta"):
    model = GPTModel(gpt3_config)
```

## Bias and gradient

When studying LLMs, the word **bias** and the concept of **gradients** come up in different places that are easy to mix up:

### 1. The bias term (`+ b` in `y = Wx + b`)

A linear layer computes `y = x·Wᵀ + b`, where `b` is an additive learnable vector. In Raschka's book:

- Chapter 4 initializes `GPT_CONFIG_124M` with `"qkv_bias": False` (so `W_query`, `W_key`, `W_value` have no `+ b`), while `out_proj`, the FFN linear layers, and `LayerNorm.shift` still have bias/shift vectors.
- Chapter 5 sets `"qkv_bias": True` when loading OpenAI's official GPT-2 weights because OpenAI trained GPT-2 with Q/K/V biases (`36` additional Q/K/V bias vectors across 12 layers, adding `27,648` parameters to GPT-2 Small).
- Most modern LLMs (Llama, Qwen, Gemma) remove linear bias terms completely (`bias=False`), because removing them simplifies the architecture, saves memory bandwidth, and does not hurt quality when paired with normalization layers.

### 2. The gradient (`∇L`)

Before `loss.backward()`, every parameter's `.grad` is `None`. Calling `loss.backward()` applies backpropagation to compute how much each weight contributed to the prediction error; `optimizer.step()` then nudges every parameter in the direction that lowers the loss.

As seen in [chapter 4](04-implementing-a-gpt-model.md#shortcut-residual-connections), **shortcut connections** and **pre-LayerNorm** keep gradient norms healthy from the output head all the way back to layer 0, preventing gradients from vanishing in deep networks.

### 3. Data (social) bias

Unlike the mathematical `+ b` term, **data bias** refers to social stereotypes, skews, and prejudices absorbed from pretraining on vast uncurated internet corpora. Because a base model predicts what is statistically common in its training text, prompts such as `"The nurse said that"` vs. `"The engineer said that"` yield strongly skewed pronoun probabilities (`P(she)` vs. `P(he)`). Fine-tuning and preference alignment (RLHF / DPO) reduce overt bias, but they mitigate rather than erase patterns learned during pretraining.

## How scale changes capabilities

As shown in [chapter 6](06-fine-tuning-for-classification.md) and [chapter 7](07-fine-tuning-to-follow-instructions.md), a 124M-parameter GPT-2 can easily learn a narrow task (like spam classification) or a response template (stopping at `<|endoftext|>` after `### Response:`), **yet it frequently invents wrong facts**.

Factual knowledge and broad reasoning depend heavily on **parameter capacity** and **pretraining token volume** — instruction fine-tuning teaches *how* to answer, whereas scale and pretraining supply *what* the model knows. Moving from GPT-2 Small (124M) to Medium (355M) and beyond noticeably improves coherence and factual recall, while leaving the training loop and inference mechanics unchanged.

## Other LLM families: from GPT-2 to Llama, Qwen3, Gemma 3, and Claude

Nearly every modern LLM is still a **decoder-only Transformer** built on the same backbone we coded from scratch. Raschka's repository (`ch05/07_gpt_to_llama/` and the follow-up guides for Qwen3, Gemma 3, and OLMo 3) converts the exact `GPTModel` from chapter 4 into modern open-weight models by swapping individual components:

```mermaid
flowchart LR
  G["GPT-2 (2019)<br/>LayerNorm · Learned Pos · GELU · MHA · Bias"] --> M["Modern Open LLMs (Llama 3 / Qwen3 / Gemma 3)<br/>RMSNorm · RoPE · SwiGLU/GeGLU · GQA · No Bias"]
  M --> S["Frontier Scale<br/>MoE (e.g. DeepSeek-V3) · 128k+ Context · Multimodal · RLHF/DPO"]
```

| Component | GPT-2 (2019) | GPT-3 (2020) | Llama 2 / 3 | Qwen3 / Gemma 3 |
|---|---|---|---|---|
| **Normalization** | LayerNorm (pre-norm) | LayerNorm | **RMSNorm** | RMSNorm (+ QK-norm) |
| **Position encoding** | Learned embedding | Learned embedding | **RoPE** (rotary) | RoPE |
| **Feed-forward (FFN)** | GELU | GELU | **SwiGLU** | SwiGLU / GeGLU |
| **Attention** | Multi-head (MHA) | MHA + sparse | **GQA** (grouped-query) | GQA (+ sliding window in Gemma) |
| **Linear bias** | Yes (`qkv_bias=True`) | Yes | **No** | No |
| **Context length** | 1,024 | 2,048 | 4k → 128k | 32k → 128k+ |

What each modern swap improves over GPT-2:

- **RMSNorm:** drops mean-centering and the `shift` parameter, making normalization faster with the same stability.
- **RoPE (Rotary Position Embeddings):** encodes *relative* positions directly inside `Q` and `K` rotations instead of adding a fixed table of absolute positions, enabling much longer contexts.
- **SwiGLU / GeGLU:** replaces the two-layer FFN with a gated linear unit (three projections instead of two, with hidden size adjusted to keep parameter count comparable), consistently improving pretraining loss.
- **GQA (Grouped-Query Attention):** shares `K` and `V` heads across groups of `Q` heads, shrinking the **KV cache** memory bottleneck during long-context generation.
- **MoE (Mixture-of-Experts):** replaces one giant dense FFN with many smaller "expert" FFNs and a router that activates only a few per token (for example, **DeepSeek-V3** has **671B total** parameters, but only **37B active** per token).

### Open-weight vs. closed frontier models

For proprietary models such as **GPT-4, GPT-5, and Claude**, exact parameter counts, layer dimensions, and training datasets are **not publicly disclosed** (numbers like "GPT-4 = 1.8T MoE" are unconfirmed rumors). What is clear from public documentation and benchmarks is that they share the same decoder-only Transformer foundation, extended with long contexts, multimodality, and extensive post-training alignment (RLHF/DPO and reasoning fine-tuning). Open-weight releases such as **Llama 3**, **Qwen3**, **Gemma 3**, and **DeepSeek-V3** let us inspect the exact modern recipe at scale.

> **In practice:** [notebook 07](../practice/07-parameters.md) instantiates all four GPT-2 sizes and GPT-3 175B on the `meta` device, plots the per-component parameter breakdown, tests scaling by 3×, inspects bias vectors and gradient norms, measures occupational pronoun bias in GPT-2 124M, and compares generation across scales.

## The path of a token

To revisit the core pipeline in motion, from tokenization to next-token prediction, open the interactive demo: [The path of a token](https://ll-ms-from-scratch-gray.vercel.app/web/v4/index.html).
