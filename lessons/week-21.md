# Week 21: AI System Design, Part 1: The Method and RAG

Phase 5 begins: interviews. General knowledge of how these interviews run.

## Goal

A repeatable method for any AI system design question; a full answer for "design a RAG system".

## The method: seven steps, 40 minutes

| Step | Minutes | What you do |
| --- | --- | --- |
| 1. Clarify | 5 | Users, scale, languages, latency, accuracy bar, data sensitivity, budget |
| 2. Define success | 3 | Quality metric, latency target, cost target |
| 3. High-level design | 7 | Draw the boxes and the data flow |
| 4. Deep dive | 12 | The two or three hardest parts |
| 5. Evaluation | 5 | Offline dataset, online monitoring, feedback loop |
| 6. Reliability, safety, cost | 5 | Failure modes, guardrails, scaling, cost levers |
| 7. Trade-offs and next steps | 3 | What you'd do with more time |

Rules:

- **Ask before you draw.** Wrong assumptions sink the answer.
- **State numbers**, even rough; label them assumptions.
- **Simple design first**, then improve.
- **Always include evaluation.** Most candidates forget it; it separates an AI engineer from a backend engineer.
- **Name trade-offs aloud**: "this raises recall and costs latency".

## Clarifying questions to memorise

1. Who uses it, how many requests per day?
2. What languages?
3. Acceptable response time?
4. What happens when the answer is wrong? (→ accuracy bar, need for human review.)
5. How large is the data, how often does it change?
6. Is the data sensitive? Per-user permissions?
7. Budget per request?
8. Must it cite sources?

## Worked example: design a RAG system for company documents

### Requirements (assumed after asking)

- 10,000 employees
- 500,000 documents, updated daily
- English and Bangla
- answers in under 5 seconds, with citations
- per-department access rules on documents

### Ingestion pipeline

```
Sources -> Parse -> Clean -> Chunk -> Embed -> Vector store (+ metadata + ACL)
                                   \-> Keyword index (BM25)
```

Deep-dive points:

- **Parsing** → PDFs with tables and scans need layout-aware parsing or OCR.
- **Chunking** → by structure (headings, paragraphs) with overlap; keep title and section path in each chunk. Size is a trade-off: small chunks retrieve precisely, lose context.
- **Metadata** → source, date, department, access list, language.
- **Incremental updates** → hash documents; re-embed only changes; delete removed documents.
- **Embedding model** → must handle Bangla; test on your own queries.

### Query pipeline

```
Query -> (rewrite) -> Hybrid retrieve (vector + BM25, ACL filter)
      -> Rerank top 50 to top 5 -> Build prompt -> LLM -> Answer + citations
      -> Guardrail checks -> User
```

Deep-dive points:

- **Access control at retrieval time** → filter by user permissions in the vector query. Never retrieve first and filter after generation.
- **Hybrid search** → vector for meaning, keyword for exact terms (ids, product names).
- **Reranking** → cross-encoder reorders candidates; large quality gain, moderate latency.
- **Query rewriting** → resolve follow-ups using chat history.
- **"I don't know"** → instruct refusal when context lacks the answer; test explicitly.
- **Citations** → return chunk ids with the answer; verify they exist.

### Evaluation

- **Offline**: dataset of question, correct document, reference answer. Retrieval hit rate and MRR; faithfulness and correctness by a validated judge.
- **Online**: sampled faithfulness scoring, thumbs feedback, "no answer" rate.
- **Loop**: failures → annotation queue → dataset.

### Reliability, safety, cost

- **Timeouts** and fallback model; cached answers for repeated questions (key includes user's permission group).
- **Prompt-injection defence** for document content; PII handling in logs.
- **Cost levers**: smaller model for easy questions, fewer and shorter chunks, prompt caching, reranker to cut context size.
- **Latency budget**: retrieval 200 ms, rerank 300 ms, generation the rest; stream the answer.

### Trade-offs to mention

- chunk size
- top-k
- reranker on or off
- one index vs per-department indexes
- freshness vs indexing cost

## Do

1. Answer aloud in 40 minutes, recording yourself. Draw on paper or a whiteboard tool.
2. Watch the recording. Note where you were vague or forgot evaluation.
3. Repeat once with a changed constraint: "answers must be under 1 second".
4. Write the design as a one-page document.

## Checkpoint

- [ ] You can list the seven steps from memory.
- [ ] You delivered the RAG design in 40 minutes, including evaluation.
