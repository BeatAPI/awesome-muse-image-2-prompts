# Static Photo to Short-Form Ad Launch Visual Infographic

> **ID**: `mi2-144` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Infographic & Text` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-18` · **Author**: [@lighan123456](https://x.com/lighan123456/status/2133741789366600112)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-144) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-144) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-144) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-144) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-144) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/lighan123456/status/2133741789366600112)

<a href="https://x.com/lighan123456/status/2133741789366600112"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-144-lighan123456-c0afaf1e7015.webp" alt="Static Photo to Short-Form Ad Launch Visual Infographic" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Infographic & Text) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Static Photo to Short-Form Ad Launch Visual Infographic': vertical 3:4 clean Chinese editorial infographic outlining Muse Image 2 keyframe editing and 30-second native-audio video upgrades, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese tech explainer breaking down four core upgrades in the December 16 Muse Image 2 and Muse Video 2 launch.

— [@lighan123456 on X](https://x.com/lighan123456/status/2133741789366600112), 2026-12-18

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Static Photo to Short-Form Ad Launch Visual Infographic'"'"': vertical 3:4 clean Chinese editorial infographic outlining Muse Image 2 keyframe editing and 30-second native-audio video upgrades, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
