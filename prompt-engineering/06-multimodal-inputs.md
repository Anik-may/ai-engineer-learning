# Prompt Engineering 06: Multimodal Inputs

Roadmap node: **Multimodal Inputs**.

## What it means

Many models accept, alongside text:

- **images**
- **PDFs**
- **audio**
- **video**

Media becomes tokens and costs context like text. A large image or long PDF can use thousands.

## Prompting with images

```python
from langchain_core.messages import HumanMessage
from langchain.chat_models import init_chat_model

message = HumanMessage(content=[
    {"type": "image", "base64": img_b64, "mime_type": "image/png"},
    {"type": "text", "text": (
        "This is a screenshot of our checkout page.\n"
        "1. List every form field and its label.\n"
        "2. Flag any accessibility problems (contrast, missing labels).\n"
        "Return a markdown table."
    )},
])

model = init_chat_model("anthropic:claude-sonnet-5-5")
reply = model.invoke([message])
```

These are LangChain's standard content blocks: the same message works with any provider that supports images. Use `"url": "https://..."` instead of `"base64"` for a hosted image, and `"type": "file"` with `"mime_type": "application/pdf"` for a PDF.

Rules:

- **Image before question.** Like long documents: media first, task after.
- **Say what it is.** "This is an X-ray / a receipt / a UI mock" → right interpretation.
- **Point to regions.** "Top-right chart", "the second table". Several images → label them: "Image 1: before. Image 2: after."
- **Describe before judging.** "First transcribe all the text you see, then answer." → less misreading.
- **Enough resolution** for small text, but no 8K images. Resize to task needs → saves tokens.
- **Crop** to the relevant area. Beats asking the model to "focus".

## Documents (PDF)

- **Native PDF input** → model sees text and layout (tables, charts).
- **Long PDFs** → ask for **page numbers or quotes** to check against.
- **Pure-text documents** → extract text yourself: cheaper, more control.

## Audio and video

- **Audio** usually transcribed first (by the model or a speech-to-text service); prompt on the transcript.
- **Video** often sampled into frames. Give timestamps, ask about specific moments.

## Known weak spots

| Weakness | Mitigation |
| --- | --- |
| Counting many objects | List items one by one, or use a detector |
| Exact spatial positions or measurements | Use specialised CV tools |
| Tiny or blurry text | Upscale or crop; mark unclear text as `[unclear]` |
| Hallucinated details | "Only describe what is visible; say if unsure" |
| Charts with many series | Values first, then analysis |

## Template: structured extraction from an image

```
<context>This is a photo of a restaurant receipt.</context>
<task>
Extract the receipt into JSON with: merchant, date (ISO), items[{name, qty, price}],
subtotal, tax, total. Use null for anything not readable. Do not guess numbers.
After the JSON, list any fields you were unsure about.
</task>
```
