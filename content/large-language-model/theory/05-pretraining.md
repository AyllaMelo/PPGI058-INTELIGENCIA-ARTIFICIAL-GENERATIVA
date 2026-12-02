# Ch. 5 · Pretraining on unlabeled data

The GPT from [chapter 4](04-implementing-a-gpt-model.md) has the right architecture but random weights, so it produces gibberish. **Pretraining** is where it learns: we measure how wrong it is with a loss, run a training loop that reduces that loss, control how it generates with temperature and top-k, and — because training a real GPT-2 from scratch is far too expensive for a laptop — load OpenAI's published weights.

> The figures on this page are from the book (Raschka, *Build a Large Language Model (From Scratch)*). The concrete numbers come from the [notebook](../practice/04-pretraining.md), trained on the short story *The Verdict*.

## Measuring how wrong the model is: the loss

A language model outputs, for each position, a probability distribution over the 50,257 tokens. Pretraining is **next-token prediction**: the target for each input token is simply the following token in the text. We want the model to assign a high probability to the correct next token.

![Before training, the model produces random next-token probabilities; the goal of training is to maximize the probability at the index of each target token](figures/fig-5-6-target-probabilities.png)

The loss is the **cross-entropy**, which is the negative log-probability the model gave to the correct token:

```text
loss = −log( P(correct token) )
```

![Computing the loss: the target-token probabilities are turned into log probabilities, averaged, and negated to give the cross-entropy loss](figures/fig-5-7-cross-entropy-loss.png)

| Probability of the correct token | Loss |
|---|---|
| 1.0 (perfect) | 0.0 |
| 0.5 | 0.69 |
| 0.1 | 2.30 |
| 1/50257 (random guess) | ≈ 10.82 |

A fresh, untrained model has a loss around **10.8** — it is guessing uniformly. Training drives it down. Exponentiating the loss gives the **perplexity**, an easier-to-read number: "on average, the model is as unsure as if it had to choose among this many equally likely tokens."

```text
perplexity = exp(loss)
exp(10.82) ≈ 50000   # ~the whole vocabulary: pure guessing
exp(2.0)   ≈ 7.4     # effectively choosing among ~7 tokens
```

## Training and validation loss

The text is split into a **training** set and a **validation** set. We watch both losses:

- **Training loss** going down means the model is fitting the data it sees.
- **Validation loss** going down means it is actually *generalizing*. When training loss keeps falling but validation loss starts rising, the model is **overfitting** — memorizing instead of learning.

![The input text is split into a training portion and a validation portion, each tokenized, chunked into fixed-length sequences, and organized into batches](figures/fig-5-9-train-val-split.png)

## The training loop

Training repeats one cycle over batches of input/target pairs, for several passes over the data (*epochs*):

![A typical PyTorch training loop: iterate over epochs and batches, reset gradients, compute the loss, backpropagate, and update the weights; optionally print losses and generate sample text](figures/fig-5-11-training-loop.png)

```python
for epoch in range(num_epochs):
    for inputs, targets in train_loader:
        optimizer.zero_grad()
        loss = calc_loss_batch(inputs, targets, model, device)
        loss.backward()        # gradients
        optimizer.step()       # update weights (AdamW)
```

The optimizer is **AdamW**. Every `step()` nudges each weight a little in the direction that reduces the loss, scaled by the learning rate. Over thousands of steps the generated text goes from noise to fluent sentences in the style of the training corpus.

In the notebook, training for 10 epochs drives the training loss from **9.78 down to 0.39** — the output goes from `"Every effort moves you,,,,,,"` to grammatical sentences. But the validation loss stops improving around **6.4 after epoch 2**: because *The Verdict* is tiny, the model quickly **overfits** and starts reproducing the story verbatim. On a real corpus this gap would stay small; here it is a vivid reminder of why we watch the validation loss.

## Controlling generation: temperature and top-k

Greedy decoding (always `argmax`) is deterministic and repetitive. Two knobs add controlled randomness by **sampling** from the probability distribution instead:

- **Temperature** rescales the logits before softmax. `T < 1` sharpens the distribution (safer, more repetitive); `T > 1` flattens it (more diverse, more mistakes); `T = 1` leaves it unchanged.
- **Top-k** keeps only the `k` most likely tokens and sets the rest to zero probability, so the model never samples something absurd from the long tail.

| Setting | Effect on the text |
|---|---|
| `T → 0` / greedy | Deterministic, repetitive |
| `T = 0.7`, top-k | Coherent with some variety (common default) |
| `T = 1.5` | Creative but more incoherent |

See it on three candidate tokens with logits 2.0, 1.0 and 0.1. Temperature reshapes the softmax probabilities before sampling:

| Token (logit) | `T = 0.5` | `T = 1` | `T = 2` |
|---|---|---|---|
| A (2.0) | 0.86 | 0.66 | 0.50 |
| B (1.0) | 0.12 | 0.24 | 0.30 |
| C (0.1) | 0.02 | 0.10 | 0.19 |

`T = 0.5` concentrates the mass on A (safe, repetitive); `T = 2` flattens it so B and C get a real chance (diverse, riskier).

**Top-k** then trims the tail before sampling. With 5 tokens and `k = 2`, only the two highest logits survive; softmax runs over just those:

```text
logits   = [3.2, 2.1, 0.8, 0.3, −0.5]
top-2    = [3.2, 2.1, −∞, −∞, −∞]     # the rest become 0 probability
softmax  = [0.75, 0.25,  0,  0,  0]    # sample only from A or B
```

![Top-k sampling with k = 3: keep the three highest logits, mask the rest with −∞, then apply softmax so all probability mass sits on the top-k tokens](figures/fig-5-15-top-k.png)

Putting both together:

```text
logits = logits / temperature
logits = keep_top_k(logits, k)        # mask everything outside the top k
probs  = softmax(logits)
next   = multinomial(probs)           # sample instead of argmax
```

## Saving and loading weights

Training is expensive, so we persist the result. Saving the model **and** the optimizer state lets training resume exactly where it stopped:

```python
torch.save({
    "model_state_dict": model.state_dict(),
    "optimizer_state_dict": optimizer.state_dict(),
}, "model.pth")
```

## Loading the official GPT-2 weights

Can we pretrain a real GPT-2 on a laptop? **No.** To put the scale in perspective, training the 7-billion-parameter Llama 2 took about **184,320 GPU-hours** on A100s over 2 trillion tokens — roughly **US$690,000** of cloud compute. Instead we download OpenAI's published 124M weights and copy them into our architecture — which works precisely because we rebuilt GPT-2 *exactly*, name by name and shape by shape.

```mermaid
flowchart LR
  A["OpenAI GPT-2 124M<br/>pretrained weights"] --> B["Copy into our GPTModel<br/>(matching shapes)"]
  B --> C["A model that writes fluent English"]
```

![The four GPT-2 sizes share the same architecture; only the embedding dimension, the number of heads, and the number of transformer blocks change (124M to 1558M parameters)](figures/fig-5-17-gpt2-sizes.png)

Loading these weights turns the gibberish generator from chapter 4 into a model that produces coherent text — and becomes the starting point for the fine-tuning chapters: a [classifier](06-fine-tuning-for-classification.md) (ch. 6) and an instruction-following assistant (ch. 7).

> **In practice:** [notebook 04](../practice/04-pretraining.md) codes the loss and the training loop, trains on *The Verdict*, compares temperature and top-k, repeats the chapter-4 ablations **with training**, and loads the official GPT-2 weights.

## The path of a token

To see the full pipeline in motion, from text to a trained model generating text, open the interactive demo: [The path of a token](https://ll-ms-from-scratch-gray.vercel.app/web/v4/index.html).
