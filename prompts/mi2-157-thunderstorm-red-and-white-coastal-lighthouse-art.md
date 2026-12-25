# Thunderstorm Red-and-White Coastal Lighthouse Art

> **ID**: `mi2-157` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-17` · **Author**: [@heathergreen](https://x.com/heathergreen/status/2133682465256448038)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-157) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-157) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-157) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-157) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-157) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/heathergreen/status/2133682465256448038)

<a href="https://x.com/heathergreen/status/2133682465256448038"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-157-heathergreen-0a1394d0a868.webp" alt="Thunderstorm Red-and-White Coastal Lighthouse Art" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Photorealism) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Thunderstorm Red-and-White Coastal Lighthouse Art': widescreen dramatic coastal seascape during a raging thunderstorm featuring a red-and-white striped lighthouse casting a bright beam across towering dark waves and jagged sea stacks, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Prompt-shared stormy seascape demonstrating Muse Image 2's volumetric lightning beam, crashing ocean spray, and dramatic cloud depth.

— [@heathergreen on X](https://x.com/heathergreen/status/2133682465256448038), 2026-12-17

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Thunderstorm Red-and-White Coastal Lighthouse Art'"'"': widescreen dramatic coastal seascape during a raging thunderstorm featuring a red-and-white striped lighthouse casting a bright beam across towering dark waves and jagged sea stacks, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
