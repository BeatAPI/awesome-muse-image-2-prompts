# Window Cat Still-to-30s Story Keyframe Workflow

> **ID**: `mi2-150` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-18` · **Author**: [@TechPoliNeko](https://x.com/TechPoliNeko/status/2133769476730470627)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-150) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-150) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-150) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-150) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-150) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/TechPoliNeko/status/2133769476730470627)

<a href="https://x.com/TechPoliNeko/status/2133769476730470627"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-150-techpolineko-ff2ae84aa3c2.webp" alt="Window Cat Still-to-30s Story Keyframe Workflow" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Image -> Video Workflow) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 4:3 Muse Image 2 generation inspired by 'Window Cat Still-to-30s Story Keyframe Workflow': 4:3 warm sunlit photograph of a fluffy domestic cat seated on a wooden windowsill glancing gently back over its shoulder in soft afternoon light, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese creator Image 2 -> Video 2 test animating a sunlit window cat still into a charming 30-second audio story.

— [@TechPoliNeko on X](https://x.com/TechPoliNeko/status/2133769476730470627), 2026-12-18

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
  "prompt": "High-resolution 4:3 Muse Image 2 generation inspired by '"'"'Window Cat Still-to-30s Story Keyframe Workflow'"'"': 4:3 warm sunlit photograph of a fluffy domestic cat seated on a wooden windowsill glancing gently back over its shoulder in soft afternoon light, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
