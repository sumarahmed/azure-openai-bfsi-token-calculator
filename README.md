# Azure OpenAI BFSI Document Token Calculator

A single-file, static HTML/JS planning tool that estimates how many Azure OpenAI GPT-4 family tokens will be consumed when processing BFSI (banking, financial services, and insurance) documents — invoices, bank statements, KYC/ID, loan packs, insurance claims, policy documents, and compliance evidence.

No build step, no dependencies, no server required. Open [`index.html`](./index.html) in any browser.

## What it does

You provide:
- **Document type** (or a custom tokens-per-page estimate)
- **Page volume** and **exception rate** (% of pages actually routed to GPT, e.g. only exceptions from a rules-based IDP pipeline)
- **Input source**: OCR text, or image/vision input sent directly to a vision-capable model
- **Prompt/schema overhead** and **expected output size** per page
- **Multilingual uplift** (including a custom multiplier) and a **retries/re-processing passes** multiplier

It returns a live estimate of pages routed to GPT, input tokens, output tokens, and total tokens — plus a copyable summary line for sharing in tickets, sizing docs, or emails.

## Calculation model

```
pages_to_gpt      = pages × (exception_rate / 100)
doc_input_tokens  = vision_mode ? tokens_per_page : tokens_per_page × language_uplift
input_per_page    = doc_input_tokens + prompt_tokens
output_per_page   = output_tokens × language_uplift
total_tokens      = pages_to_gpt × (input_per_page + output_per_page) × retries
```

- **Vision mode** skips the language uplift on input tokens, since image tokenization is driven by resolution/tiling, not word count or language. Output tokens still receive the uplift because model output is always text.
- **Language uplift** presets (English/Latin, Mixed European, Arabic/Hebrew, CJK/Indic, or a custom multiplier) are directional estimates, not measured tokenizer output.
- **Model selector** (GPT-4/Turbo vs. GPT-4o/mini) is informational only — it labels which tokenizer family applies (`cl100k_base` vs `o200k_base`) but does **not** apply a numeric correction, since actual token-count deltas depend on the specific text.

## Known limitations — read before using for budgeting

This is a **planning/order-of-magnitude tool**, not a token counter. Specifically:

1. **Per-document-type token/page figures are heuristics**, not values measured from a real tokenizer run against real OCR text.
2. **Vision/image token defaults (85 / 765 tokens per image)** are illustrative, based on the publicly documented low/high-detail tiling approach for GPT-4 vision models. Exact values vary by image resolution and model version.
3. **Multilingual uplift is a flat multiplier**, which is a simplification — real per-script tokenization overhead is more nuanced than a single ratio.
4. **No numeric adjustment is made for tokenizer differences** between GPT-4 family models (the model selector is for labeling only).

**Before using this for an actual budget or contract commitment**: sample 100–500 real documents, run them through the actual OCR/vision pipeline and the target model's tokenizer (e.g. [`tiktoken`](https://github.com/openai/tiktoken)), and use the measured average instead of these estimates.

## Usage

Just open `index.html` in a browser — everything runs client-side, nothing is sent anywhere. To host it as a shareable link, this repo can be served directly via GitHub Pages (Settings → Pages → deploy from `main` branch, root folder) since the file is already named `index.html`.

## License

Internal Tungsten Automation planning tool. No license file included — add one if this repo will be shared outside the organization.
