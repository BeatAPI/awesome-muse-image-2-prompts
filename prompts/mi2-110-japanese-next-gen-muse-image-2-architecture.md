# Japanese Next-Gen Muse Image 2 Architecture & Spec Card

> **ID**: `mi2-110` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-17` · **Author**: [@Lilac_noiz](https://x.com/Lilac_noiz/status/2133387977560932536)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-110) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-110) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-110) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-110) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-110) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/Lilac_noiz/status/2133387977560932536)

<a href="https://x.com/Lilac_noiz/status/2133387977560932536"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-110-lilac_noiz-843c39ca2640.webp" alt="Japanese Next-Gen Muse Image 2 Architecture &amp; Spec Card" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Image -> Video Workflow) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Japanese Next-Gen Muse Image 2 Architecture & Spec Card': crisp widescreen Japanese tech briefing slide summarizing Muse Image 2 generation fidelity and API model specifications, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese release brief profiling Muse Image 2 as the next-generation successor to July 2026's first-gen image model.

— [@Lilac_noiz on X](https://x.com/Lilac_noiz/status/2133387977560932536), 2026-12-17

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Japanese Next-Gen Muse Image 2 Architecture & Spec Card'"'"': crisp widescreen Japanese tech briefing slide summarizing Muse Image 2 generation fidelity and API model specifications, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
