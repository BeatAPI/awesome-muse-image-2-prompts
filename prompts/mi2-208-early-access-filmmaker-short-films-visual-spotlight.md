# Early-Access Filmmaker Short Films Visual Spotlight

> **ID**: `mi2-208` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-16` · **Author**: [@Axylusion](https://x.com/Axylusion/status/2133341407838716294)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-208) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-208) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-208) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-208) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-208) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/Axylusion/status/2133341407838716294)

<a href="https://x.com/Axylusion/status/2133341407838716294"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-208-axylusion-c3cc69b7ed03.webp" alt="Early-Access Filmmaker Short Films Visual Spotlight" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-16, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 1:1 Muse Image 2 generation inspired by 'Early-Access Filmmaker Short Films Visual Spotlight': square 1:1 cinema-grade production still highlighting filmmaker collaborations built with Muse Video 2 and Muse Image 2, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Editorial note highlighting early-access filmmaker short films showcasing Muse Video 2's generation, extension, and editing range.

— [@Axylusion on X](https://x.com/Axylusion/status/2133341407838716294), 2026-12-16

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
  "prompt": "High-resolution 1:1 Muse Image 2 generation inspired by '"'"'Early-Access Filmmaker Short Films Visual Spotlight'"'"': square 1:1 cinema-grade production still highlighting filmmaker collaborations built with Muse Video 2 and Muse Image 2, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
