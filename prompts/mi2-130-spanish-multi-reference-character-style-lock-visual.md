# Spanish Multi-Reference Character & Style Lock Visual Brief

> **ID**: `mi2-130` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-18` · **Author**: [@ExploxTV](https://x.com/ExploxTV/status/2134054922748317746)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-130) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-130) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-130) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-130) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-130) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/ExploxTV/status/2134054922748317746)

<a href="https://x.com/ExploxTV/status/2134054922748317746"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-130-exploxtv-308eabd936c5.webp" alt="Spanish Multi-Reference Character &amp; Style Lock Visual Brief" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Spanish Multi-Reference Character & Style Lock Visual Brief': widescreen editorial feature card illustrating reference-guided scene continuity across image and video generation, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Spanish tech brief covering Muse Video 2 and Muse Image 2 multi-reference conditioning and 4-30s native-audio clips.

— [@ExploxTV on X](https://x.com/ExploxTV/status/2134054922748317746), 2026-12-18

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Spanish Multi-Reference Character & Style Lock Visual Brief'"'"': widescreen editorial feature card illustrating reference-guided scene continuity across image and video generation, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
