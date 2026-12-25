# Festive Holiday Yeti & Toy Workshop 3D Character Scene

> **ID**: `mi2-143` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-18` · **Author**: [@heathergreen](https://x.com/heathergreen/status/2133744060561027374)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-143) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-143) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-143) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-143) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-143) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/heathergreen/status/2133744060561027374)

<a href="https://x.com/heathergreen/status/2133744060561027374"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-143-heathergreen-b9723ca7ae96.webp" alt="Festive Holiday Yeti &amp; Toy Workshop 3D Character Scene" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Photorealism) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Festive Holiday Yeti & Toy Workshop 3D Character Scene': widescreen charming 3D animated cinema still of a fluffy festive yeti in a green-and-red sweater decorating a cozy timber workshop beside tiny elves and glowing Christmas tree lights, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Daily character-art challenge demonstrating Muse Image 2's cinematic 3D fur grooming, festive lighting, and multi-character composition.

— [@heathergreen on X](https://x.com/heathergreen/status/2133744060561027374), 2026-12-18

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Festive Holiday Yeti & Toy Workshop 3D Character Scene'"'"': widescreen charming 3D animated cinema still of a fluffy festive yeti in a green-and-red sweater decorating a cozy timber workshop beside tiny elves and glowing Christmas tree lights, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
