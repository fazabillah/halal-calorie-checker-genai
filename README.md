# Halal Calorie Checker

A Streamlit app that takes a photo of food and returns a calorie estimate alongside a halal status assessment. It uses GPT-4o-mini's vision capability to read the food label or identify the dish, then evaluates halal compliance based on ingredient analysis.

Built as a practical GenAI product for Muslim users who want a quick halal check on packaged or restaurant food without manually parsing ingredient lists.

---

## What it does

1. User uploads a photo — food label, prepared dish, or ingredient list
2. The image is enhanced in memory before the API call: contrast +30%, sharpness +50%, brightness +10% to improve OCR accuracy on label text
3. GPT-4o-mini reads the image and extracts: food name, detected ingredients, nutritional values
4. A second LLM call evaluates halal compliance — checks for pork derivatives, alcohol, non-halal meat sourcing, and problematic additives (E-numbers with animal origins)
5. Returns a calorie estimate and a halal verdict with reasoning

---

## Stack

| Layer | Tool |
|---|---|
| UI | Streamlit |
| Vision LLM | GPT-4o-mini (OpenAI API) |
| Image processing | Pillow (PIL) — in-memory contrast, sharpness, brightness enhancement |
| API client | OpenAI Python SDK |

---

## What this demonstrates

- Multimodal LLM usage: image-to-text extraction with GPT-4o-mini vision, not just text prompting
- Image preprocessing pipeline: quality enhancement in memory before API submission to improve model accuracy on low-quality photos
- Two-step prompt chaining: extraction pass (what is this food?) followed by evaluation pass (is it halal and why?)
- Practical product design: scoping a GenAI application around a real user need with a clearly defined output

---

## Run locally

```bash
pip install -r requirements.txt
```

Set the following in `.env`:
```
OPENAI_API_KEY=
```

```bash
streamlit run halalcalorie_tracker.py
```
