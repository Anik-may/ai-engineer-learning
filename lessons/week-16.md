# Week 16: Transformers

General knowledge; the architecture basics are stable.

## Goal

Explain how a transformer turns text into the next token, and what your generation settings actually change.

## The pipeline

```
text -> tokens -> token ids -> embeddings (+ position)
     -> N transformer blocks [ self-attention -> feed-forward ]
     -> logits over the vocabulary -> probabilities -> next token
```

## Pieces

### Tokenisation

Text → sub-word tokens (BPE, WordPiece, SentencePiece). Cost and context limits count **tokens, not characters**. Bangla often uses more tokens per word than English → higher cost, tighter context budget.

### Embeddings

Token id → vector. Similar meanings land near each other. **Position** is added because attention has no sense of order.

### Self-attention

Per token: "which other tokens matter for me?" → mix their information in.

- Each token produces a **query**, a **key** and a **value** vector.
- One token's query vs every token's key → attention weights (after softmax).
- Output = weighted sum of the values.

```
Attention(Q, K, V) = softmax( Q · Kᵀ / sqrt(d_k) ) · V
```

- **Multi-head**: several attention computations in parallel, each free to focus on a different relationship.
- **Causal mask**: in a decoder, a token attends only to earlier tokens.

### The block

Attention, then a feed-forward network; each wrapped with a **residual connection** and **layer normalisation**. Stack N blocks.

## Three families

| Family | Sees | Good at | Examples |
| --- | --- | --- | --- |
| Encoder-only | Whole input, both directions | Classification, embeddings, retrieval | BERT-style models |
| Decoder-only | Only the past | Text generation, chat, agents | GPT-style models, Llama |
| Encoder-decoder | Encoder reads, decoder writes | Translation, summarisation | T5-style models |

Embedding model = encoder. Chat model = decoder.

## Generation settings

| Setting | What it changes |
| --- | --- |
| Temperature | Sharpens (low) or flattens (high) the distribution before sampling |
| Top-p | Sample only from the smallest token set whose probabilities sum to p |
| Top-k | Sample only from the k most likely tokens |
| Max tokens | Hard stop on output length |
| Stop sequences | Strings that end generation |

**Temperature 0** → most likely token each time: more repeatable, not guaranteed identical.

## Why context windows cost what they cost

- Attention compares every token with every other → compute grows roughly with the **square of sequence length**.
- Long prompts are slow and expensive → why retrieval, history summarising and prompt caching matter.
- **KV cache**: inference servers cache keys and values of earlier tokens so each new token does not recompute the whole prefix.

## How LLMs are trained, in three stages

1. **Pre-training**: predict the next token on huge text. Learns language and facts.
2. **Fine-tuning / instruction tuning**: prompt and response pairs → follows instructions.
3. **Alignment and preference tuning**: shape behaviour with human or model feedback.

## Do

1. Tokenise the same sentence in English and Bangla with a Hugging Face tokenizer; compare token counts.
2. Implement scaled dot-product attention in about 15 lines of PyTorch; check the output shape.
3. Follow Karpathy's "Let's build GPT" video; train a tiny character model.
4. Generate from one prompt at temperature 0, 0.7 and 1.5; describe the difference.
5. Write a one-page explanation of attention in your own words, with a small worked example.

## Checkpoint

- [ ] You can draw the pipeline from text to next token.
- [ ] You can explain query, key and value.
- [ ] You can say when to use an encoder and when a decoder.

## Interview questions

1. Explain self-attention to a backend engineer.
2. Why do transformers need positional information?
3. What is the difference between BERT-style and GPT-style models?
4. What do temperature and top-p do?
5. Why is a long prompt more expensive than a short one?
