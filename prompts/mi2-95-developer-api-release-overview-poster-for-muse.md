# Developer API Release Overview Poster for Muse 2 Suite

> **ID**: `mi2-95` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Official Launch` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-18` · **Author**: [@AiHubMix](https://x.com/AiHubMix/status/2133772400672325640)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-95) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-95) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-95) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-95) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-95) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/AiHubMix/status/2133772400672325640)

<a href="https://x.com/AiHubMix/status/2133772400672325640"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-95-aihubmix-755e4487749b.webp" alt="Developer API Release Overview Poster for Muse 2 Suite" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Official Launch) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Developer API Release Overview Poster for Muse 2 Suite': modern dark-theme developer launch graphic with crisp layout geometry and luminous blue accent lighting for generative media APIs, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Developer announcement card introducing Muse Video 2 and Muse Image 2 model capabilities for API builders.

— [@AiHubMix on X](https://x.com/AiHubMix/status/2133772400672325640), 2026-12-18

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Developer API Release Overview Poster for Muse 2 Suite'"'"': modern dark-theme developer launch graphic with crisp layout geometry and luminous blue accent lighting for generative media APIs, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
