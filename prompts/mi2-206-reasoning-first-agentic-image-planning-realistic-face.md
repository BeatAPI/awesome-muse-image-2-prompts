# Reasoning-First Agentic Image Planning & Realistic Face Edit (1:1)

> **ID**: `mi2-206` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Infographic & Text` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-19` · **Author**: [@theoneNiu](https://x.com/theoneNiu/status/2134132280138551424)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-206) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-206) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-206) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-206) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-206) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/theoneNiu/status/2134132280138551424)

<a href="https://x.com/theoneNiu/status/2134132280138551424"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-206-theoneniu-4efa6a69db2e.webp" alt="Reasoning-First Agentic Image Planning &amp; Realistic Face Edit (1:1)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-19, Infographic & Text) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 1:1 Muse Image 2 generation inspired by 'Reasoning-First Agentic Image Planning & Realistic Face Edit (1:1)': square 1:1 ultra-realistic urban night portrait of a stylish young man in a textured knit sweater with authentic facial lighting, crisp focus, and natural background bokeh, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese creator test praising Muse Image 2's spatial layout planning and ultra-realistic portrait identity preservation.

— [@theoneNiu on X](https://x.com/theoneNiu/status/2134132280138551424), 2026-12-19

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
  "prompt": "High-resolution 1:1 Muse Image 2 generation inspired by '"'"'Reasoning-First Agentic Image Planning & Realistic Face Edit (1:1)'"'"': square 1:1 ultra-realistic urban night portrait of a stylish young man in a textured knit sweater with authentic facial lighting, crisp focus, and natural background bokeh, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
