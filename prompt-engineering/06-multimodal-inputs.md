# Prompt Engineering 06: Multimodal Inputs

Roadmap node: **Multimodal Inputs**.

## What it means

Many models accept these alongside text:

- **images**
- **PDFs**
- **audio**
- **video**

The media is converted to tokens and costs context like text does. A large image or a long PDF can use thousands of tokens.

## Prompting with images

```python
messages = [{
    "role": "user",
    "content": [
        {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": img_b64}},
        {"type": "text", "text": (
            "This is a screenshot of our checkout page.\n"
            "1. List every form field and its label.\n"
            "2. Flag any accessibility problems (contrast, missing labels).\n"
            "Return a markdown table."
        )}
    ]
}]
```

Rules:

- **Put the image before the question.** Like long documents, media first and the task after usually works best.
- **Say what the image is.** "This is an X-ray / a receipt / a UI mock" sets the right interpretation.
- **Point to regions.** "Top-right chart", "the second table". For several images, label them: "Image 1: before. Image 2: after."
- **Ask the model to describe before it judges.** "First transcribe all the text you see, then answer." This reduces misreading.
- **Use enough resolution** for small text, but don't send 8K images. Resize to what the task needs to save tokens.
- **Crop** to the relevant area when you can. It beats asking the model to "focus".

## Documents (PDF)

- Native PDF input lets the model see both the text and the layout (tables, charts).
- For long PDFs, ask for **page numbers or quotes** in the answer so you can check them.
- For pure-text documents, extracting the text yourself is cheaper and gives you more control.

## Audio and video

- Audio is usually transcribed first, either by the model or by a speech-to-text service. Prompt the text model on the transcript.
- Video is often sampled into frames. Give timestamps and ask about specific moments.

## Known weak spots

| Weakness | Mitigation |
| --- | --- |
| Counting many objects | Ask the model to list items one by one, or use a detector |
| Exact spatial positions or measurements | Use specialised CV tools |
| Tiny or blurry text | Upscale or crop. Ask the model to mark unclear text as `[unclear]` |
| Hallucinated details | "Only describe what is visible; say if unsure" |
| Charts with many series | Ask for the values first, then the analysis |

## Template: structured extraction from an image

```
<context>This is a photo of a restaurant receipt.</context>
<task>
Extract the receipt into JSON with: merchant, date (ISO), items[{name, qty, price}],
subtotal, tax, total. Use null for anything not readable. Do not guess numbers.
After the JSON, list any fields you were unsure about.
</task>
```
