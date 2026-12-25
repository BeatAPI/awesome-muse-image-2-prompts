# Multi-Platform Rollout Timeline Visual Summary (Dec 15-17)

> **ID**: `mi2-200` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Official Launch` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-17` · **Author**: [@faizwriites](https://x.com/faizwriites/status/2133444965867110508)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-200) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-200) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-200) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-200) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-200) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/faizwriites/status/2133444965867110508)

<a href="https://x.com/faizwriites/status/2133444965867110508"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-200-faizwriites-5625e0c9e5dc.webp" alt="Multi-Platform Rollout Timeline Visual Summary (Dec 15-17)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Official Launch) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Multi-Platform Rollout Timeline Visual Summary (Dec 15-17)': widescreen sleek timeline infographic charting rapid desktop, mobile, messaging, and Muse 2 model rollouts across three days, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Creator rollout timeline summarizing Meta's consecutive December 15-17 launches culminating in Muse Video 2 and Muse Image 2.

— [@faizwriites on X](https://x.com/faizwriites/status/2133444965867110508), 2026-12-17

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Multi-Platform Rollout Timeline Visual Summary (Dec 15-17)'"'"': widescreen sleek timeline infographic charting rapid desktop, mobile, messaging, and Muse 2 model rollouts across three days, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
