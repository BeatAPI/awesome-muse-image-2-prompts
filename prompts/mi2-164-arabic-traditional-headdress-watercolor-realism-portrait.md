# Arabic Traditional Headdress Watercolor-Realism Portrait

> **ID**: `mi2-164` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-17` · **Author**: [@Faeiz4Ai](https://x.com/Faeiz4Ai/status/2133603768193229203)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-164) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-164) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-164) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-164) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-164) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/Faeiz4Ai/status/2133603768193229203)

<a href="https://x.com/Faeiz4Ai/status/2133603768193229203"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-164-faeiz4ai-98f8dc1d29a2.webp" alt="Arabic Traditional Headdress Watercolor-Realism Portrait" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Photorealism) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Arabic Traditional Headdress Watercolor-Realism Portrait': vertical 3:4 expressive painterly-realistic portrait of an Arab man in a red-and-white checkered ghutra and glasses, preserving exact facial geometry and crisp textile folds against a luminous white background, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Arabic creator prompt test praising Muse Image 2 for preserving exact facial likeness and intricate traditional clothing details.

— [@Faeiz4Ai on X](https://x.com/Faeiz4Ai/status/2133603768193229203), 2026-12-17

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Arabic Traditional Headdress Watercolor-Realism Portrait'"'"': vertical 3:4 expressive painterly-realistic portrait of an Arab man in a red-and-white checkered ghutra and glasses, preserving exact facial geometry and crisp textile folds against a luminous white background, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
