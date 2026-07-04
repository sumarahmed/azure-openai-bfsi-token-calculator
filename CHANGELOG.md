# Changelog

## v1.1
Addressed gaps identified in a review of the original calculator:

- Added an **Azure OpenAI model selector** (GPT-4/Turbo vs. GPT-4o/mini) that labels the applicable tokenizer (`cl100k_base` vs `o200k_base`) in the summary output. No numeric adjustment is applied — this was a deliberate choice to avoid fabricating an unverified correction factor.
- Added an **Input source toggle** (OCR text vs. Image/vision) with a resolution-driven token model for vision input, since image tokenization doesn't scale with word count or language the way text tokenization does.
- Added an **Image detail level** control (low/high) with illustrative token defaults for vision mode.
- Expanded the **multilingual uplift** presets (Arabic/Hebrew, CJK/Indic) and added a **custom multiplier** option, with hints clarifying these are directional estimates.
- Added a **retries / re-processing passes per page** multiplier to account for validation retries or multi-step extraction chains.
- Language uplift now also applies to **output tokens** (previously only applied to document input tokens), since extracted field values are text and carry the same script-dependent overhead.
- Refreshed in-page disclaimers to call out the vision-token and tokenizer-variance gaps explicitly.

Default inputs (English, OCR text, no retries) still reproduce the original v1.0 output — these changes are additive.

## v1.0
Initial calculator: per-page token estimates by BFSI document type, page volume, exception rate, prompt/schema overhead, output size, and a flat multilingual uplift multiplier.
