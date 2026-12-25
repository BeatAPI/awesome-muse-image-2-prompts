# Product Consistency Two-Shot Test Guide (Tabletop to Close-Up)

> **ID**: `mi2-170` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Infographic & Text` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-17` · **Author**: [@R_binance](https://x.com/R_binance/status/2133568138331763047)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-170) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-170) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-170) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-170) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-170) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/R_binance/status/2133568138331763047)

<a href="https://x.com/R_binance/status/2133568138331763047"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-170-r_binance-07233a77cf36.webp" alt="Product Consistency Two-Shot Test Guide (Tabletop to Close-Up)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Infographic & Text) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 4:3 Muse Image 2 generation inspired by 'Product Consistency Two-Shot Test Guide (Tabletop to Close-Up)': 4:3 commercial product-consistency tutorial visual showing an identical packaged hero product framed both on a studio tabletop and in a handheld close-up, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese e-commerce guide recommending testing product label fidelity between wide tabletop and close-up reference shots.

— [@R_binance on X](https://x.com/R_binance/status/2133568138331763047), 2026-12-17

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
  "prompt": "High-resolution 4:3 Muse Image 2 generation inspired by '"'"'Product Consistency Two-Shot Test Guide (Tabletop to Close-Up)'"'"': 4:3 commercial product-consistency tutorial visual showing an identical packaged hero product framed both on a studio tabletop and in a handheld close-up, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
