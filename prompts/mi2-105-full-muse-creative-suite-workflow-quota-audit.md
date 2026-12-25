# Full Muse Creative Suite Workflow & Quota Audit Dashboard

> **ID**: `mi2-105` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-19` · **Author**: [@leaf_sanren](https://x.com/leaf_sanren/status/2134159290411729258)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-105) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-105) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-105) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-105) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-105) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/leaf_sanren/status/2134159290411729258)

<a href="https://x.com/leaf_sanren/status/2134159290411729258"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-105-leaf_sanren-b677a2e0f1e7.webp" alt="Full Muse Creative Suite Workflow &amp; Quota Audit Dashboard" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-19, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 4:3 Muse Image 2 generation inspired by 'Full Muse Creative Suite Workflow & Quota Audit Dashboard': crisp dark-UI infographic dashboard layout organizing multi-module creative workflows with clean typography and legible micro-text, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese creator audit sharing practical Muse Image 2 and suite workflow tips while noting low weekly quota consumption.

— [@leaf_sanren on X](https://x.com/leaf_sanren/status/2134159290411729258), 2026-12-19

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
  "prompt": "High-resolution 4:3 Muse Image 2 generation inspired by '"'"'Full Muse Creative Suite Workflow & Quota Audit Dashboard'"'"': crisp dark-UI infographic dashboard layout organizing multi-module creative workflows with clean typography and legible micro-text, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
