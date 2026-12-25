# Crisp Anime Morning Broadcast Character Illustration (9:16)

> **ID**: `mi2-145` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Infographic & Text` · **Aspect Ratio**: `9:16` · **Date**: `2026-12-18` · **Author**: [@AI_Eris_Log](https://x.com/AI_Eris_Log/status/2133733651057881488)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-145) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-145) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-145) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-145) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-145) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/AI_Eris_Log/status/2133733651057881488)

<a href="https://x.com/AI_Eris_Log/status/2133733651057881488"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-145-ai_eris_log-d6573292ae3e.webp" alt="Crisp Anime Morning Broadcast Character Illustration (9:16)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Infographic & Text) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 9:16 Muse Image 2 generation inspired by 'Crisp Anime Morning Broadcast Character Illustration (9:16)': vertical 9:16 sunlit Japanese anime character illustration of a cheerful silver-haired host holding a glowing tablet in a bright cozy studio, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese morning tech column paired with a crisp Muse Image 2 anime illustration noting improved text rendering and creative control.

— [@AI_Eris_Log on X](https://x.com/AI_Eris_Log/status/2133733651057881488), 2026-12-18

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
  "prompt": "High-resolution 9:16 Muse Image 2 generation inspired by '"'"'Crisp Anime Morning Broadcast Character Illustration (9:16)'"'"': vertical 9:16 sunlit Japanese anime character illustration of a cheerful silver-haired host holding a glowing tablet in a bright cozy studio, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "9:16"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
