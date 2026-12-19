# Prompt Engineering 02: Writing Prompts and Prompting Approaches

Roadmap nodes:

- **How to Write Prompts**
- **Prompting Approaches**
- **Zero-Shot**
- **One-Shot / Few-Shot**
- **System Prompting**

## Ten rules for writing prompts

1. **Be specific, not vague.** If you tell the LLM "Write a function", it has to guess the language, style and extras, so you get something basic. "Write a typed Python function with a docstring, input validation and 3 pytest tests" tells it exactly what to build.
2. **Give the reason behind each rule.** If you tell the LLM "Answer in under 100 words", it follows the limit but doesn't know why. "Answer in under 100 words *because it is shown in an SMS*" also makes it keep the text simple and skip formatting, because it understands the goal.
3. **Say what TO do, not only what NOT to do.** If you tell the LLM "Don't use markdown", it only says what to avoid, so the model may still add bullets or bold. "Write 2 to 3 normal paragraphs of plain sentences" tells it exactly what to produce.
4. **Say who will read the answer.** If you tell the LLM "Explain our cloud costs", it picks a random level of detail. "Explain our cloud costs *for a CFO*" gets money and risk; "*for a junior dev*" gets how the services work. Same facts, very different answers.
5. **One job per prompt.** If you tell the LLM "Read this contract, find the risks, write an email to the client and translate it to French", quality drops on every part. Give each job its own prompt and pass the output to the next one (a chain, file 05).
6. **Give steps as a numbered list.** If the task has several steps and you write them in one long sentence, the LLM may skip one or do them in the wrong order. Writing them as a list shows exactly what to do first, second and last:
   1. Read the ticket.
   2. Find the order id.
   3. Check the refund policy.
   4. Write the reply.
7. **Tell it what a good answer must include.** If you only say "Answer the customer", the LLM decides by itself what a good reply is, and it may be too long, miss the policy, or leave the customer with no next step. List what you expect instead:
   - Quote the policy section you used.
   - End with one clear next step for the customer.
   - Stay under 120 words.
8. **Allow "I don't know".** If the answer isn't in the documents, the LLM may invent one to be helpful. "If the information is not in the documents, say 'I don't know'" gives it a safe way out → less hallucination.
9. **Write the prompt in the style you want back.** If your prompt is full of bullets and headings, the LLM tends to answer in bullets and headings too. Write the prompt in plain paragraphs when you want plain paragraphs back.
10. **Improve from test failures, not guesses.** If you change the prompt because one answer "felt" bad, you may break other cases without noticing. Keep a set of test inputs, change one thing at a time, and re-run the same tests after each change (file 10).

### Before and after

```
Bad:  Summarise this article.

Good: Summarise the article in <article> for busy product managers.
      - 3 bullets, each under 20 words
      - Lead with the business impact, not the technology
      - End with one line: "Action: ..." suggesting what a PM should do
      If the article has no business relevance, reply "Not relevant".
```

## Zero-shot

Task, no examples. Modern instruction-tuned models handle most common tasks this way.

```
Classify the sentiment of this review as positive, negative or mixed.
Review: "Fast delivery, but the box was crushed."
Sentiment:
```

Start zero-shot. Add examples only when format or edge-case behaviour is wrong.

## One-shot and few-shot

Show 1 to 5 input/output examples; the model copies the pattern. Strongest tool for controlling:

- **format**
- **tone**
- **edge cases**

```xml
<!-- Examples: show the model the pattern to copy -->
<examples>
  <example>
    <input>Refund not received after 10 days</input>
    <output>{"category": "billing", "urgency": "high"}</output>
  </example>

  <example>
    <input>How do I change my avatar?</input>
    <output>{"category": "account", "urgency": "low"}</output>
  </example>

  <example>
    <input>App crashes when exporting PDF, deadline today</input>
    <output>{"category": "bug", "urgency": "high"}</output>
  </example>
</examples>

<!-- The real ticket to classify -->
<input>{{ticket}}</input>
```

## System prompting

System prompt = rules for the **whole conversation**:

- identity
- tone
- policies
- tools
- output conventions

User messages = the task for one turn.

```text
System:
You are Ledger, the finance assistant for Acme's internal tools.
- Audience: finance staff, comfortable with accounting terms.
- Answer only from the documents provided in each turn; cite doc ids.
- If a request involves moving money, refuse and point to the approvals portal.
- Format: short paragraphs, tables for numbers, no emojis.
```
