# Midday Planetarium 4-Panel Japanese Manga Page

> **ID**: `mi2-127` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-19` · **Author**: [@riddi0908](https://x.com/riddi0908/status/2134129098024722941)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-127) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-127) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-127) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-127) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-127) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/riddi0908/status/2134129098024722941)

<a href="https://x.com/riddi0908/status/2134129098024722941"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-127-riddi0908-69f00ada227e.webp" alt="Midday Planetarium 4-Panel Japanese Manga Page" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-19, Photorealism) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 4:3 Muse Image 2 generation inspired by 'Midday Planetarium 4-Panel Japanese Manga Page': 4:3 full-color Japanese four-panel manga page set inside a starry planetarium dome showing an excited girl admiring Saturn and the Moon with crisp Japanese speech bubbles, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese creator four-panel comic test showcasing Muse Image 2's multi-panel layout control, character consistency, and legible Japanese manga lettering.

— [@riddi0908 on X](https://x.com/riddi0908/status/2134129098024722941), 2026-12-19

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
  "prompt": "High-resolution 4:3 Muse Image 2 generation inspired by '"'"'Midday Planetarium 4-Panel Japanese Manga Page'"'"': 4:3 full-color Japanese four-panel manga page set inside a starry planetarium dome showing an excited girl admiring Saturn and the Moon with crisp Japanese speech bubbles, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
