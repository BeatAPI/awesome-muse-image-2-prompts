# 90s Warehouse Rave Multi-Turn Conversational Photo Edit

> **ID**: `mi2-149` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-18` · **Author**: [@tutukeke22](https://x.com/tutukeke22/status/2133784571137475024)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-149) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-149) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-149) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-149) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-149) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/tutukeke22/status/2133784571137475024)

<a href="https://x.com/tutukeke22/status/2133784571137475024"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-149-tutukeke22-f5dad666bace.webp" alt="90s Warehouse Rave Multi-Turn Conversational Photo Edit" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 4:3 Muse Image 2 generation inspired by '90s Warehouse Rave Multi-Turn Conversational Photo Edit': 4:3 lively editorial illustration depicting a multi-turn conversational image-editing loop adding sunglasses and stage lighting to a 90s warehouse DJ scene, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese creator summary highlighting Muse Image 2's multi-turn conversational editing inside an all-in-one creative studio workflow.

— [@tutukeke22 on X](https://x.com/tutukeke22/status/2133784571137475024), 2026-12-18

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
  "prompt": "High-resolution 4:3 Muse Image 2 generation inspired by '"'"'90s Warehouse Rave Multi-Turn Conversational Photo Edit'"'"': 4:3 lively editorial illustration depicting a multi-turn conversational image-editing loop adding sunglasses and stage lighting to a 90s warehouse DJ scene, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
