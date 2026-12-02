# Ch. 5 · Pretraining on unlabeled data

The GPT from [chapter 4](04-implementing-a-gpt-model.md) has the right architecture but random weights, so it produces gibberish. **Pretraining** is where it learns: we measure how wrong it is with a loss, run a training loop that reduces that loss, control how it generates with temperature and top-k, and — because training a real GPT-2 from scratch is far too expensive for a laptop — load OpenAI's published weights.

> The diagrams on this page are schematic. The concrete numbers come from the [notebook](../practice/04-pretraining.md), trained on the short story *The Verdict*.

## Measuring how wrong the model is: the loss

A language model outputs, for each position, a probability distribution over the 50,257 tokens. Pretraining is **next-token prediction**: the target for each input token is simply the following token in the text. We want the model to assign a high probability to the correct next token.

The loss is the **cross-entropy**, which is the negative log-probability the model gave to the correct token:

```text
loss = −log( P(correct token) )
```

| Probability of the correct token | Loss |
|---|---|
| 1.0 (perfect) | 0.0 |
| 0.5 | 0.69 |
| 0.1 | 2.30 |
| 1/50257 (random guess) | ≈ 10.82 |

A fresh, untrained model has a loss around **10.8** — it is guessing uniformly. Training drives it down. Exponentiating the loss gives the **perplexity**, an easier-to-read number: "on average, the model is as unsure as if it had to choose among this many equally likely tokens."

## Training and validation loss

The text is split into a **training** set and a **validation** set. We watch both losses:

- **Training loss** going down means the model is fitting the data it sees.
- **Validation loss** going down means it is actually *generalizing*. When training loss keeps falling but validation loss starts rising, the model is **overfitting** — memorizing instead of learning.

```mermaid
flowchart LR
  A["Corpus"] --> B["Training split<br/>(model learns on this)"]
  A --> C["Validation split<br/>(only measured, never trained on)"]
```

## The training loop

Training repeats one cycle over batches of input/target pairs, for several passes over the data (*epochs*):

```mermaid
flowchart TB
  A["Get a batch (inputs, targets)"] --> B["Forward: logits = model(inputs)"]
  B --> C["Loss = cross_entropy(logits, targets)"]
  C --> D["Backward: loss.backward()<br/>compute gradients"]
  D --> E["optimizer.step()<br/>update the weights"]
  E --> F["optimizer.zero_grad()<br/>reset gradients"]
  F --> A
```

```python
for epoch in range(num_epochs):
    for inputs, targets in train_loader:
        optimizer.zero_grad()
        loss = calc_loss_batch(inputs, targets, model, device)
        loss.backward()        # gradients
        optimizer.step()       # update weights (AdamW)
```

The optimizer is **AdamW**. Every `step()` nudges each weight a little in the direction that reduces the loss, scaled by the learning rate. Over thousands of steps the generated text goes from noise to fluent sentences in the style of the training corpus.

## Controlling generation: temperature and top-k

Greedy decoding (always `argmax`) is deterministic and repetitive. Two knobs add controlled randomness by **sampling** from the probability distribution instead:

- **Temperature** rescales the logits before softmax. `T < 1` sharpens the distribution (safer, more repetitive); `T > 1` flattens it (more diverse, more mistakes); `T = 1` leaves it unchanged.
- **Top-k** keeps only the `k` most likely tokens and sets the rest to zero probability, so the model never samples something absurd from the long tail.

| Setting | Effect on the text |
|---|---|
| `T → 0` / greedy | Deterministic, repetitive |
| `T = 0.7`, top-k | Coherent with some variety (common default) |
| `T = 1.5` | Creative but more incoherent |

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

Can we pretrain a real GPT-2 on a laptop? **No.** The original was trained on billions of tokens across many GPUs for days. Instead we download OpenAI's published 124M weights and copy them into our architecture — which works precisely because we rebuilt GPT-2 *exactly*, name by name and shape by shape.

```mermaid
flowchart LR
  A["OpenAI GPT-2 124M<br/>pretrained weights"] --> B["Copy into our GPTModel<br/>(matching shapes)"]
  B --> C["A model that writes fluent English"]
```

Loading these weights turns the gibberish generator from chapter 4 into a model that produces coherent text — and becomes the starting point for the fine-tuning chapters: a [classifier](06-fine-tuning-for-classification.md) (ch. 6) and an instruction-following assistant (ch. 7).

> **In practice:** [notebook 04](../practice/04-pretraining.md) codes the loss and the training loop, trains on *The Verdict*, compares temperature and top-k, repeats the chapter-4 ablations **with training**, and loads the official GPT-2 weights.

## The path of a token

To see the full pipeline in motion, from text to a trained model generating text, open the interactive demo: [The path of a token](https://ll-ms-from-scratch-gray.vercel.app/web/v4/index.html).
