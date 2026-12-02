# Ch. 7 · Fine-tuning to follow instructions

How to turn a pretrained LLM — which only knows how to continue raw text — into a chat assistant that follows natural-language instructions: formatting prompts, batching variable-length conversations with dynamic padding and `-100` loss masking, reusing the pretraining loop, evaluating open-ended answers, and aligning preferences.

**Main topics**

- Stage 3, step 9: instruction (chat) fine-tuning vs. classification fine-tuning.
- Formatting `(instruction, input, output)` triples with prompt templates (Alpaca and chat formats).
- Batching with a custom collate function: dynamic padding, `<|endoftext|>` stop tokens, and `-100` target masking.
- Fine-tuning all weights with the same training loop from pretraining, and why model size matters.
- Evaluating free-form responses (human review, benchmarks, and LLM-as-a-judge) and moving toward RLHF/DPO.

> This chapter corresponds to Chapter 7 of Sebastian Raschka's *Build a Large Language Model (From Scratch)* and pairs directly with [notebook 06](../practice/06-assistant.md).

## Instruction fine-tuning vs. classification fine-tuning

In [chapter 6](06-fine-tuning-for-classification.md), we adapted a pretrained GPT-2 into a specialized classifier by replacing its output layer (`768 → 2`) so it could only output a fixed label (`"spam"` or `"not spam"`).

**Instruction fine-tuning** (also called *supervised fine-tuning*, or **SFT**) takes the other branch of Stage 3: instead of narrowing the model to fixed classes, we keep the full vocabulary output head (`768 → 50,257`) and train the model on `(instruction, response)` pairs so it learns to answer arbitrary prompts in natural language.

| | Classification fine-tuning (Ch. 6) | Instruction fine-tuning (Ch. 7) |
|---|---|---|
| **Goal** | Pick one label from a fixed set | Follow instructions and reply in free text |
| **Output head** | Replaced (`768 → num_classes`) | Unchanged (`768 → 50,257`) |
| **Trainable layers** | Head + last block + final norm | Typically **all** parameters (with small learning rate) |
| **Loss target** | Single label at the last token | Next-token prediction across the sequence (padding masked with `-100`) |
| **Stopping condition** | Fixed single forward pass | Generates tokens until `<|endoftext|>` (`50256`) or limit |

### Why a pretrained base model cannot act as an assistant

A pretrained GPT-2 was trained on internet documents to **predict the next token**, not to answer requests. When given an instruction prompt directly, it treats the prompt as the beginning of a webpage or document and tries to continue the pattern — often repeating lines, inventing new headers like `### Error:`, or rambling without stopping.

Fine-tuning on instruction–response pairs teaches the model two crucial habits:

1. **Follow the conversational template:** interpret the instruction and start writing the answer right after the response marker.
2. **Know when to stop:** emit the `<|endoftext|>` token (`50256`) at the end of the answer instead of continuing forever.

## Preparing the instruction dataset

The book uses an instruction dataset (`instruction-data.json`) with **1,100 examples**. Each entry is a dictionary with three fields:

```json
{
  "instruction": "Identify the correct spelling of the following word.",
  "input": "Ocassion",
  "output": "The correct spelling is 'Occasion.'"
}
```

- **`instruction`:** the task the assistant should perform.
- **`input`:** optional context or data to act on (empty `""` for standalone questions like *"What is the periodic symbol for chlorine?"*).
- **`output`:** the expected response the model should learn to produce.

### Prompt formatting: Alpaca and chat templates

Because a language model only reads flat token sequences — not JSON dictionaries — every example is rendered into a consistent text template. Raschka's chapter uses the **Alpaca** prompt style:

```text
Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
Identify the correct spelling of the following word.

### Input:
Ocassion

### Response:
The correct spelling is 'Occasion.'
```

When `"input"` is empty, the `### Input:` block is omitted cleanly so the model does not waste tokens on blank headers. Modern chat assistants (such as Phi-3, Llama 3, or Qwen3) use special role markers instead (for example, `<|user|> ... <|assistant|>`), often supporting multi-turn conversation history — the principle is identical: **use the exact same template at training and inference time**.

### Dataset split

The 1,100 examples are split into three subsets:

- **Training (85%, 935 examples):** used to update the model weights.
- **Validation (5%, 55 examples):** monitored during training to check generalization.
- **Test (10%, 110 examples):** held out completely to evaluate final response quality on unseen prompts.

## Organizing data into batches: dynamic padding and `-100` masking

Turning variable-length instruction examples into rectangular PyTorch tensors takes five steps inside a custom collate function (`custom_collate_fn`):

```mermaid
flowchart LR
  T["Formatted text<br/>(prompt + response)"] --> E["Tokenize + append<br/>&lt;|endoftext|&gt; (50256)"]
  E --> P["Pad inputs to longest<br/>example in the batch (50256)"]
  P --> S["Build targets:<br/>shift left by 1"]
  S --> M["Keep first 50256;<br/>mask extra padding with -100"]
```

1. **Append `<|endoftext|>` (`50256`):** added once at the end of each complete `prompt + response` sequence so the model learns to emit this stop token when finished.
2. **Dynamic per-batch padding:** unlike [chapter 6](06-fine-tuning-for-classification.md), which padded every SMS to the global maximum of 120 tokens, instruction lengths vary widely. Padding only to the **longest sequence in the current batch** (capped at `allowed_max_length = 1024`) avoids wasting compute on short batches.
3. **Shifted targets:** just like pretraining in [chapter 5](05-pretraining.md), the target tensor is the input sequence shifted by one position (`inputs[:-1] → targets[1:]`), padded with `50256` at the end.
4. **Keep one stop token, mask the rest with `-100`:** we keep the *first* `50256` in each target row so the model is penalized if it fails to stop at the end of the answer, and replace all remaining padding `50256` IDs with **`-100`**.
5. **Why `-100`?** PyTorch's `F.cross_entropy(..., ignore_index=-100)` ignores positions labeled `-100` when computing the loss, so trailing padding never affects gradients:

```text
tokens   = [12, 45, 78, 50256]                 # real tokens + 1 stop token
inputs   = [12, 45, 78, 50256, 50256, 50256]   # padded to batch length 6
targets  = [45, 78, 50256, -100, -100, -100]   # shifted; 1st 50256 kept, extra padding -> -100
```

> **Optional instruction masking:** it is also possible to replace the prompt/instruction tokens in `targets` with `-100` so the loss only scores the `### Response:` portion. Raschka discusses this variant in Chapter 7 and notes mixed empirical evidence — keeping the full sequence unmasked acts as a regularizer and works well on small datasets, while response-only masking focuses gradient updates strictly on generation.

## Fine-tuning the pretrained LLM

Once `InstructionDataset` and `custom_collate_fn` produce `(inputs, targets)` batches, training reuses the **exact same pretraining loop** (`train_model_simple`) from [chapter 5](05-pretraining.md):

- **Optimizer:** `AdamW` with a low learning rate (`lr = 5e-5`, `weight_decay = 0.1`) so the model learns the instruction-following format without overwriting the linguistic knowledge acquired during pretraining (*catastrophic forgetting*).
- **Epochs:** **2 epochs** are enough on this dataset; training much longer risks memorizing the small training split (validation loss starts climbing while training loss keeps dropping).
- **Full parameter update:** unlike classification fine-tuning, all weights remain trainable so the entire network can adapt to open-ended generation.

### Why model scale matters: 124M vs. 355M

In the book, Raschka recommends **GPT-2 Medium (355M)** on all 935 training examples rather than GPT-2 Small (124M). Why?

- With **124M** parameters (and a subset like 400 examples in [notebook 06](../practice/06-assistant.md)), the model quickly learns the **structure** — it writes coherent sentences after `### Response:` and stops cleanly at `<|endoftext|>` — **but it still gets facts wrong** (for instance, answering *"William Shakespeare"* for the author of *Pride and Prejudice*).
- Instruction fine-tuning teaches **format and behavior**, not encyclopedic knowledge. Factual accuracy and reasoning come primarily from **model capacity and large-scale pretraining**.

## Extracting and evaluating responses

At inference time, we format only the prompt up to `### Response:\n` (leaving the answer blank), generate tokens with `eos_id=50256`, decode the output, and strip away the input prompt so only the assistant's reply remains.

```mermaid
flowchart LR
  U["Instruction (+ optional input)"] --> F["Format Alpaca prompt<br/>ending in ### Response:"]
  F --> G["Generate tokens<br/>(stop at 50256)"]
  G --> S["Slice off prompt prefix"]
  S --> R["Assistant response"]
```

Unlike spam classification, there is no single "correct" string for tasks like *"Rewrite this sentence using a simile"* — two different answers can both be valid. Chapter 7 discusses three ways to evaluate an instruction-tuned LLM:

1. **Human evaluation:** accurate, but slow and impossible to automate across hundreds of checkpoints.
2. **Automated benchmarks (e.g., MMLU):** standardized multiple-choice exams that measure factual knowledge and reasoning, though they do not directly score conversational fluency.
3. **LLM-as-a-judge:** prompting a stronger model (in the book, **Llama 3 8B** running locally via Ollama) with the instruction, the reference output, and the fine-tuned model's response to assign a score from `0` to `100` (similar to **AlpacaEval**).

## Creating instruction data and preference alignment

Where do instruction datasets come from in practice?

- **Public datasets:** **Alpaca** (52k examples generated synthetically with an LLM), **Dolly 15k** (written by humans, permissive license), **OpenAssistant** (multi-turn dialogues), and **FLAN** (aggregated academic NLP tasks).
- **Custom and synthetic datasets:** support logs, internal documentation, or **synthetic data** generated by a larger LLM and reviewed by humans. Quality beats quantity: the **LIMA** paper showed that ~1,000 carefully curated examples on a strong pretrained base model can outperform tens of thousands of noisy examples.

### Beyond SFT: preference alignment (RLHF and DPO)

Supervised instruction fine-tuning teaches an LLM *how* to answer instructions, which is Stage 3's main step. Production chat assistants (like ChatGPT or Claude) typically add a post-training **preference alignment** stage — using **RLHF** (Reinforcement Learning from Human Feedback) or **DPO** (Direct Preference Optimization, covered in Raschka's `ch07/04_preference-tuning-with-dpo`) — where the model is trained on pairs of `(chosen, rejected)` responses so it prefers answers that are more helpful, accurate, and safe.

> **In practice:** [notebook 06](../practice/06-assistant.md) inspects the 1,100-example dataset, formats prompts in the Alpaca template, shows base GPT-2 failing before fine-tuning, runs (or loads) instruction fine-tuning on GPT-2 124M, compares generated answers against expected outputs, and builds a custom Portuguese instruction dataset from scratch.

## The path of a token

To see the underlying next-token prediction mechanics in motion, open the interactive demo: [The path of a token](https://ll-ms-from-scratch-gray.vercel.app/web/v4/index.html).
