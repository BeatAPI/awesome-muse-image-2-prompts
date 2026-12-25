# Multi-Clip Stitching & Synced Audio Feature Visual (1:1)

> **ID**: `mi2-185` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-17` · **Author**: [@Tesla_Optimus_K](https://x.com/Tesla_Optimus_K/status/2133506143758802984)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-185) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-185) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-185) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-185) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-185) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/Tesla_Optimus_K/status/2133506143758802984)

<a href="https://x.com/Tesla_Optimus_K/status/2133506143758802984"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-185-tesla_optimus_k-889dfbba1b15.webp" alt="Multi-Clip Stitching &amp; Synced Audio Feature Visual (1:1)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 1:1 Muse Image 2 generation inspired by 'Multi-Clip Stitching & Synced Audio Feature Visual (1:1)': square 1:1 modern dark-gradient tech feature card illustrating multi-clip video stitching and synchronized audio, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Concise feature brief summarizing Muse Video 2's 30-second synced-audio generation and scene stitching.

— [@Tesla_Optimus_K on X](https://x.com/Tesla_Optimus_K/status/2133506143758802984), 2026-12-17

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
  "prompt": "High-resolution 1:1 Muse Image 2 generation inspired by '"'"'Multi-Clip Stitching & Synced Audio Feature Visual (1:1)'"'"': square 1:1 modern dark-gradient tech feature card illustrating multi-clip video stitching and synchronized audio, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
