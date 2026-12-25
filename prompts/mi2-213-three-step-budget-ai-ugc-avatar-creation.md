# Three-Step Budget AI UGC Avatar Creation Guide (3:4)

> **ID**: `mi2-213` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-18` · **Author**: [@zviedrexkeita](https://x.com/zviedrexkeita/status/2133902332614352985)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-213) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-213) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-213) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-213) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-213) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/zviedrexkeita/status/2133902332614352985)

<a href="https://x.com/zviedrexkeita/status/2133902332614352985"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-213-zviedrexkeita-5a3a7f5a3091.webp" alt="Three-Step Budget AI UGC Avatar Creation Guide (3:4)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Three-Step Budget AI UGC Avatar Creation Guide (3:4)': vertical 3:4 step-by-step creator workflow graphic showing single-prompt avatar generation, reference-based portrait refinement, and vertical ad production, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Creator 3-step tutorial detailing how to generate and refine a consistent UGC avatar cheaply using Muse Image 2 before animating.

— [@zviedrexkeita on X](https://x.com/zviedrexkeita/status/2133902332614352985), 2026-12-18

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Three-Step Budget AI UGC Avatar Creation Guide (3:4)'"'"': vertical 3:4 step-by-step creator workflow graphic showing single-prompt avatar generation, reference-based portrait refinement, and vertical ad production, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
