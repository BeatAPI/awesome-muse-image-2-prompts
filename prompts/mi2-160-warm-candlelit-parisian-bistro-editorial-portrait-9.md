# Warm Candlelit Parisian Bistro Editorial Portrait (9:16)

> **ID**: `mi2-160` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Stylized Art` · **Aspect Ratio**: `9:16` · **Date**: `2026-12-17` · **Author**: [@swiat_ai](https://x.com/swiat_ai/status/2133609513550828025)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-160) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-160) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-160) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-160) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-160) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/swiat_ai/status/2133609513550828025)

<a href="https://x.com/swiat_ai/status/2133609513550828025"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-160-swiat_ai-39142b9d289e.webp" alt="Warm Candlelit Parisian Bistro Editorial Portrait (9:16)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Stylized Art) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 9:16 Muse Image 2 generation inspired by 'Warm Candlelit Parisian Bistro Editorial Portrait (9:16)': vertical 9:16 candid natural-light restaurant portrait of a young woman smiling warmly while holding a glass of red wine at a candlelit Parisian bistro table with soft bokeh background lights, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Polish creator photorealism showcase highlighting Muse Image 2's strikingly natural candlelit skin tones, glassware reflections, and authentic bistro bokeh.

— [@swiat_ai on X](https://x.com/swiat_ai/status/2133609513550828025), 2026-12-17

## Reproduce via BeatAPI (cURL)

> Optional multi-reference editing: add `"images": ["https://..."]` (1–10 public HTTPS URLs, ≤40 MB each, `$0` surcharge). Note the field name is `images`, not `reference_images`.

```bash
curl --request POST \
  --url https://api.beatapi.io/v1/images/tasks \
  --header "Authorization: Bearer $BEATAPI_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: $(uuidgen)" \
  --data '{
  "model": "muse-image-2",
  "prompt": "High-resolution 9:16 Muse Image 2 generation inspired by '"'"'Warm Candlelit Parisian Bistro Editorial Portrait (9:16)'"'"': vertical 9:16 candid natural-light restaurant portrait of a young woman smiling warmly while holding a glass of red wine at a candlelit Parisian bistro table with soft bokeh background lights, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "9:16"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
