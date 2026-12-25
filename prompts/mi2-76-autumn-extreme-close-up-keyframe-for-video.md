# Autumn Extreme Close-Up Keyframe for Video Animation

> **ID**: `mi2-76` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `9:16` · **Date**: `2026-12-20` · **Author**: [@SSGREAPER_](https://x.com/SSGREAPER_/status/2134523745125695518)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-76) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-76) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-76) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-76) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-76) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/SSGREAPER_/status/2134523745125695518)

<a href="https://x.com/SSGREAPER_/status/2134523745125695518"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-76-ssgreaper_-b100d7e8bf0e.webp" alt="Autumn Extreme Close-Up Keyframe for Video Animation" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-20, category: Image -> Video Workflow). Reproducible on BeatAPI `muse-image-2` (9:16) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 9:16 visual inspired by 'Autumn Extreme Close-Up Keyframe for Video Animation': vertical extreme close-up autumn portrait with warm golden foliage bokeh, crisp eyelash detail, and cinematic soft rim light designed as a video reference keyframe. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> How did this do using Muse Image 2? Autumn extreme close-up — reference still for a Muse Video 2 build (video step runs after the quota reset).

— [@SSGREAPER_ on X](https://x.com/SSGREAPER_/status/2134523745125695518), 2026-12-20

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
  "prompt": "High-resolution 9:16 visual inspired by '"'"'Autumn Extreme Close-Up Keyframe for Video Animation'"'"': vertical extreme close-up autumn portrait with warm golden foliage bokeh, crisp eyelash detail, and cinematic soft rim light designed as a video reference keyframe. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "9:16"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
