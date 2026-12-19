# Week 8: Model Routing, Caching and Write-Up

Phase 2, final week. General knowledge, not checked against docs today; confirm library APIs before use.

## Goal

Cut project 1 **cost and latency** without losing quality, prove it with numbers, publish both phase 2 projects.

## Concepts

### Model routing

Not every request needs the strongest model.

| Strategy | How it decides | Good for |
| --- | --- | --- |
| Rule-based | Length, keywords, intent label, tenant plan | Simple, predictable |
| Classifier | Small model labels difficulty | More accurate, small extra cost |
| Cascade | Cheap model first; escalate on low confidence or failed check | Best savings; latency on escalations |
| Fallback | Second provider when first errors or times out | Reliability, not cost |

A **cascade** needs an escalation signal:

- failed JSON validation
- low self-reported confidence
- failed groundedness check
- "I don't know"

### Caching

| Type | Key | Hit when | Risk |
| --- | --- | --- | --- |
| Exact-match | Hash of model + full prompt | Identical request | Low |
| Semantic | Embedding of the question | Similar meaning above a threshold | Wrong answer for near-but-different question |
| Provider prompt caching | Stable prompt prefix | Same system prompt and tools | None for correctness; saves input cost |
| Retrieval cache | Query text | Same query | Stale documents |

Rules:

- **Never share a cache** across tenants/users when answers depend on their data → tenant id (and user id if needed) in the key.
- **No caching live data** (order status).
- **TTL** + invalidate when documents change.
- **Semantic cache** → start with a high similarity threshold; measure wrong-hit rate on your dataset.
- **Provider prompt caching** → stable parts (system prompt, tool definitions) first, changing parts last.

### An LLM gateway

One internal API in front of all providers: routing, fallback, caching, rate limits, cost tracking, key management. **LiteLLM** is a common open-source choice. You build one in week 12.

## Do

1. Take the 100-question dataset from week 3.
2. Baseline on the strong model: quality score, average cost per request, p50 and p95 latency.
3. Add a rule-based router: short factual questions → small model.
4. Rerun the dataset. Fill in:

   | Setup | Quality | Cost / request | p95 latency |
   | --- | --- | --- | --- |
   | Strong model only | | | |
   | Small model only | | | |
   | Rule-based router | | | |
   | Cascade | | | |
   | Router + exact cache | | | |

5. Add an exact-match **Redis** cache, tenant id in the key. Measure hit rate on a replay of repeated questions.
6. Try a semantic cache. Count wrong hits. Keep it or not.
7. Add a fallback provider; test by breaking the primary key.

## Write-up

Finish both READMEs (project 1 and project 2):

- what it does, in two sentences,
- architecture diagram,
- how to run it,
- evaluation table, before and after,
- cost and latency table from this week,
- security results from week 6,
- limitations, honestly.

Publish one English post, 400 to 600 words: "What I learned measuring my RAG agent". Lead with one number.

## Checkpoint

- [ ] Router cuts cost with a stated quality drop.
- [ ] Cache hit rate measured; tenant isolation tested.
- [ ] Fallback works when the primary provider fails.
- [ ] Both repositories public, complete READMEs.
- [ ] Post published.

## Interview questions

1. How would you cut LLM cost by half without hurting quality?
2. When is semantic caching dangerous?
3. How does a cascade decide to escalate?
4. What belongs in a cache key for a multi-tenant app?
