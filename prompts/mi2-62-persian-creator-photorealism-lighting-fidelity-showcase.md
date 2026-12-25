# Persian Creator Photorealism & Lighting Fidelity Showcase

> **ID**: `mi2-62` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Photorealism` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-18` · **Author**: [@itsavanik](https://x.com/itsavanik/status/2133834677639057615)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-62) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-62) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-62) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-62) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-62) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/itsavanik/status/2133834677639057615)

<a href="https://x.com/itsavanik/status/2133834677639057615"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-62-itsavanik-08439fbcdca0.webp" alt="Persian Creator Photorealism &amp; Lighting Fidelity Showcase" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-18, category: Photorealism). Reproducible on BeatAPI `muse-image-2` (1:1) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 1:1 visual inspired by 'Persian Creator Photorealism & Lighting Fidelity Showcase': square photorealistic editorial portrait with rich directional lighting, refined skin texture, and natural color depth. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> Creator showcase (2026-12-18, Photorealism) demonstrating Muse Image 2 (1:1) — Persian Creator Photorealism & Lighting Fidelity Showcase. Original non-English X post summarized in English for the BeatAPI catalog.

— [@itsavanik on X](https://x.com/itsavanik/status/2133834677639057615), 2026-12-18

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
  "prompt": "High-resolution 1:1 visual inspired by '"'"'Persian Creator Photorealism & Lighting Fidelity Showcase'"'"': square photorealistic editorial portrait with rich directional lighting, refined skin texture, and natural color depth. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
