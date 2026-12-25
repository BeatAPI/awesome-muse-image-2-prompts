# API Pricing & Natural-Language Video/Image Edit Summary

> **ID**: `mi2-163` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photo Edit` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-17` · **Author**: [@Sachi_0298](https://x.com/Sachi_0298/status/2133605654372008005)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-163) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-163) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-163) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-163) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-163) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/Sachi_0298/status/2133605654372008005)

<a href="https://x.com/Sachi_0298/status/2133605654372008005"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-163-sachi_0298-6fb0afbf5bfa.webp" alt="API Pricing &amp; Natural-Language Video/Image Edit Summary" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Photo Edit) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'API Pricing & Natural-Language Video/Image Edit Summary': widescreen crisp developer briefing visual contrasting $0.08/sec official video pricing with $0.01/image still generation, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Concise developer release brief summarizing Muse Video 2 clip editing and Muse Image 2 API pricing.

— [@Sachi_0298 on X](https://x.com/Sachi_0298/status/2133605654372008005), 2026-12-17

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'API Pricing & Natural-Language Video/Image Edit Summary'"'"': widescreen crisp developer briefing visual contrasting $0.08/sec official video pricing with $0.01/image still generation, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
