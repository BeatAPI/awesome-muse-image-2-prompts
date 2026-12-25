# Vertical 3:4 Image Generation Side-by-Side Quality Comparison

> **ID**: `mi2-97` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Benchmark Leaderboard` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-17` · **Author**: [@dark_vibe_x](https://x.com/dark_vibe_x/status/2133621214841110728)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-97) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-97) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-97) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-97) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-97) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/dark_vibe_x/status/2133621214841110728)

<a href="https://x.com/dark_vibe_x/status/2133621214841110728"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-97-dark_vibe_x-e47630e25805.webp" alt="Vertical 3:4 Image Generation Side-by-Side Quality Comparison" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Benchmark Leaderboard) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Vertical 3:4 Image Generation Side-by-Side Quality Comparison': vertical 3:4 photorealistic editorial showcase testing fine surface texture, natural rim lighting, and coherent background bokeh, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Side-by-side visual benchmark comparing Muse Image 2 image fidelity and lighting realism against another AI image generator.

— [@dark_vibe_x on X](https://x.com/dark_vibe_x/status/2133621214841110728), 2026-12-17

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Vertical 3:4 Image Generation Side-by-Side Quality Comparison'"'"': vertical 3:4 photorealistic editorial showcase testing fine surface texture, natural rim lighting, and coherent background bokeh, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
