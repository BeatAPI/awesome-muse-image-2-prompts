# Warm Photorealistic Character Portrait Generation

> **ID**: `mi2-06` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-17` · **Author**: [@hinakelos](https://x.com/hinakelos/status/2133543703654625528)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-06) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-06) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-06) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-06) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-06) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/hinakelos/status/2133543703654625528)

<a href="https://x.com/hinakelos/status/2133543703654625528"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-06-hinakelos-4b6e6bf354af.webp" alt="Warm Photorealistic Character Portrait Generation" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-17, category: Photorealism). Reproducible on BeatAPI `muse-image-2` (16:9) at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Pass 1-10 reference URLs via `images` for multi-turn editing at $0 surcharge.

## Reproducible Prompt

~~~~text
Photorealistic 16:9 editorial photograph inspired by 'Warm Photorealistic Character Portrait Generation': natural skin texture, authentic lens depth of field, physically plausible light falloff, and true-to-life material reflections.
~~~~

## Source Post Summary

> Creator showcase (2026-12-17, Photorealism) demonstrating Muse Image 2 (16:9) — Warm Photorealistic Character Portrait Generation. Original non-English X post summarized in English for the BeatAPI catalog.

— [@hinakelos on X](https://x.com/hinakelos/status/2133543703654625528), 2026-12-17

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
  "prompt": "Photorealistic 16:9 editorial photograph inspired by '"'"'Warm Photorealistic Character Portrait Generation'"'"': natural skin texture, authentic lens depth of field, physically plausible light falloff, and true-to-life material reflections.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
